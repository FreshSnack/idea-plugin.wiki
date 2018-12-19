`Messages`弹出提示信息框<br/>
`Messages.showMessageDialog(msg, title, Messages.getErrorIcon())`

***
`ProjectManager`项目管理类<br/>
获取：`ProjectManager pm = ProjectManager.getInstance()`<br/>
获取所有打开项目：`Project[] allProjects = pm.getOpenProjects()`<br/>
关闭项目：`pm.closeProject(project)`<br/>

***

`ServiceManager`服务管理类<br/>
获取appliaction服务：`CounterService commandCounter = ServiceManager.getService(CounterService.class);`<br/>
获取project服务：`MyProjectService myProjectService = ServiceManager.getService(project, MyProjectService.class)`<br/>

***
