***

Welcome to the NetX wiki!

### 程序启动加载模块类图
***

![startmodule](./images/startmodule.png#pic_center)

> ServerHost为程序入口函数，通过使用调用Start方法即可启动程序

 - 简单无脑启动
  ```
    ServerHost.Start(RunOption.Default);
  ```

- 自定义注入启动
```
ServerHost.Start(
    RunOption.Default
    .ConfigrationServiceCollection(p => p.AddScoped<IZeke, Zeke>())
    .ConfigApplication(p=>p.UseAuthentication()
    ..ConfigrationManager(p=>p.AddJsonFile(""))
    );
```

- 带指定url启动方式 
```
    ServerHost.Start(RunOption.Default);
```
