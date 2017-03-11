Angular CLI<br/>

CLI for Angular applications based on the ember-cli project.<br/>
基于ember-cli项目的Angular应用程序的CLI。<br/>

Note<br/>
注意<br/>

The CLI is now in Release Candidate (RC). If you are updating from a beta version, check out our RC Update Guide.<br/>
CLI现在处于Release Candidate（RC）。 如果您正在从测试版更新，请查看我们的RC更新指南。(就是说不要在使用测试beta版本了，至少用使用RC版本)<br/>

If you wish to collaborate, check out our issue list.<br/>
如果您希望协作，请查看我们的问题列表。<br/>

Before submitting new issues, have a look at issues marked with the type: faq label.<br/>
在提交新问题之前，请查看标记有类型：faq标签的问题(issues)。<br/>

Prerequisites<br/>
先决条件<br/>
Both the CLI and generated project have dependencies that require Node 6.9.0 or higher, together with NPM 3 or higher.<br/>
CLI和生成的项目都具有需要node 6.9.0或更高版本以及NPM 3或更高版本的依赖关系。<br/>

Table of Contents:目录<br/>
Installation:安装<br/>
Usage:用法<br/>
Generating a New Project:生成新项目<br/>
Generating Components, Directives, Pipes and Services:生成组件，指令，管道和服务<br/>
Updating Angular CLI:更新Angular CLI<br/>
Development Hints for hacking on Angular CLI:开发提示在Angular CLI上的黑客<br/>
Documentation:文档<br/>
License:执照<br/>

Installation:安装<br/>
BEFORE YOU INSTALL: please read the prerequisites<br/>
在安装之前：请阅读前提条件<br/>
npm install -g @angular/cli<br/>

Usage：用法<br/>
ng help<br/>

Generating and serving an Angular project via a development server<br/>
通过开发服务器生成和提供Angular项目<br/>

ng new PROJECT_NAME ：例如  ng  new  Uniportal<br/>
cd PROJECT_NAME<br/>
ng serve<br/>

Navigate to http://localhost:4200/. The app will automatically reload if you change any of the source files.<br/>
导航到http://localhost：4200/。 如果您更改任何源文件，应用程序将自动重新加载。<br/>

You can configure the default HTTP host and port used by the development server with two command-line options :<br/>
ng serve --host 0.0.0.0 --port 4201<br/>
您可以使用两个命令行选项配置开发服务器使用的默认HTTP主机和端口：(就是说可以同时调试两个程序，在不同的端口)<br/>
ng serve --host 0.0.0.0 --port 4201<br/>

Generating Components, Directives, Pipes and Services<br/>
You can use the ng generate (or just ng g) command to generate Angular components:<br/>
生成组件，指令，管道和服务<br/>
您可以使用ng generate（或just ng g）命令生成Angular组件<br/>

ng generate component my-new-component<br/>
ng g component my-new-component # using the alias<br/>
ng generate component my-new-component<br/>
ng g component my-new-component＃使用别名<br/>

'# components support relative path generation<br/>
'# if in the directory src/app/feature/ and you run<br/>
ng g component new-cmp<br/>
'＃组件支持相对路径生成<br/>
'＃如果在目录src/app/feature/中运行<br/>
ng g component new-cmp<br/>

'# your component will be generated in src/app/feature/new-cmp<br/>
'# but if you were to run<br/>
ng g component ../newer-cmp<br/>
'# your component will be generated in src/app/newer-cmp<br/>
'＃你的组件将在src/app/feature/new-cmp中生成<br/>
'＃但是如果你要run<br/>
ng g component ../newer-cmp<br/>
'＃你的组件将在src/app/newer-cmp中生成<br/>

You can find all possible blueprints in the table below:<br/>
您可以在下表中找到所有可能的蓝图：<br/>

Scaffold	Usage<br/>
Component	ng g component my-new-component   产生一个组件<br/>
Directive	ng g directive my-new-directive   产生一个指令<br/>
Pipe	        ng g pipe my-new-pipe             产生一个管道<br/>
Service	        ng g service my-new-service       产生一个服务<br/>
Class    	ng g class my-new-class           产生一个新的类<br/>
Guard	        ng g guard my-new-guard           产生一个新的守卫<br/>
Interface	ng g interface my-new-interface   产生一个新的interface<br/>
Enum	        ng g enum my-new-enum             产生一个新的枚举<br/>
Module	        ng g module my-module             产生一个新的模块<br/>
<br/>

Updating Angular CLI:更新Angular CLI<br/>

If you're using Angular CLI beta.28 or less, you need to uninstall angular-cli package. It should be done due to changing of package's name and scope from angular-cli to @angular/cli:<br/>
如果您使用Angular CLI beta.28或更低版本，则需要卸载angular-cli软件包。 应该这样做，因为将包名和范围从angular-cli更改为@ angular / cli：<br/>

npm uninstall -g angular-cli<br/>
npm uninstall --save-dev angular-cli<br/>

To update Angular CLI to a new version, you must update both the global package and your project's local package.
要将Angular CLI更新到新版本，必须同时更新全局包和项目的本地包。<br/>
Global package:全局包<br/>

npm uninstall -g @angular/cli<br/>
npm cache clean<br/>
npm install -g @angular/cli@latest<br/>

Local project package:本地项目包：<br/>
rm -rf node_modules dist <br/>
'# use rmdir /S/Q node_modules dist in Windows Command Prompt; use rm -r -fo node_modules,dist in Windows PowerShell<br/>
npm install --save-dev @angular/cli@latest<br/>
npm install<br/>

You can find more details about changes between versions in CHANGELOG.md.<br/>
您可以在CHANGELOG.md中找到有关版本之间更改的更多详细信息。<br/>

Development Hints for hacking on Angular CLI:开发提示在Angular CLI上的黑客<br/>

Working with master<br/>

git clone https://github.com/angular/angular-cli.git<br/>
cd angular-cli<br/>
npm link<br/>


Documentation<br/>
文档
The documentation for the Angular CLI is located in this repo's wiki.<br/>
angular  ClI的文档都在这个专题的wiki上面<br/>
License:许可证<br/>
MIT:麻省理工学院<br/>