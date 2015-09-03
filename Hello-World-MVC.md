This chapter is just a quick introduction to Next MVC. More information can be found at MVC chapter. Next MVC is based on Spring MVC, therefore the knowledge about Spring MVC can be also applicable to Next. Next extends Spring MVC functionality to provide a more productive library which are pre-configured.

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

