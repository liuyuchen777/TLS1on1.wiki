# General

## JavaScript/TypeScript

JS最早是网景公司为了在浏览器端对于表单输入内容进行验证设计的语言，因为当时网络带宽比较低，回传服务器再进行验证需要不短的时间，如果验证失败还要反复重复。之后JS几乎成了浏览器环境的标配，用于处理用户于浏览器的交互。之后node.js项目把JS带到了服务端，当然背后的解释器也还是Chrome的JS runtime，V8引擎。JS不同于传统的编程语言，一开始为了客户端设计，其中有很多异步编程的逻辑（你不能按下按钮整个浏览器等下来等网络请求），以及函数式编程的思想。关于这个，你需要着重看一下promise，async/await。另外JS也不算是一个严谨的语言，它甚至没有函数签名，也没有重载之类的概念，一个函数你想传几个参数就传几个，显然并不安全。

针对JS的种种问题，微软推出了Typescript，TS。也就是带上了类型系统的JS。最后TS运行的时候也会被编译为TS。享受JS很多语法糖的同时，加入了编译时检查。

推荐这个在线教程：[https://zh.javascript.info/](https://zh.javascript.info/)

上面的教程看一下第一部分就够了，太细节的就可以先跳过，第二部分的DOM，BOM可以浏览一下，也没必要记细节

如果有闲情逸致可以翻一下红宝书《JavaScript语言高级程序设计》：[[https://raw.githubusercontent.com/Mrrabbitan/learningMaterials/master/JavaScript高级程序设计（第4版）.pdf](https://raw.githubusercontent.com/Mrrabbitan/learningMaterials/master/JavaScript%E9%AB%98%E7%BA%A7%E7%A8%8B%E5%BA%8F%E8%AE%BE%E8%AE%A1%EF%BC%88%E7%AC%AC4%E7%89%88%EF%BC%89.pdf)](https://raw.githubusercontent.com/Mrrabbitan/learningMaterials/master/JavaScript%E9%AB%98%E7%BA%A7%E7%A8%8B%E5%BA%8F%E8%AE%BE%E8%AE%A1%EF%BC%88%E7%AC%AC4%E7%89%88%EF%BC%89.pdf)

TS可以暂时先不看，TS相比于JS额外的东西也比较少：

- 民间教程：[https://ts.xcatliu.com/](https://ts.xcatliu.com/)
- 微软官方教程：[https://www.typescriptlang.org/docs/handbook/intro.html](https://www.typescriptlang.org/docs/handbook/intro.html)

提到JS当然得说前端非常活跃的生态，npm是JS的包管理系统，webpack、vite等负责把写好的代码打包发布。以下这个教程的第一部分很好的介绍了前端工具链：[[https://vue3.chengpeiquan.com/guide.html#一个案例](https://vue3.chengpeiquan.com/guide.html#%E4%B8%80%E4%B8%AA%E6%A1%88%E4%BE%8B)](https://vue3.chengpeiquan.com/guide.html#%E4%B8%80%E4%B8%AA%E6%A1%88%E4%BE%8B)（虽然叫vue教程，第一部分和vue没关系）

JS/TS学习笔记：[https://qiusenwan.notion.site/Frontend-572cc27e53b14ef4a5c6034a6035fb26](https://www.notion.so/Frontend-572cc27e53b14ef4a5c6034a6035fb26)

# Frontend

## React.js

前端主流的框架基本是React，Angular和Vue。Vue是华裔开发的框架，国内和小公司用得比较多，好处是大而全，不用别的插件直接用第一方生态就可以开发。缺点是对新手不太友好，API太多了。

React API非常少，基本上学完JS扩展语法JSX，钩子函数，props就差不多了。推荐直接看官方文档：[https://zh-hans.reactjs.org/docs/getting-started.html](https://zh-hans.reactjs.org/docs/getting-started.html)

# Backend

## Express

Exprss东西不多，可以看官方文档也可以看第三方教程。如果用过任何后端框架，应该上手很快。

Mozilla基金会的教程：[https://developer.mozilla.org/zh-CN/docs/Learn/Server-side/Express_Nodejs](https://developer.mozilla.org/zh-CN/docs/Learn/Server-side/Express_Nodejs)

官方文档：[https://expressjs.com/en/starter/installing.html](https://expressjs.com/en/starter/installing.html)

## MongoDB

NoSQL和SQL之争可以参考DDIA第二章数据模型：[https://github.com/jeffrey-xiao/papers/blob/master/textbooks/designing-data-intensive-applications.pdf](https://github.com/jeffrey-xiao/papers/blob/master/textbooks/designing-data-intensive-applications.pdf)

MongoDB我也在上手，我感觉官方中文文档看起来不错：[https://docs.mongoing.com/](https://docs.mongoing.com/)

其中有一个7天上手教程：[https://mongoing.com/mongodb-beginner-tutorial](https://mongoing.com/mongodb-beginner-tutorial)

Mongoose就直接官方文档：[https://mongoosejs.com/docs/index.html](https://mongoosejs.com/docs/index.html)

# API

## RESTful API

# Attachments

Demo Design PPT：[https://1drv.ms/p/s!Ajvg1cVrPl9fjKkC28zZFzRghcipxw?e=LR9vcA](https://1drv.ms/p/s!Ajvg1cVrPl9fjKkC28zZFzRghcipxw?e=LR9vcA)