# 不用类型断言绕过类型问题

规则描述：优先用类型收窄、类型守卫、字面量联合、泛型约束或有类型的映射表达实际数据关系。不要用 `as any` 等断言压制类型错误；确需不常见变通方案时先说明并询问用户。类型定义放在使用处附近，适合时优先箭头函数。适用于 TypeScript。

存在语义清楚的业务分支时，优先定义贴近使用处的具名分支类型，再用实际判别字段组成联合，使每个分支的必需字段和约束可直接阅读。先核实当前类型及其消费者，再决定按什么维度拆分；不要因为旧上下文或同名类型猜测判别维度。类型整理不顺带改变字段必传性、时间含义或运行时协议。具名类型应表达业务边界，不为每个一次性对象机械添加别名。

不好的写法：

```ts
const message = (error as any).message;
```

喜欢的写法：

```ts
const message = error instanceof Error ? error.message : String(error);
```

以下示例中，界面操作真实分为链接跳转与文档生成，各自必需字段不同。

不好的写法：把不同分支的字段都放成可选，类型允许缺少实际所需参数。

```ts
interface Action {
    type: 'link' | 'generate';
    target?: string;
    format?: 'pdf' | 'csv';
}
```

喜欢的写法：具名分支表达真实职责，联合仍以原有 type 判别。

```ts
interface LinkAction {
    type: 'link';
    target: string;
}
interface GenerateAction {
    type: 'generate';
    format: 'pdf' | 'csv';
}
type Action = LinkAction | GenerateAction;
```
