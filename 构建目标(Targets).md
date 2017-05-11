因为服务器和浏览器代码都可以用 JavaScript 编写，所以 webpack 提供了多种构建目标(target)，你可以在你的 webpack 配置中设置。<br/>
【换句话说，就是你用webpack来编译你的程序，你想让你生成的东西是用于服务器端还是用于浏览器端，可以通过Targets来进行配置】<br/>
 webpack 的 target 属性不要和 output.libraryTarget 属性混淆。有关 output 属性的更多信息，请查看我们的指南。<br/>
用法<br/>
要设置 target 属性，只需要在你的 webpack 配置中设置 target 的值。<br/>
```
webpack.config.js

module.exports = {
  target: 'node'
};
```
在上面例子中，使用 node webpack 会编译为用于「类 Node.js」环境（使用 Node.js 的 require ，而不是使用任意内置模块（如 fs 或 path）来加载 chunk）。<br/>

每个target都有各种部署(deployment)/环境(environment)特定的附加项，以支持满足其需求。查看target 的可用值。<br/>

 Further expansion for other popular target values<br/>
多个 Target<br/>
尽管 webpack 不支持向 target 传入多个字符串，你可以通过打包两份分离的配置来创建同构的库：<br/>
```
webpack.config.js

var path = require('path');
var serverConfig = {
  target: 'node',
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: 'lib.node.js'
  }
  //…
};

var clientConfig = {
  target: 'web', // <=== 默认是 'web'，可省略
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: 'lib.js'
  }
  //…
};

module.exports = [ serverConfig, clientConfig ];
```

上面的例子将在你的 dist 文件夹下创建 lib.js 和 lib.node.js 文件。<br/>

资源<br/>
从上面的选项可以看出有多个不同的部署目标可供选择。下面是一个示例列表，以及你可以参考的资源。<br/>

compare-webpack-target-bundles：有关「测试和查看」不同的 webpack target 的大量资源。也有大量 bug 报告。<br/>
使用 webpack 构建 electron.js 和浏览器 target：<br/>
 Need to find up to date examples of these webpack targets being used in live code or boilerplates.<br/>