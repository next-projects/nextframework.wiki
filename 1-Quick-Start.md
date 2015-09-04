This chapter is divided in three parts:

[1.1 Configure Environment and Create Project](https://github.com/next-projects/nextframework/wiki/1-Quick-Start#11-configure-environment-and-create-project)

[1.2 Hello World MVC](https://github.com/next-projects/nextframework/wiki/1-Quick-Start#12-hello-world-mvc)


***

# 1.1 Configure Environment and Create Project

## ![Video Tutorial](http://www.nextframework.org/doc/images/play.png)  [Video Tutorial (3 min)](https://youtu.be/6ckTvxbw9hc) 

A video tutorial for this section is available, click the link above.

***


In this chapter a quick start is presented. Spending only one minute, you can have a fully functional Next application.

Next uses **Ant + Ivy** to build and deploy applications. You **don't have to download** any libraries. Next script takes care of it.

This quick start also embraces the environment configuration. 


### Eclipse and Tomcat Users

**_We recommend using Eclipse and Tomcat for this quick start._**

To let Next scripts manage the deploy process you must configure your server in eclipse as follows:

* Add your server normally (on `Servers` view, right click and choose `New -> Server`)
* Double click on the tomcat icon in the servers view (a configuration view will open) (see image)
* At `Server Locations` choose `Use Tomcat Installation (takes control of Tomcat installation)`
* Save the file

![Configuring Tomcat in Eclipse](http://www.nextframework.org/doc/images/tomcat-config2.png)

If the property is not editable, remove and add the server.

## 1 Minute - Configure Project

Next comes in a ZIP bundle with all the required libraries. Download it from [Next Framework Site](http://www.nextframework.org/)

Follow these steps:
* Create a web project in your IDE (`Dynamic Web Project` in Eclipse)
* Copy the Next zip file to your project
* Extract from the zip file the `build-install.xml`
* Run `build-install.xml` as an Ant Script.
* Refresh your project

At this point the Next Framework is installed in your project.

The `build-install.xml` basically unzips the Next zip file into the project.

## 2 Minutes - Configure deploy path

Next comes with a ANT script for several tasks. In order to use this script, you must configure the server path.

Edit **`build.properties`** file created during installation, and set **`server.deploy`** property with the path to deploy the application files (without the project name).

The `module.name` represents the name of the folder on the `server.deploy` path. 

Example
```
module.name=app-test
server.deploy=c:/tomcat/webapps
```

The project will be deployed at `c:/tomcat/webapps/app-test`


## 3 Minutes - Deploy and Execute

Drag `build.xml` and drop at **Ant view**. If you can't see Ant view, select at the menu `Window -> Show View -> Ant`

Double click at task **Deploy Project on Server**

![Ant Deploy task](http://www.nextframework.org/doc/images/ant-deploy.png)

The project will be copied to the path previously configured.

If a lot of tasks appears in Ant view, you can filter by clicking `Hide Internal Targets` icon. ![Ant Deploy task](http://www.nextframework.org/doc/images/hide-internal-targets.png)

Run the server, open the browser and ask for the application page `http://localhost:8080/[app-name]`

You must see an welcome page.

![Welcome Page](http://www.nextframework.org/doc/images/welcome-page.png)


***

# 1.2 Hello World MVC

## ![Video Tutorial](http://www.nextframework.org/doc/images/play.png)  [Video Tutorial (3 min)](https://youtu.be/kK8xw3gp9cg) 

A video tutorial for this section is available, click the link above.

***

This chapter is a quick introduction to Next MVC. More information can be found at MVC chapter. Next MVC is based on Spring MVC, therefore the knowledge about Spring MVC can be also applicable to Next. Next extends Spring MVC functionality to provide a pre-configured more productive library.

## Hello World Controller

Next Controllers have two requisites. They must extend **`org.nextframework.controller.MultiActionController`** and be annotated with **`@org.nextframework.controller.Controller`** annotation. The annotation `@Controller` is used to determine the path of the controller.

Each controller can have multiple **actions**. Actions are methods that respond for user requests. Next will redirect requests to actions that usually return the view to which the request must proceed (other return types will be addressed in MVC chapter). A controller can have one default action. When the desired action is not explicitly declared by the user, Next will dispatch the request to this default action. An annotation `@DefaultAction` marks the method that is the default action.

The following example shows a controller with one default action:

```java
package com.nextapp.controller;

import org.nextframework.controller.*;

@Controller(path="/public/helloworld")
public class HelloWorldController extends MultiActionController {
	@DefaultAction
	public String index(){
		return "helloPage";
	}
}
```

The controller path is divided in two parts. The first part -- substring until the second slash --, represents the **module**. In the example the module is `/public`. Modules are used for organization in next. You can provide any name. The second part completes the controller path, you can have any slashes you want.

The index method, is the default action. When an user requests the controller in the browser, this action will respond. The string returned by the action determines the name of the **view**. In Next, views are JSP files.

## Hello World View

The path of the view is determined by the pattern `/WEB-INF/jsp/[module-name]/[view-name].jsp`. Where `[module-name]` is the module of the controller. And the `[view-name]` is the String returned by the controller.

In the running example, the path of the view is `/WEB-INF/jsp/public/helloPage.jsp`.

A file must be created in this path. Example of contents is presented next:

```jsp
<%@ taglib prefix="n" uri="http://www.nextframework.org/tag-lib/next"%>
<%@ taglib prefix="t" uri="http://www.nextframework.org/tag-lib/template"%>

<t:view title="First Page">
Hello World!
</t:view>
```

### Run Your Application

If you followed the Quick Start chapter, you should already know how to deploy next applications.

Click on the `Deploy Project on Server` task, and access `http://localhost:8080/[app-name]/public/helloworld`.

The request will be addressed by the controller and action created, and then dispatched to the view. You should see something similar to the following image.

![Hello World](http://www.nextframework.org/doc/images/helloworld-page.png)