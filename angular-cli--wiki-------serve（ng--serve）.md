ng serve<br/>
ng serve 命令<br/>
Overview<br/>
概览<br/>
ng serve builds the application and starts a web server<br/>
ng服务构建应用程序并启动Web服务器
Options<br/>
选项：
--watch (-w) rebuild when files change<br/>
--watch（-w）文件更改时重建<br/>

--port (-p) port to serve the application on<br/>
--port（-p）端口，用于为应用程序提供服务<br/>

--host (-H) host where to listen<br/>
--host（-H）主机在哪里听<br/>

--proxy-config (-pc) proxy configuration file<br/>
--proxy-config（-pc）代理配置文件<br/>
--live-reload (-lr) flag to turn off live reloading<br/>
--live-reload（-lr）标志以关闭实时重新加载<br/>
--live-reload-client specify the URL that the live reload browser client will use<br/>
--live-reload-client指定实时重载浏览器客户端将使用的URL<br/>

--ssl flag to turn on SSL<br/>
--ssl标志以打开SSL<br/>
--ssl-key path to the SSL key<br/>
- SSL密钥的-ssl-key路径<br/>
--ssl-cert path to the SSL cert<br/>
- SSL证书的-ssl-cert路径<br/>

--open (-o) opens the app in the default browser<br/>
--open（-o）在默认浏览器中打开应用程序<br/>
--hmr use hot module reload<br/>
--hmr使用热模块重新加载<br/>
--target (-t) define the build target<br/>
--target（-t）定义构建目标<br/>

--environment (-e) defines the build environment<br/>
--environment（-e）定义构建环境<br/>
--prod flag to set build target and environment to production<br/>
--prod标志将生成目标和环境设置为生产<br/>
--dev flag to set build target and environment to development<br/>
--dev标志设置构建目标和环境到开发<br/>
--output-path (-po) path where output will be placed<br/>
--output-path（-po）将放置输出的路径<br/>
--aot flag whether to build using Ahead of Time compilation<br/>
--aot标志是否使用Ahead of Time编译进行构建<br/>
--sourcemap (-sm) output sourcemaps<br/>
--sourcemap（-sm）输出源映射<br/>

--vendor-chunk (-vb) use a separate bundle containing only vendor libraries<br/>
--vendor-chunk（-vb）使用一个只包含供应商库的单独的bundle<br/>
--base-href (-bh) base url for the application being built<br/>
--base-href（-bh）正在构建的应用程序的基本URL<br/>

--deploy-url (-d) url where files will be deployed<br/>
--deploy-url（-d）将部署文件的URL<br/>
--verbose (-v) adds more details to output logging<br/>
--verbose（-v）向输出日志记录添加更多详细信息<br/>
--progress (-pr) log progress to the console while building<br/>
--progress（-pr）日志在构建时进度到控制台<br/>

--extract-css (-ec) extract css from global styles onto css files instead of js ones<br/>
--extract-css（-ec）从全局样式提取css到css文件而不是js<br/>
--output-hashing define the output filename cache-busting hashing mode<br/>
--output-hashing定义输出文件名cache-busting哈希模式<br/>
--poll enable and define the file watching poll time period (milliseconds)<br/>
--poll启用和定义查看轮询时间周期的文件（毫秒）<br/>