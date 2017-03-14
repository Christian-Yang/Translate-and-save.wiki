```//file:helpers.js
/**
 * @author: @AngularClass
 */
var path = require('path');

const EVENT = process.env.npm_lifecycle_event || '';

// Helper functions
var ROOT = path.resolve(__dirname, '..');

function hasProcessFlag(flag) {
  return process.argv.join('').indexOf(flag) > -1;
}

/*
ES6新增includes()、startsWith()、endsWith()
includes()：返回布尔值，表示是否找到了参数字符串
这个函数的参数和indexof()函数一样
*/
//判断控制台操作的命令是否有flag这个标志。
function hasNpmFlag(flag) {
  return EVENT.includes(flag);
}

function isWebpackDevServer() {
  return process.argv[1] && !! (/webpack-dev-server/.exec(process.argv[1]));
}
/*
（1）这个path.join是一个函数，是用来拼接字符串的。
	//path.join([path1],[path2]..[pathn]);
     [path1] 路径或表示目录的字符，
   var path1 = 'path1', path2 = 'path2//pp\\',path3 = '../path3';
   var myPath = path.join(path1, path2, path3);
   console.log(myPath); //path1\path2\path3
（2）这个bind函数应该是，JavaScript中bind函数，这个函数用来创建一个新函数

最终var root = path.join.bind(path, ROOT);这个函数什么意思看不太懂，
但是这个东西是一个函数，这个函数传递一个参数root('dist')，那么就会在生成一个
新目录，比如我在：C:\nodeWork> 运行这个函数，并且传递了一个dist参数，
那么就会生成一个C:\dists目录。

*/
var root = path.join.bind(path, ROOT);

//导出如下功能，供其他模块使用
exports.hasProcessFlag = hasProcessFlag;
exports.hasNpmFlag = hasNpmFlag;
exports.isWebpackDevServer = isWebpackDevServer;
exports.root = root;
```