# Node 多场景 Service 用构造器注册表路由

规则描述：多个场景共享调用契约和公共流程、各自有独立实现时，用共同抽象类和场景子类，并建立覆盖全部场景的类型化“场景 → Service 构造器”注册表。入口按已校验的场景选构造器，实例化后调用共同方法；公共流程留在抽象类，差异留在子类。单一场景无需这套结构。适用于 Node 多场景 Service。

子类负责自身的资格和前置条件，共同基类只承载所有子类共享的执行契约。单个场景需要特殊条件时，优先在对应子类中校验，再进入通用流程；不要在基类中按具体子类名称塞入专有查询、状态流转或持久化分支。通用配置驱动的差异、现有必要扩展点以及真正跨场景的可靠性需求仍可保留；需要改公共流程时按 [最小改动](01-minimal-change.md) 说明共同需求和影响范围。

不好的写法：入口逐项构造具体 Service。

```ts
if (scene === Scene.Read) return new ReadTaskService(ctx).grant(data);
if (scene === Scene.Share) return new ShareTaskService(ctx).grant(data);
```

喜欢的写法：

```ts
const services: Record<Scene, new (ctx: Context) => TaskService> = {
    [Scene.Read]: ReadTaskService,
    [Scene.Share]: ShareTaskService,
};

const Service = services[scene];
const result = await new Service(ctx).grant(data);
```

以下示例中，订阅校验只属于订阅奖励，共享 grant 已负责通用锁、去重、限次及执行。

不好的写法：将这个资格放进所有奖励共用的基类，并为它增加独立记录流程。

```ts
// 通用基类中
if (config.type === 'subscription') {
    await verifySubscription(userId);
    await createSubscriptionReceipt(userId);
}
```

喜欢的写法：子类完成自己的条件校验，再复用原有通用执行。

```ts
// 订阅奖励类中
if (!(await subscriptionService.isSubscribed(userId))) {
    return { completed: false };
}
return this.grant({ userId, config });
```
