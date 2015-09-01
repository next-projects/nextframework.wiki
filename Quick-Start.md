In this chapter a quick start is presented. Spending only one minute, you can have a fully functional Next application. This quick start ends in a full _crud_ use case, which takes about 10 minutes to accomplish.

**_We recommend using Eclipse and Tomcat for this quick start._**

## 1 Minute - Configure Project

Next comes in a ZIP bundle with all the required libraries. Download it from [Next Framework Site](http://www.nextframework.org/)

Follow these steps:
* Create a web project in your IDE (`Dynamic Web Project` in Eclipse)
* Copy the Next zip file to your project
* Extract from the zip file the `build-install.xml`
* Run `build-install.xml` as an Ant Script.
* Refresh your project

At this point the Next Framework is installed in your project.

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

#### Eclipse and Tomcat Users

To let Next scripts manage the deploy process you must configure your server in eclipse as follows:

* Add your server normally (on `Servers` view, right click and choose `New -> Server`)
* Double click on the tomcat icon in the servers view (a configuration view will open)
* At `Server Locations` choose `Use Tomcat Installation (takes control of Tomcat installation)`
* Save the file

## 3 Minutes - Deploy

Drag and drop the file `build.xml` in the **Ant view**. If you can't see Ant view, select at the menu `Window -> Show View -> Ant`

Double click at task **Deploy Project on Server**

The project will be copied to the path previously configured.

If a lot of tasks appears in Ant view, you can filter by clicking `Hide Internal Targets` icon. 

