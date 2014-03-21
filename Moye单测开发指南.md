`编订中`

## Moye单测环境搭建

moye目前依靠grunt工具，搭建了基于jasmine-karma的单测环境。环境可以通过以下命令搭建：

```
git clone https://github.com/ecomfe/moye.git
npm install
```
`注意`：单测的默认浏览器是phantomjs，安装过程中可以能出现下载失败、下载速度慢、需要管理员权限等问题；

运行单测

```
grunt test
```

生成单测覆盖率报告
```
grunt cover
```
报告会被生成到test/coverage下，在浏览器中查看test/coverage/index.html查看结果；

jasmine是单测脚本框架，目前版本为1.3。单测脚本的语法请参看[jasmine入门](http://jasmine.github.io/1.3/introduction.html)；

单测脚本命名需要符合一定格式：`必须`以Spec为结尾，若组件名为`SomeControl.js`, 那么相应的单测脚本名应为`SomeControlSpec.js`。并且放置在test/spec目录中；

