模块(Modules)<br/>
EDIT DOCUMENT<br/>
在模块化编程中，开发者将程序分解成离散功能块(discrete chunks of functionality)，并称之为模块。<br/>

每个模块具有比完整程序更小的接触面，使得校验、调试、测试轻而易举。 精心编写的模块提供了可靠的抽象和封装界限，使得应用程序中每个模块都具有条理清楚的设计和明确的目的。<br/>

Node.js 从最一开始就支持模块化编程。然而，在 web，模块化的支持正缓慢到来。在 web 存在多种支持 JavaScript 模块化的工具，这些工具各有优势和限制。webpack 基于从这些系统获得的经验教训，并将模块的概念应用于项目中的任何文件。<br/>

什么是 webpack 模块<br/>
对比 Node.js 模块，webpack 模块能够以各种方式表达它们的依赖关系，几个例子如下：<br/>

ES2015 import 语句<br/>
CommonJS require() 语句<br/>
AMD define 和 require 语句<br/>
css/sass/less 文件中的 @import 语句。<br/>
样式(url(...))或 HTML 文件(&lg;img src=...&gt;)中的图片链接(image url)<br/>
** webpack 1 需要特定的 loader 来转换 ES 2015 import，然而通过 webpack 2 可以开箱即用。<br/>**
支持的模块类型<br/>
webpack 通过 loader 可以支持各种语言和预处理器编写模块。loader 描述了 webpack 如何处理 非 JavaScript(non-JavaScript) 模块，并且在bundle中引入这些依赖。 webpack 社区已经为各种流行语言和语言处理器构建了 loader，包括：<br/>

CoffeeScript<br/>
TypeScript<br/>
ESNext (Babel)<br/>
Sass<br/>
Less<br/>
Stylus<br/>
总的来说，webpack 提供了可定制的、强大和丰富的 API，允许任何技术栈使用 webpack，保持了在你的开发、测试和生成流程中无侵入性(non-opinionated)。<br/>

有关完整列表，请参考 loader 列表 或 自己编写。<br/>********