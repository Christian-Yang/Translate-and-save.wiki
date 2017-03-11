Home  首页<br/>
Angular CLI<br/>

Overview<br/>
概述<br/>
The Angular CLI is a tool to initialize, develop, scaffold and maintain Angular applications<br/>
Angular CLI是初始化，开发，支持和维护Angular应用程序的工具

Getting Started<br/>
入门<br/>
To install the Angular CLI:<br/>
要安装Angular CLI：<br/>
npm install -g @angular/cli<br/>
Generating and serving an Angular project via a development server Create and run a new project:<br/>
通过开发服务器生成和提供Angular项目创建并运行一个新项目：<br/>
ng new my-project<br/>
cd new-project<br/>
ng serve<br/>
Navigate to http://localhost:4200/. The app will automatically reload if you change any of the source files.<br/>
导航到http//localhost:4200/。 如果您更改任何源文件，应用程序将自动重新加载。<br/>
Bundling<br/>
捆绑<br/>
All builds make use of bundling, and using the --prod flag in ng build --prod or ng serve --prod will also make use of uglifying and tree-shaking functionality.<br/>
所有构建都使用捆绑，并且在ng build --prod或ng serve --prod中使用--prod标志也将利用丑化和树形抖动功能。<br/>
【uglifying功能是什么？  tree-shaking功能是什么？】<br/>
Running unit tests<br/>
运行单元测试<br/>
ng test<br/>
Tests will execute after a build is executed via Karma, and it will automatically watch your files for changes. You can run tests a single time via --watch=false or --single-run.<br/>
一个karma构建执行之后，test测试才会被执行。并且它将会自动的监视你的文件改变。您可以通过--watch = false或--single-run单次运行测试<br/>
Running end-to-end tests<br/>
运行端到端的测试<br/>

ng e2e<br/>
Before running the tests make sure you are serving the app via ng serve. End-to-end tests are run via Protractor.<br/>
运行测试之前，请确保您通过ng serve运行应用。 端到端测试通过Protractor（量角器）运行<br/>
Additional Commands:附加命令<br/>
ng new<br/>
ng serve<br/>
ng generate<br/>
ng test<br/>
ng e2e<br/>
ng build<br/>
ng get/ng set<br/>
ng docs<br/>
ng eject<br/>
（注意上面的每一个都是一个连接可以点击）<br/>
Additional Information:附加信息<br/>

There are several stories which will walk you through setting up additional aspects of Angular applciations.<br/>
有几个故事，将引导您设置Angular应用程序的其他方面。（注意stories是一个连接可以点击）<br/>