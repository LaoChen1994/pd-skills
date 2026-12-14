# 请求必须使用项目已有封装

规则描述：项目或业务已有 fetch、request 等请求封装时，业务代码和自有 SDK 必须使用该封装，不直接调用 `window.fetch`、`globalThis.fetch` 或未导入业务封装的原生 `fetch`。实现前先搜索并阅读封装、类型定义和已有调用点，确认参数传递、编码与解码、响应解析、域名处理及超时能力。输入格式转换必须由约定的负责层执行一次；请求封装已编码、框架已解析的参数，不在业务层重复 encode、decode、trim 或其他规范化。只有业务参数自身存在独立编码契约且默认链路尚未处理时，才在明确负责层补充必要转换；不得将某次 decodeURIComponent 写成所有 query 都必须手工解码的规则。

跨域探测、`no-cors`、读取原始响应等需求也必须先核实现有选项，不能据此自行绕过封装。能力确有缺口时，说明问题并提出封装内的最小补充方案；未经用户明确同意，不退回原生请求或另建一套请求封装。项目没有请求封装，或正在实现请求封装底层、维护第三方依赖时，不机械套用业务层禁用原生请求的要求。第三方接入的外部协议、配置读取、出网与鉴权处理集中在对应 Service 边界。项目已有 getConfig 等配置入口时按其契约读取，不为局部接入另造环境变量来源或 Controller.init 配置流程。若应用来源已由既有登录状态或域名逻辑确定，先核实其可信来源契约并复用，不为单一业务重复新增 appOrigin 配置。当前业务只支持有限域名或 TLD 时，在负责该业务边界的位置明确允许范围；已有校验已覆盖相同范围时不重复判断，也不扩大原有名单。不能直接信任客户端随意传来的 Origin、Host 或 appOrigin。若项目配置本来就是权威来源，仍按原有配置契约处理，不把此偏好扩大为禁止所有来源配置。需要鉴权 dispatcher 时在该 Service 范围封装，复用已有代理或 transport；若请求封装已安全提供能力，直接复用，不默认再建一层。先核实公共请求日志会采集哪些头和参数；需要隔离凭据时在真正发送的层注入鉴权，不把凭据交给已知会记录它们的公共日志。

语义独立的 API 方法各自负责自己的请求与响应日志、HTTP 行为和必要错误处理，使用项目已有 logger 并只记录可安全保留的字段；不要让 getUserProfile 依赖 getAccessToken 上次调用留下的可变令牌状态。配置、输入和已知响应结构按 [既有契约](26-check-business-boundaries.md) 处理，不重复做空值或完整结构校验；真实 HTTP 非成功、解析失败和必要局部异常脱敏仍必须处理；先沿用封装已有的失败处理，只补充实际未覆盖的部分，不在每层重复实现。当前 HTTP 接口的多请求编排见 [Controller 规则](09-controller-destructure.md)。适用于前后端业务请求和 SDK 接入。

以下导入路径仅为示意，实际项目使用其已有请求封装。

不好的写法：已有业务 fetch，仍在 SDK 中直接使用浏览器原生接口。

```ts
const response = await window.fetch(url, options);
```

喜欢的写法：导入业务 fetch，按已确认的封装契约传递参数和处理结果。

```ts
import { fetch } from '@/utils/request';

const result = await fetch(url, options);
```

以下是接口示意：项目的 request.get 通过 query 选项自动编码，服务端框架解析后返回原始路径字符串；该参数没有额外的业务编码协议。

不好的写法：请求封装和框架已负责传输编解码，业务层又补一套转换。

```ts
// 调用方
await request.get('/documents/detail', {
    query: { path: encodeURIComponent(documentPath) },
});

// Controller：框架已解析 query。
const { path } = query;
const documentPath = decodeURIComponent(path);
```

喜欢的写法：调用方传原始值，Controller 直接使用框架解析后的值。

```ts
// 调用方
await request.get('/documents/detail', {
    query: { path: documentPath },
});

// Controller
const { path: documentPath } = query;
```

以下为 Service 中 getUserProfile 方法的节选，request、getConfig、logger 和代理能力均已由项目提供。providerAuthDispatcher 在发送边界复用已有 transport 并注入当前调用的 Bearer；不把 token 存进共享可变字段。本例假设 request 返回原始 Response，尚未统一处理非成功状态；若封装已经处理此错误，就不再重复判断 response.ok。省略与示例无关的解析实现，解析失败沿用已有错误路径，仅补充实际未覆盖的必要局部脱敏。

不好的写法：在 Controller 另读环境变量，直接向会记录 headers 的封装传凭据，并输出完整响应。

```ts
const response = await request(process.env.PROVIDER_PROFILE_URL, {
    headers: { Authorization: `Bearer ${accessToken}` },
});
logger.info({ responseBody: await response.text() }, 'provider profile');
```

喜欢的写法：Service 内按既有配置和出网契约发送，方法自己记录安全的请求与响应信息；HTTP 失败仍明确处理。

```ts
const config = this.getConfig('provider');
const logger = this.ctx.logger.create('ProviderService.getUserProfile');
logger.info({ operation: 'getUserProfile' }, 'provider request');
const response = await request(config.profileUrl, {
    dispatcher: providerAuthDispatcher(accessToken),
});
logger.info({ status: response.status }, 'provider response');
if (!response.ok) {
    throw new GatewayError('外部用户资料请求失败');
}
// 之后按既有响应契约解析资料，并对解析异常做必要的局部脱敏。
```

以下为来源选择示例：既有 loginState 已提供经过可信解析的 appOrigin，但本场景还需明确收窄为两个受支持站点；其他来源应按当前接口约定拒绝。域名仅为示意。

不好的写法：另加重复配置，并在缺少时退回未核实的请求头来源。

```ts
const appOrigin = config.partnerAppOrigin || ctx.get('origin');
const redirectUri = new URL('/auth/callback', appOrigin).toString();
```

喜欢的写法：复用已有来源能力，在业务边界明确支持范围，不重新创建来源体系。

```ts
const supportedOrigins = ['https://app.example.com', 'https://app.example.org'];
const { appOrigin } = loginState;
if (!supportedOrigins.includes(appOrigin)) {
    throw new BadRequest('当前站点不支持此授权流程');
}
const redirectUri = new URL('/auth/callback', appOrigin).toString();
```
