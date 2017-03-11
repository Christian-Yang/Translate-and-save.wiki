Home  首页<br/>

Angular CLI<br/>

Overview<br/>

The Angular CLI is a tool to initialize, develop, scaffold and maintain Angular applications<br/>

Getting Started<br/>

To install the Angular CLI:<br/>

npm install -g @angular/cli<br/>
Generating and serving an Angular project via a development server Create and run a new project:<br/>

ng new my-project<br/>
cd new-project<br/>
ng serve<br/>
Navigate to http://localhost:4200/. The app will automatically reload if you change any of the source files.<br/>

Bundling<br/>

All builds make use of bundling, and using the --prod flag in ng build --prod or ng serve --prod will also make use of uglifying and tree-shaking functionality.<br/>

Running unit tests<br/>

ng test<br/>
Tests will execute after a build is executed via Karma, and it will automatically watch your files for changes. You can run tests a single time via --watch=false or --single-run.<br/>

Running end-to-end tests<br/>

ng e2e<br/>
Before running the tests make sure you are serving the app via ng serve. End-to-end tests are run via Protractor.<br/>

Additional Commands<br/>

ng new<br/>
ng serve<br/>
ng generate<br/>
ng test<br/>
ng e2e<br/>
ng build<br/>
ng get/ng set<br/>
ng docs<br/>
ng eject<br/>
Additional Information<br/>

There are several stories which will walk you through setting up additional aspects of Angular applciations.<br/>