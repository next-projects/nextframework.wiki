
## ![Video Tutorial](http://www.nextframework.org/doc/images/play.png)  [Video Tutorial (3 min)](https://youtu.be/6ckTvxbw9hc) 

A video tutorial for this chapter is available, click the link above.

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