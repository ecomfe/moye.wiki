`编订中`

## Moye单测环境搭建

moye目前依靠grunt工具，搭建了基于jasmine-karma的单测环境。环境可以通过以下命令搭建：

```
git clone https://github.com/ecomfe/moye.git
npm install
```
`注意`：单测的默认浏览器是phantomjs，安装过程中可以能出现下载失败、下载速度慢、需要管理员权限等问题。可以在安装依赖前，先将浏览器更换为chrome，并移除phantomjs的依赖。另外，开发机上并没有chrome，还请在本地调试；

## 如何编写单测

moye的单测基于前端测试框架jasmine，版本为1.3。jasmine语法请参看[jasmine入门](http://jasmine.github.io/1.3/introduction.html)；

单测脚本命名需要符合一定格式：`必须`以Spec为结尾，若组件名为`SomeControl.js`, 那么相应的单测脚本名应为`SomeControlSpec.js`。并且放置在test/spec目录中；

## 如何运行单测
运行单测

```
grunt test
```

运行单测，并生成单测覆盖率报告
```
grunt cover
```
报告会被生成到test/coverage下，在浏览器中查看test/coverage/index.html查看结果；

`grunt test` 和 `grunt cover`会在根目录下生成一个 SpecRunner.html，有问题时可以在浏览器中打开这个文件进行调试；

## 配置测试环境

moye的默认测试环境为[phantonjs](http://phantomjs.org/)；可以通过修改Gruntfile.js中karma的配置来更换测试环境；例如将phantomjs更换为chrome和firefox

```
karma: {
    options: {
         configFile: 'test/config.js',
         reporters: 'dots',
         singleRun: true
    },
    dev: {
        browsers: ['Chrome', 'Firefox']
    }
}
```
然后通过运行`grunt karma`来开始测试
