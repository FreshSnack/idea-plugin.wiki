  * A service is a plugin component loaded on demand, when your plugin calls the getService method of the ServiceManager class.The IntelliJ Platform ensures that only one instance of a service is loaded even though the service is called several times.<br/>
  * A service must have an implementation class which is used for service instantiation. A service may also have an interface class which is used to obtain the service instance and provides API of the service. The interface and implementation classes are specified in the plugin.xml file.<br/>
  * The IntelliJ Platform offers three types of services: application level services, project level services and module level services.<br/>

1. application service: designed to declare an application level service.
2. project service: designed to declare a project level service.
3. module service: designed to declare a module level service.

插件注册服务分为三种级别分别是应用级、项目级、模块级，它们对应的应用范围不同<br/>
applicationService在应用级别为单一实例<br/>
获取方式：`ServiceManager.getService(MyApplicationService.class);`<br/>
projectService在每个项目级别为单一实例<br/>
获取方式：`ServiceManager.getService(myProject, MyProjectService.class);`<br/>
moduleService在每个模块级别为单一实例<br/>
获取方式：`ModuleServiceManager.getService(module, MyModuleService.class);`<br/>







