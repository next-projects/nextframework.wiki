In this chapter a quick start is presented. In **3 minutes** it is possible to have a functional Next application. 

This is a comprehensive quick start, that demonstrates several functionalities of Next Framework. Some subjects touched are: project configuration, dependency management, database configuration, Hibernate, Spring, validation, DAOs and even a full _CRUD_ use case. Within 30 minutes or less, it is possible to learn and implement all these features. Next has a light learning curve, and makes heavy use of Convention-Over-Configuration. Therefore, with a little work, it is possible to implement professional applications. There are video tutorials for all functionality presented in this chapter. 

This chapter is divided in four parts:

[1.1 Configure Environment and Create Project](https://github.com/next-projects/nextframework/wiki/1-Quick-Start#11-configure-environment-and-create-project)

[1.2 Hello World MVC](https://github.com/next-projects/nextframework/wiki/1-Quick-Start#12-hello-world-mvc)

[1.3 Database Configuration](https://github.com/next-projects/nextframework/wiki/1-Quick-Start#13-database-configuration)

[1.4 CRUD](https://github.com/next-projects/nextframework/wiki/1-Quick-Start#14-crud)
***

# 1.1 Configure Environment and Create Project

## ![Video Tutorial](http://www.nextframework.org/doc/images/play-sm.png)  [Video Tutorial (3 min)](https://youtu.be/6ckTvxbw9hc) 

A video tutorial for this section is available, click the link above.

***

### Eclipse and Tomcat Users

**_We recommend using Eclipse and Tomcat for this quick start._**

To let Next scripts manage the deploy process you must configure your server in eclipse as follows:

* Add your server (on `Servers` view, right click and choose `New -> Server`)
    * Access _Window > Show View_ if you can't see the _Servers_ view
* Double click on the tomcat icon in the servers view (a configuration view will open) (see image)
* At `Server Locations` choose `Use Tomcat Installation (takes control of Tomcat installation)`
* Save the file

    Note: At the time of this writing, eclipse does not support Tomcat 8.5.x. So, check the versions that your eclipse support (i.e. 7.0.x, 8.0.x, 9.0.x). You can download Tomcat at http://tomcat.apache.org/download-80.cgi select the zip version and extract to any directory.

![Configuring Tomcat in Eclipse](http://www.nextframework.org/doc/images/tomcat-config2.png)

If the property is not editable, remove and add the server.

Using this configuration Tomcat will read the project deployed inside its `/webapps` folder, instead of reading from workspace.

## 1 Minute - Configure Project

Next comes in a ZIP bundle with all the required libraries. Download it from [Next Framework Site](http://www.nextframework.org/)

Follow these steps:
* Create a web project in your IDE (`Dynamic Web Project` in Eclipse)
* Copy the Next zip file to your project
* Extract `build-install.xml` from the zip file into the root of your eclipse project
* Run `build-install.xml` as an Ant Script. (_Right click > Run As > Ant Build_ in Eclipse)
* Refresh your project

At this point the Next Framework is installed in your project.

The `build-install.xml` basically unzips the Next zip file into the project.

## 2 Minutes - Configure deploy path

Next comes with a ANT script for several tasks. Let's configure it.

Edit **`build.properties`** file created during installation.

Set `server.deploy` property with the path to deploy the application files (without the project name).

The `module.name` is the name of the folder on the `server.deploy` path. 

Example
```
module.name=app-test
server.deploy=/path-to-tomcat-installation/webapps
```

The project will be deployed at `/path-to-tomcat-installation/webapps/app-test`. Adjust the `server.deploy` property accordingly.

Note: Windows users remember, if using backslash they must be escaped (i.e. `c:\\tomcat\\webapps`)

## 3 Minutes - Deploy and Execute

Drag `build.xml` and drop at **Ant view**. If you can't see Ant view, select at the menu _Window > Show View > Ant_

Double click at task **Deploy Project on Server**

![Ant Deploy task](http://www.nextframework.org/doc/images/ant-deploy.png)

The project will be copied to the path previously configured in _build.properties_ file.

If a lot of tasks appears in Ant view, you can filter by clicking `Hide Internal Targets` icon. ![Ant Deploy task](http://www.nextframework.org/doc/images/hide-internal-targets.png)

Run the server, open the browser and ask for the application page `http://localhost:8080/[app-name]`

You must see an welcome page.

![Welcome Page](http://www.nextframework.org/doc/images/welcome-page.png)


***

# 1.2 Hello World MVC

## ![Video Tutorial](http://www.nextframework.org/doc/images/play-sm.png)  [Video Tutorial (3 min)](https://youtu.be/kK8xw3gp9cg) 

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

***

# 1.3 Database Configuration

_Note: The video tutorial for the database configuration is included in following section._

The fastest way to configure a database, is to use **HSQLDB**. HSQLDB is a pure Java database. When the HSQLDB library is present in the application, Next automatically configures a datasource for it.

To manage dependencies, Next uses **IVY**. Don't worry, you don't need to install IVY. In the installation an `ivy.xml` is copied to your project. In this file, you put a dependency for HSQLDB. Actually, this dependency is already present, but is commented. Uncomment the dependency.

```xml
<dependency org="org.hsqldb" 	name="hsqldb"	rev="2.3.3"	conf="lib"/>
```

Then, execute the ant task `Retrieve Ivy Dependencies`. The HSQLDB will be downloaded and placed in the `lib` folder of your project. Refresh the folder to see the file.

Now, if you deploy the project, and execute the server, there will be a message about the HSQLDB in the log.

```
INFO HSQLDB detected, executing automatic configuration (BeanDefinitionLoader)
```

Additionally, Next will also configure **Hibernate** for this datasource. In the `src/hibernate.properties` file, you can customize Hibernate (read Hibernate documentation). This file is pre-configured with automatic table generation.

***

# 1.4 CRUD

## ![Video Tutorial](http://www.nextframework.org/doc/images/play-sm.png)  [Video Tutorial (6 min)](http://youtu.be/7FZZ5RIvacY) 

A video tutorial for this section is available, click the link above.

***


Create, Read, Update, Delete. The basic operations every application must handle. Next comes with a special controller designed to handle this kind of process.

To implement a CRUD use case, first, we need to create the entity that will represent the database table. Then we create a DAO to write data access, and a service middle layer that will connect the controller to the DAO. This is trivial. 

## Entity

Create an Hibernate entity. Configure the class with `@Entity` and the primary key with `@Id` and `@GeneratedValue`. Next, will detect this entity class and register it with Hibernate.

_Bonus:_ Add `@org.nextframework.validation.annotation.Required` to the name getter. It trigger validations to this field.

```java
package org.nextapp.entity;

import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.Id;

import org.nextframework.validation.annotation.Required;

@Entity //define this class as an hibernate entity, auto-detected by next
public class Product {

	private Integer id;
	private String name;
	
	@Id // primary key
	@GeneratedValue // auto-generated value
	public Integer getId() {
		return id;
	}
	@Required //validation
	public String getName() {
		return name;
	}
	public void setId(Integer id) {
		this.id = id;
	}
	public void setName(String name) {
		this.name = name;
	}
}
```

_Important:_ Use entity annotations in getters.

## DAO

Next comes with an implementation of a generic DAO. Just extends **GenericDAO** class from Next, and configure the generics parameter with the corresponding entity. No code is necessary, it is already implemented in the superclass.

```java
package org.nextapp.dao;

import org.nextapp.entity.Product;
import org.nextframework.persistence.GenericDAO;

public class ProductDAO extends GenericDAO<Product> {
}
```

This class is automatically detected by Next, and an object of this class is registered in **Spring** factory. All GenericDAO classes are automatically registered in Spring. So, it can be used for dependency injection. Read Spring documentation for more information about beans and dependency injection.


## Service

The service acts as an intermediate between the controller and the DAO. There is also a **GenericService** implementation available, analogous to GenericDAO. Internally this GenericService uses a DAO to delegate database operations.

```java
package org.nextapp.service;

import org.nextapp.entity.Product;
import org.nextframework.service.GenericService;

public class ProductService extends GenericService<Product>{

}
```

Like GenericDAOs, GenericServices are also registered in Spring factory.

## Controller and View

The controller implementation responsible for crud operations is the **CrudController**. Internally it uses a GenericService.

```java
package org.nextapp.controller;

import org.nextapp.entity.Product;
import org.nextframework.controller.Controller;
import org.nextframework.controller.crud.CrudController;
import org.nextframework.controller.crud.ListViewFilter;

@Controller(path="/register/product")
public class ProductCrud extends CrudController<ListViewFilter, Product, Product>{
}
```

A CrudController requires two **JSPs**, one for listings and one for the input form. These JSPs must have the name of the entity plus the suffix `List` and `Form`, respectively. Also, they must be place in a sub folder `crud` basides the `/WEB-INF/jsp/[module]`.

So, the **list JSP** must be `/WEB-INF/jsp/register/crud/productList.jsp`, and its contents as follows:

```jsp
<%@ taglib prefix="n" uri="http://www.nextframework.org/tag-lib/next"%>
<%@ taglib prefix="t" uri="http://www.nextframework.org/tag-lib/template"%>

<t:listView>
	<t:listPanel>
		<t:listTable>
			<t:property name="id"/>
			<t:property name="name"/>
		</t:listTable>
	</t:listPanel>
</t:listView>
```

And the **form JSP** must be `/WEB-INF/jsp/register/crud/productForm.jsp`, and its contents as follows:

```jsp
<%@ taglib prefix="n" uri="http://www.nextframework.org/tag-lib/next"%>
<%@ taglib prefix="t" uri="http://www.nextframework.org/tag-lib/template"%>

<t:formView>
	<t:formPanel>
		<t:formTable>
			<t:property name="id"/>
			<t:property name="name"/>
		</t:formTable>
	</t:formPanel>
</t:formView>
```

There is a group of tags to be used by crud views: `view`, `panel` and `table`. Suffixed with List or Form.
The `t:property` tag is used both on the List and the Form pages. This tag is very flexible and can be rendered in a variety of ways. The upper tags will set configurations for the `t:property` tag to be rendered correctly.

Deploy the application, execute the server, and ask the controller path on your browser. You will see the list page.

![CRUD Listing](http://www.nextframework.org/doc/images/crud-page.png)