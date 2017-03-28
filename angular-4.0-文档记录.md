原文被墙了，但是国内有人把这个文章引进来了，地址为：http://www.tuicool.com/articles/7jqIbuz<br/>
Angular version 4.0.0 - invisible-make over - is now available. This is a major release following our announced adoption of Semantic Versioning , and is backwards compatible with 2.x.x for most applications.<br/>
angular4.0.0版 - 隐形 - 结束 - 现在可用。 这是我们宣布采用**语义版本控制**后的主要版本，并且向大多数应用程序向后**兼容2.x.x**。<br/>
We are very excited to share this release with the community, as it includes some major improvements and functionality that we have been working on for the past 3 months. We’ve worked hard to make sure that it’s easy for developers to update to this release.<br/>
我们很高兴与社区分享这个版本，因为它包括我们在过去3个月中一直在努力的一些重大改进和功能。 我们已经努力确保开发人员可以轻松更新此版本。<br/>
**What’s New**<br/>
Smaller & Faster<br/>
新特性是什么？  更小&更快
In this release we deliver on our promise to make Angular applications smaller and faster. By no mean are we done yet, and you'll see us being focused on making further improvements in the coming months.<br/>
在这个版本中，我们履行我们的承诺，使Angular应用程序更小更快。 我们完全没有意义，你会看到我们将重点放在未来几个月进一步改进【未来几个月还有重大的改进】。<br/>

View Engine<br/>
视图引擎
We’ve made changes under to hood to what AOT generated code looks like. These changes reduce the size of the generated code for your components by around 60%  in most cases. The more complex your templates are, the higher the savings.<br/>
我们已经对AOT生成的代码看起来进行了更改。 在大多数情况下，这些更改会将生成的代码的大小减少约60％。 模板越复杂，节省越多。
During our release candidate period, we heard from many developers that migrating to 4 reduced their production bundles by hundreds of kilobytes.<br/>
在我们发布候选版本期间，我们从许多开发人员那里听到，迁移到angular 4个生产包的数量减少了几千千字节。
Read the Design Doc to learn more about what we did with the View Engine.<br/>
阅读设计文档，了解我们使用View Engine所做的更多信息。<br/>

Animation Package<br/>
动画包<br/>
We have pulled animations out of @angular/core and into their own package. This means that if you don’t use animations, this extra code will not end up in your production bundles.<br/>
我们已经将动画从@angular/core中拉回到自己的包中。 这意味着如果您不使用动画，这个额外的代码不会最终在您的生产包中。<br/>
This change also allows you to more easily find documentation and to take better advantage of autocompletion. You can add animations yourself to your main NgModule by importing BrowserAnimationsModule from @angular/platform-browser/animations .<br/>
此更改还允许您更轻松地查找文档，并更好地利用自动完成。 您可以通过从@angular/platform-browser/animations导入BrowserAnimationsModule，将自己的动画添加到您的主要NgModule中。
<br/>

New Features<br/>
新特质
Improved *ngIf and *ngFor<br/>
改进了*ngIf 和 *ngFor<br/>

Our template binding syntax now supports a couple helpful changes. You can now use an if/else style syntax, and assign local variables such as when unrolling an observable.<br/>
我们的模板绑定语法现在支持几个有用的更改。 现在可以使用if / else样式语法，并分配局部变量，例如在展开observable时。<br/>
`< div * ngIf = "userList | async as users; else loading" >
< user -profile * ngFor = "let user of users; count as count" [ user ]= "user" >
</ user -profile >
< div >{{count}} total users</ div >
</ div >
< ng -template # loading >Loading...</ ng -template >`
<br/>
Angular Universal<br/>
Angular通用<br/>
Universal, the project that allows developers to run Angular on a server, is now up to date with Angular again, and this is the first release since Univesal, originally a community-driven project, was adopted by the Angular team. This release now includes the results of the internal and external work from the Universal team over the last few months. The majority of the Universal code is now located in @angular/platform-server .<br/>
通用，允许开发人员在服务器上运行Angular的项目现在更新为Angular，这是Angular团队采用的Univesal（最初是社区驱动的项目）以来的第一个版本。 该版本现在包括过去几个月来自Universal团队的内部和外部工作的结果。 通用代码的大部分现在位于@ angular / platform-server中。<br/>
To learn more about taking advantage of Angular Universal, take a look the new renderModuleFactory method in @angular/platform-server , or Rob Wormald’s Demo Repository . More documentation and code samples are forthcoming.<br/>

要了解有关利用Angular Universal的更多信息，请查看@angular/platform-server或Rob Wormald的Demo Repository中的新的renderModuleFactory方法。 更多的文档和代码示例即将到来。<br/>

TypeScript 2.1 and 2.2 compatibility<br/>
TypeScript 2.1和2.2的兼容性<br/>
We’ve updated Angular to a more recent version of TypeScript. This will improve the speed of ngc and you will get better type checking throughout your application.<br/>
我们已将Angular更新为更新版本的TypeScript。 这将提高ngc的速度，您将在整个应用程序中获得更好的类型检查。<br/>
Source Maps for Templates<br/>
模板源映射<br/>
Now when there is an error caused by something in one of your templates, we generate source maps that give a meaningful context in terms of the original template.<br/>
现在，当您的一个模板中的某些内容发生错误时，我们会生成源映射，从而为原始模板提供有意义的上下文。<br/>
Packaging Changes<br/>
<br/>
Flat ES Modules (Flat ESM / FESM)<br/>

We now ship flattened versions of our modules ("rolled up" version of our code in the EcmaScript Module format, see example file ). This format should help tree-shaking, help reduce the size of your generated bundles, and speed up build, transpilation, and loading in the browser in certain scenarios.<br/>
<br/>
Read more about the importance of Flat ES Modules in "The cost of small modules" <br/>
<br/>