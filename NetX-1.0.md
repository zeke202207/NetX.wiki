<!-- vscode-markdown-toc -->
* 1. [程序启动加载模块类图](#)
	* 1.1. [简单无脑启动](#-1)
	* 1.2. [自定义注入启动](#-1)
	* 1.3. [带指定url启动方式](#url)
	* 1.4. [用户如何自定义模块](#-1)
* 2. [事件总线用法](#-1)
	* 2.1. [发布处理](#-1)
	* 2.2. [订阅处理](#-1)
	* 2.3. [ 注意事项](#-1)
* 3. [多租户支持](#-1)
	* 3.1. [框架对多租户的支持](#-1)
		* 3.1.1. [使用内置的Tenant、Strage、Store](#TenantStrageStore)
		* 3.1.2. [扩展租户支持](#-1)
	* 3.2. [配置文件对多租户的支持 (推荐使用)](#-1)
	* 3.3. [数据库对多租户的支持](#-1)
		* 3.3.1. [数据库迁移Margration](#Margration)
		* 3.3.2. [多组合数据库自动切换](#-1)
* 4. [ 强大的Api文档](#Api)
	* 4.1. [ Api分组功能与接口描述](#Api-1)
	* 4.2. [ Api接口（JWT）权限认证](#ApiJWT)
	* 4.3. [ Api接口支持自定义Http请求Header设置](#ApiHttpHeader)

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

###  1.4. <a name='-1'></a>用户如何自定义模块

- 新建NetCore类库，并创建 ModuleInitializer.cs 文件（文件名随意，但，必须继承 ```ModuleInitializer``` 抽象类）
    ```
    public class ModuleInitializer1 : ModuleInitializer
    {
        public ModuleInitializer1()
        {
        }

        //必须唯一
        public override Guid Key => new Guid("00000000000000000000000000000002");
        //声明为 用户模块
        public override ModuleType ModuleType => ModuleType.UserModule;

        //自行注入 application
        public override void ConfigureApplication(IApplicationBuilder app, IWebHostEnvironment env, ModuleContext context)
        {
            
        }

        // 自行注入 services
        public override void ConfigureServices(IServiceCollection services, IWebHostEnvironment env, ModuleContext context)
        {
           
        }
    }
    ```

- 将自定义模块生成的dll，拷贝到启动程序目录下，目录结构如下：
    
    ```
    启动程序根目录
        |
        ├─modules
        │  ├─module1
        │  │  └─ref
        |  |-- module1.dll
        |  |-- plugin.json
        │  ├─module2
        │  │  └─ref
        |  |-- module2.dll
        |  |-- plugin.json
    ```

    > 采用约定大于配置的原则，必须NetX在启动程序根目录下建立modules文件夹 <br/>
    > 为每一个用户模块定义一个模块文件夹（例如 module1 和 moudle2 分别为2个自定义模块）<br/>
    > 用户模块文件夹包含3个内容： <br/>
        1. ref为文件夹，存放用户模块依赖的一些外部文件 <br/>
        2. module1.dll 上边工程产生的动态链接库<br/>
        3. plugin.json 模块配置文件，请参考如下说明<br/>

    ```
        {
            "Id": "00000000000000000000000000000001",
            "Name": "modulename",
            "Version": "1.0.0.0",
            "Enabled": true,
            "FileName": "module1.dll",
            "IsSharedAssemblyContext":true
        }

    ```

    > id: 唯一标识，与 ``` ModuleInitializer.cs ``` 保持一致 <br/>
    > Name: 模块的名称 <br/>
    > Version: 模块的版本 <br/>
    > Enabled: 是否启功该模块 <br/>
    > FileName: 业务模块动态链接库名称 <br/>
    > IsSharedAssemblyContext: 是否为共享AssemblyContext <br/>
    -----> true : 与NetX共用程序集 <br/>
    -----> false: 独立程序集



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
 services.AddMutiTenancy(TenantType.Single)
                //.WithTenancyDatabase(config)
                .WithDatabaseInfo(new DatabaseInfo()
                {
                    DatabaseHost = "127.0.0.1",
                    DatabaseName = "mytestdb",
                    DatabasePort = 3306,
                    DatabaseType = DatabaseType.MySql,
                    UserId = "root",
                    Password = "root"
                })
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

> WithDatabaseInfo 配置组合数据库，支持自动migration（[数据库迁移Margration](#Margration)），多租户情况下，将自动生成 [租户id-数据库名] 形式的新数据库

> 获取当前请求的租户信息： ``` TenantContext.CurrentTenant.Principal ``` 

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
###  3.2. <a name='-1'></a>配置文件对多租户的支持 (推荐使用)

```
{
  "databaseinfo": {
    "databasehost": "www.liuping.org.cn",
    "databasename": "netx-zeke",
    "databaseport": "8306",
    "databasetype": "0",
    "userid": "root",
    "password": "l/y+KD4Pa5Gj8jjloR5WyQ=="
  },
  "tenantconfig": {
    "tenanttype": 0,
    "resolutionstrategy": "NetX.Tenants.HostResolutionStrategy",
    "storestrategy": "NetX.Tenants.InMemoryTenantStore",
    "tenants": [
      {
        "tenantid": "1",
        "identifier": "zeke"
      },
      {
        "tenantid": "2",
        "identifier": "zeke1"
      }
    ]
  }
}
```
> tenanttype ：租户类型的枚举 ： 单租户系统、多租户系统<br/>
resolutionstrategy: 租户信息解析策略<br/>
storestrategy： 租户信息存储策略<br/>
tenants: 租户列表,```tenanttype```为多租户系统时生效<br/>

使用方法
```
    services.AddTenancy(config).Build();

    ...
    
    app.UseMultiTenancy()
    .UserTenancyDatabase();
```


###  3.3. <a name='-1'></a>数据库对多租户的支持

####  3.3.1. <a name='Margration'></a>数据库迁移Margration

##### 独立的数据库迁移类库

- 生成一个独立的数据库迁移模块(参考[用户如何自定义模块](#-1))，并配置其 Initializer 类

    ```
    public class ModuleInitializerDatabaseSetup : ModuleInitializer
        {
            public override Guid Key => new Guid("10000000000000000000000000000001");

            public override ModuleType ModuleType => ModuleType.UserModule;

            public override void ConfigureApplication(IApplicationBuilder app, IWebHostEnvironment env, ModuleContext context)
            {
                
            }

            public override void ConfigureServices(IServiceCollection services, IWebHostEnvironment env, ModuleContext context)
            {
                services.AddMigratorAssembly(new Assembly[] { Assembly.GetExecutingAssembly() });
            }
        }   
    ```
    > 最主要的是 注入这个程序集 ```services.AddMigratorAssembly(new Assembly[] { Assembly.GetExecutingAssembly() });```

- 配置迁移类（生成数据库表和初始化数据）
    1. 生成数据库表
    
        ```
            /// <summary>
            /// 建表
            /// </summary>
            [Migration(20220816103500)]
            public class AddLogTable : Migration
            {
                public override void Up()
                {
                    Create.Table("Log")
                        .WithColumn("Id").AsInt64().PrimaryKey().Identity()
                        .WithColumn("Text").AsString();
                }

                public override void Down()
                {
                    Delete.Table("Log");
                }
            }
        ```

    2. 初始化数据
    
        ```
            /// <summary>
            /// 初始化数据
            /// </summary>
            [Migration(20230816103500)]
            public class InitLogData : Migration
            {
                public override void Up()
                {
                Insert.IntoTable("Log")
                    .Row(new { Id = 1, Text ="zeke" });
                }

                public override void Down()
                {
                    Execute.Sql("delete * from log where id = 1");
                }
            }
        ```
    3. 注意事项
        > [Migration(数字)] ：```数字```必须唯一，将按照 ```数字``` 从小到大的顺序执行 （建议使用日期+时间方式）<br/>
        > 初始化数据迁移类 ```[Migration(数字)]``` 标签 中的数字一定要大于其使用的表的建数字，用人类的预言表述，就是必须有表之后才能插入数据<br/>

####  3.3.2. <a name='-1'></a>多组合数据库自动切换

##### 注入数据库配置

```
    ServerHost.Start(
        RunOption.Default
        .ConfigrationServiceCollection(services =>
        {
            services.AddScoped<IZeke, Zeke>();
            //1.多租户设置
            services.AddTenancy(TenantType.Multi)
                    .WithDatabaseInfo(new DatabaseInfo()
                    {
                        DatabaseHost = "127.0.0.1",
                        DatabaseName = "mytestdb",
                        DatabasePort = 3306,
                        DatabaseType = DatabaseType.MySql,
                        UserId = "root",
                        Password = "root"
                    })
                    .WithResolutionStrategy<HostResolutionStrategy>()
                    .WithStore<InMemoryTenantStore>()
                    .WithPerTenantOptions<CookiePolicyOptions>((options, tenant) =>
                    {
                        options.ConsentCookie.Name = tenant.TenantId + "-consent";
                    })
                    .WithTenancyDatabase();
        })
        .ConfigApplication(app =>
        {
            //1.多租户
            app.UseMultiTenancy()
            .UserTenancyDatabase();
        })
        , "http://*:8220"
        );
```

> WithDatabaseInfo： 添加数据库配置信息
> WithTenancyDatabase: 配置租户数据库
> UserTenancyDatabase: 使用租户数据库

搞定，享受netx带来的喜悦吧！ :rocket:

##### 如何获取租户注入信息

```
    public class Test2Controller : ApiPermissionController
    {
        private readonly IFreeSql _fsql;

        public Test2Controller(
            IFreeSql fsql)
        {
            this._fsql = fsql;
        }

        /// <summary>
        /// 获取访问Token
        /// </summary>
        /// <returns></returns>
        [ApiActionDescriptionAttribute("获取访问Token接口")]
        [NoPermission]
        [HttpGet]
        public ActionResult GetToken()
        {
            //访问数据库
            var result = _fsql.Queryable<Log1>().ToList();
            //租户信息
            var tenatninfo = TenantContext.CurrentTenant;
        } 
    }

```
> 只需要注入 IFreeSql 便可方便的进行数据库访问
> 通过 TenantContext 类，对租户信息进行了封装


##  4. <a name='Api'></a> 强大的Api文档

NetX使用Swagger进行api文档管理，并在其基础上进行扩展。

###  4.1. <a name='Api-1'></a> Api分组功能与接口描述

```
[ApiControllerDescription("Module2", Description = "测试控制器描述Module2", HeaderKeys = new string[] { "version","x-test1","x-test2" })]
    public class Test2Controller : BaseController
    {
            [ApiActionDescription("获取访问Token接口")]
            [NoPermission]
            [HttpGet]
            public ActionResult GetToken()
            {
            return new JsonResult(_login.Handle(new ClaimModel()
            {
                UserId = "12345",
                LoginName = "abc",
                DisplayName = "zeke"
            }, String.Empty));
            //return Task.FromResult(Newtonsoft.Json.JsonConvert.SerializeObject( _login.Hand(claims.ToArray(), String.Empty)));
            }
    }
}
```

> 其中，ApiControllerDescription 和 ApiActionDescription 特性完成了这一功能。
> ApiControllerDescription : 设置 分组名称，Controller描述，Header设置
> ApiActionDescription : action信息描述

###  4.2. <a name='ApiJWT'></a> Api接口（JWT）权限认证

###  4.3. <a name='ApiHttpHeader'></a> Api接口支持自定义Http请求Header设置

效果图：

![startmodule](./images/swagger1.png#pic_center)

![startmodule](./images/swagger2.png#pic_center)

![startmodule](./images/swagger3.png#pic_center)