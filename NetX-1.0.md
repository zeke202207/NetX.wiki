<!-- vscode-markdown-toc -->
* 1. [程序启动加载模块类图](#)
	* 1.1. [简单无脑启动](#-1)
	* 1.2. [自定义注入启动](#-1)
	* 1.3. [带指定url启动方式](#url)
* 2. [事件总线用法](#-1)
	* 2.1. [发布处理](#-1)
	* 2.2. [订阅处理](#-1)
	* 2.3. [ 注意事项](#-1)
* 3. [多租户支持](#-1)
	* 3.1. [框架对多租户的支持](#-1)
		* 3.1.1. [使用内置的Tenant、Strage、Store](#TenantStrageStore)
		* 3.1.2. [扩展租户支持](#-1)
	* 3.2. [数据库对多租户的支持](#-1)

<!-- vscode-markdown-toc-config
	numbering=true
	autoSave=true
	/vscode-markdown-toc-config -->
<!-- /vscode-markdown-toc -->

***

Welcome to the NetX wiki!

##  1. <a name=''></a>程序启动加载模块类图

***

![startmodule](./images/startmodule.png#pic_center)

> ServerHost为程序入口函数，通过使用调用Start方法即可启动程序

###  1.1. <a name='-1'></a>简单无脑启动
  ```
    ServerHost.Start(RunOption.Default);
  ```

###  1.2. <a name='-1'></a>自定义注入启动
```
ServerHost.Start(
    RunOption.Default
    .ConfigrationServiceCollection(p => p.AddScoped<IZeke, Zeke>())
    .ConfigApplication(p=>p.UseAuthentication()
    ..ConfigrationManager(p=>p.AddJsonFile(""))
    );
```

###  1.3. <a name='url'></a>带指定url启动方式 
```
    ServerHost.Start(RunOption.Default);
```

##  2. <a name='-1'></a>事件总线用法

 > 例：Module2 进行事件发布，需要在Moudle1 （MoudleN） 中进行订阅，进行事件处理

###  2.1. <a name='-1'></a>发布处理
- 注入事件总线
```
    private readonly IEventPublisher _publisher;
    public Test2Controller(IEventPublisher publisher)
    {
        _publisher = publisher;
    }

    public async Task Test()
    {
        await _publisher.PublishAsync(new EventSource("zeke","hi,zeke"),new CancellationToken());
    }
```

###  2.2. <a name='-1'></a>订阅处理

- 注入订阅程序
    
```
    public override void ConfigureServices(IServiceCollection services, IWebHostEnvironment env, ModuleContext context)
    {
        services.AddScoped<IEventSubscriber, EventHandler>();
    }
```

- 订阅处理程序

```
    public class EventHandler : IEventSubscriber
    {
        [EventSubscribe("zeke")]
        public async Task Handler(EventHandlerExecutingContext context)
        {
            Console.WriteLine("ok");
            await Task.CompletedTask;
        }
    }
```
###  2.3. <a name='-1'></a> 注意事项

   * 事件发布的```EventSource```中的```EventId```一定与订阅处理```EventSubscribe```特性中的```EventId```一致
   * 事件订阅者，一定药实现```IEventSubscriber```这个接口,并在其处理方法上方添加```[EventSubscribe]```特性
   * 支持一个事件，多个订阅模式(EventSourceId保持能对应上即可)

##  3. <a name='-1'></a>多租户支持

###  3.1. <a name='-1'></a>框架对多租户的支持

####  3.1.1. <a name='TenantStrageStore'></a>使用内置的Tenant、Strage、Store

```
 services.AddMutiTenancy()
                .WithResolutionStrategy<HeaderResolutionStrategy>()
                .WithStore<InMemoryTenantStore>()
                .WithPerTenantOptions<CookiePolicyOptions>((options, tenant) =>
                 {
                     options.ConsentCookie.Name = tenant.Id + "-consent";
                 });
```
> 使用Http请求Head解析策略，租户采用内存存储方式，***WithPerTenantOptions*** 测试代码，为每个租户提供特定的配置项

> HeaderResolutionStrategy要求：Http请求Header必须包含：identifier 的key，其值为 租户唯一身份标识 <br/>
InMemoryTenantStore要求：根目录的config文件夹必须有tenants.json，在json文件内部配置好所有租户信息

####  3.1.2. <a name='-1'></a>扩展租户支持

#####  3.2.1. <a name='Tenant'></a>自定义Tenant类扩展
    
    ```
        public class AppTenant : Tenant
        {
            public string YourProperty{get;set;}
        }
    ```
#####  3.2.2. <a name='-1'></a>自定义租户策略

```
public class YourResolutionStrategy : ITenantResolutionStrategy
{
    private readonly IHttpContextAccessor _httpContextAccessor;

    /// <summary>
    /// 《示例》：构造函数
    /// </summary>
    /// <param name="httpContextAccessor"></param>
    public YourResolutionStrategy(IHttpContextAccessor httpContextAccessor)
    {
        _httpContextAccessor = httpContextAccessor;
    }

    /// <summary>
    /// 解析租户身份 
    /// </summary>
    /// <returns>租户身份标识</returns>
    public async Task<string> GetTenantIdentifierAsync()
    {
        //TODO: 您的解析策略
    }
}
```

#####  3.2.3. <a name='-1'></a>自定义租户存储

```
public class YourTenantStore : ITenantStore<Tenant>
{
    /// <summary>
    /// 根据租户身份获取租户信息
    /// </summary>
    /// <param name="identifier">租户身份</param>
    /// <returns></returns>
    public async Task<Tenant> GetTenantAsync(string identifier)
    {
        //TODO:根据租户身份标识，获取租户信息
    }
}
```

###  3.2. <a name='-1'></a>数据库对多租户的支持