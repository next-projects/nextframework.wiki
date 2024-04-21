Two step by step tutorials to build Next Framework from source code, and then to create a project using Next as source. The first tutorial will take approximately 5 minutes, and the second 20 minutes.

__Eclipse IDE__: Next is configured to work out of the box with Eclipse IDE. If you are using different IDE you may need to do extra configuration.

[[2.1 Compiling Next Framework from source code|2-Building-from-source#21-compiling-next-framework-from-source-code]]

[[2.2 Creating a web project using Next as source code|2-Building-from-source#22-creating-a-web-project-using-next-as-source-code]]

# 2.1 Compiling Next Framework from source code

Follow these steps to build next from source code:

1. Clone next git repository from [https://github.com/next-projects/nextframework.git](https://github.com/next-projects/nextframework.git)
1. Import all next projects into your IDE.
1. They will not compile because the dependent libraries are not included.
    1. The project `[org.nextframework.build]` offer ant scripts to build Next Framework.
1. Execute `[org.nextframework.build]/build-dependencies.xml` 
    1. In Eclipse use "Run as ant build" on the file.
    1. In IntelliJ, open the ant tab. The script "Project Dependencies Download" should be shown there. You'll need to install Ant plugin for this to work.
1. Once the `build-dependencies.xml` is executed, the script will download the dependent libraries for all modules.
1. Build your project (check if your JDK is configured in the IDE)
    1. In Eclipse, refresh your projects. They will compile now.
    1. In IntelliJ, use "Build Project".

To generate a distribution file:

Using the same execution strategy as above, execute the script in file `[org.nextframework.build]/build-package.xml`. In IntelliJ it shows as "Next Project Package". The task is `crate-distribution-file`.

### Notes 

__JSP validation fail__: Go to the _Problems _view, to see which files did not compile. Right click on the files, and choose Validate.

# 2.2 Creating a web project using Next as source code

This section works for Eclipse only.

## 2.2.1 Creating the project
1. Create a new project 
  
    In Eclipse: Use _Dynamic Web Project_
1. Add a dependency to project `[org.nextframework]`.
    
    In Eclipse: Right click on the project > _Build Path_ > _Configure Build Path_. Select _Projects_. Click _add_ and select the project.
1. Copy file `[org.nextframework.build]/samples/build-sample-app.xml` to the root of your project.

    Rename it to `build.xml`
1. Copy file `[org.nextframework.build]/samples/build-sample-app.properties` to the root of your project.

    Rename it to `build.properties`
1. Configure the `build.properties` file
    1. Set the `module.name` with the name that you want for your project
    1. In the `server.deploy` put the directory where to deploy your project in your server
        1. If you are using _Apache Tomcat_, and it is installed in `/java/tomcat` you should put `/java/tomcat/webapps`
        1. In windows escape the backslash correctly. Example: `c:\\java\\tomcat\\webapps`
        1. You can download Tomcat 8 from http://tomcat.apache.org/download-80.cgi (Core Distribution, and unzip to the folder you want)
        1. Check in the server you are using, what is the directory the project should be deployed. Also note that some servers require that the directory of the project must be suffixed with _.war_. If this is the case, add the _.war_ extension to the `module.name`.
1. Configure `build.xml`
    1. You will need to import the file `[org.nextframework.build]/build-web-deploy.xml` inside you `build.xml` file
    1. To do that, find the comment inside the `build.xml` file _<!-- Configure the next-web-deploy.xml accordingly -->_
    1. Set the path to import `[org.nextframework.build]/build-web-deploy.xml` (this can be an absolute path)
        1. If `[org.nextframework.build]` is in path `/path-to-next/git/nextframework/org.nextframework.build` then, you should configure it with `/path-to-next/git/nextframework/org.nextframework.build/build-web-deploy.xml`
    1. You will need to configure the property `webroot.dir` if the root of your web project is _not_ _WebContent_ directory.
1. Create an `index.jsp` file inside the root of the web project
     1. Add the following content to `index.jsp` `<%response.sendRedirect("next");%>`. 

    In eclipse: If you created a _Dynamic Web Project_ the root of the web project is the `WebContent` folder. Add the `index.jsp` inside this folder. If an error in index.jsp is presented, you need to add the servlet libraries to your project fix it. 
    


## 2.2.2 Deploying the project

1. Execute the task _Deploy Project on Server_ of `build.xml` file 

    In eclipse: Right click > Run as > Ant build...

    Click _Hide internal targets_

    Select _Deploy Project On Server_

    Click _Run_

    Note: If you can't see _Deploy Project on Server_ task, this is because the import of `build-web-deploy.xml` is not correct. Check last step of previous section. 
1. This will deploy your project and Next files to the server
    1. If you don't see your project in the expected deploy directory, check the configuration of `server.deploy` property in `build.properties` file
1. Run the server and ask for http://localhost:8080/next-project (or whatever is the name you configured it)
1. A Next welcome screen is presented, and your project is configured.