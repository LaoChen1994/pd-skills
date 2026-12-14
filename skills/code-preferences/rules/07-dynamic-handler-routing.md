# 同形 handler 使用动态路由

规则描述：同一入口按已验证或已类型化的业务类型分发给多个同形 handler 时，优先用类型化映射动态查找，避免逐项 `if/else`。HTTP 或 DOM 字符串须先校验。只有命名规则稳定、调用上下文明确且类型可自然表达时，才动态拼接方法名；不用断言掩盖索引问题。适用于多类型 handler 分发。

业务自行维护、且不承担框架或既有调用契约职责的路由，只在实际有多个同形分支时使用。精简后只剩一条有效路径，应同步删除只服务旧分支的 Map、camelCase 转换、bind 和透传方法，直接顺序调用当前能力；不为尚未存在的分支保留动态机制。框架必需的注册项、this 绑定、真实扩展契约和多个分支的注册表仍按既有要求保留。

不好的写法：

```ts
if (type === 'read') await handleRead(data);
else if (type === 'share') await handleShare(data);
```

喜欢的写法：

```ts
const handlers: Record<Scene, (data: TaskData) => Promise<void>> = {
    read: handleRead,
    share: handleShare,
};

await handlers[type](data); // type 已是 Scene
```

以下示例中，旧策略已删除，当前只支持发送。

不好的写法：只剩一个分支，仍维护动态查找和名称转换。

```ts
const handlers = new Map([['send', sendMessage]]);
await handlers.get(camelCase(action))?.(input);
```

喜欢的写法：直接调用当前实际能力；必要的输入校验仍保留。

```ts
await sendMessage(input);
```
