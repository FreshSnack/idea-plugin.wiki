组件(Component)是插件集成的基础概念，主要分为三类组件<br/>
1. 应用级组件(application level component)：在IDE启动时创建和初始化<br/>
2. 项目级组件(project level component)：每个项目在实例化的时候创建<br/>
3. 模块级组件(module level component)：每个项目中在加载模块的时候创建<br/>

***

**组件需要在插件配置文件(plugin.xml)中注册并指定接口和实现类<br/>**
```
<project-components>
   <component>
      <implementation-class>com.amar.component.MyProjectComponent</implementation-class>
   </component>
</project-components>
```
任意两个不同级别的组件不能有相同接口，"接口"和实现类可以指定同一个实现类<br/>

***
* 应用级组件之间若有依赖，则只需在构造函数中声明，然后通过application实例获取相应组件<br/>
```
public MyAppComponent(DepAppComponent depAppComponent) {
        super();
        this.depAppComponent = ApplicationManager.getApplication().getComponent(DepAppComponent.class);
        System.out.println(this.depAppComponent.getComponentName());
}
```
* 项目级组件若依赖应用级组件或者其他项目级组件则如上一样可在构造函数中声明，然后通过project实例获取相应组件<br/>
若想获取到当前项目则可继承`AbstractProjectComponent`类，则IDE自动注入当前项目<br/>
```
public class MyProjectComponent extends AbstractProjectComponent {

    protected MyProjectComponent(Project project) {
        super(project);
    }
}
```
也可实现ProjectComponent接口<br/>
```
public class MyProjectComponent implements ProjectComponent {
    private Project myProject;

    public MyProjectComponent(Project project, DepProjectComponent depProjectComponent) {
        this.myProject = project;
        System.out.println(depProjectComponent.getComponentName());
        System.out.println(this.myProject.getComponent(DepProjectComponent.class).getComponentName());
    }
}
```
自动注入project和depProjectComponent实例<br/>

***
组件可通过实现PersistentStateComponent接口持久化至XML文件中, 可以通过注解@Storage和@State个性定制化XML文件
```
@State(name = "demo", storages = { @Storage(value = "demo.xml") })
public class DepAppComponent implements ApplicationComponent, PersistentStateComponent {}
```
