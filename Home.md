# Fighting-memes

<h3 id="1">概览</h3>

>`Fighting-memes`（*表情包大战* ），是一个以表情包为基础，融入了战斗系统的`h5`小游戏

***

<h3 id="2">模式介绍</h3>
<h4 id="2.1">基础打斗模式</h4>

类似一般的格斗游戏，把表情包作为玩家操控的角色，可以根据玩家按下不同的按键，切换成不同的形态（表情包），以及打出不同的`技能`、`组合技`还有`必杀技`，具体分为以下几种模式：

* 本机1v1模式：在同一台主机上进行对战的模式
* 联机大乱斗模式：多人联机，自成一队与其他玩家战斗
* 联机组队模式：多人联机，组队对战
* 人机模式：与电脑对抗

<h4 id="2.2">斗图模式</h4>

待定。。。

***

<h3 id="3">开发进度安排</h3>

|时间|任务|完成情况|
|:-:|:-:|:-:|
|2018.2.01~2018.2.01|格斗基础场景搭建|done|
|2018.2.02~2018.2.03|角色（表情包）移动、跳跃以及与场景的互动|done|
|2018.2.04~2018.2.04|单机版（1v1模式）完成|cancel|
|2018.2.05~2018.2.08|联机版开发|done|
|Undetermined|斗图模式开发|
|Undetermined|表情包贴图(或表情包重画？？)，界面优化|
|Undetermined|人机开发|

***

<h3 id="4">其他</h3>
<h4 id="4.1">代码规范</h4>

* [ts-lint](https://palantir.github.io/tslint/rules/)

<h4 id="4.2">学习链接</h4>

* [Socket.io](https://socket.io/docs/)
* [Express](http://www.expressjs.com.cn/4x/api.html)
* [TypeScript](https://www.tslang.cn/docs/home.html)

<h3 id="5">项目说明</h3>
<h4 id="5.1">安装及使用</h4>

* npm install
* npm run build 编译
* npm run watch 编译热更新
* npm run server-start 开启服务器

<h4 id="5.2">结构</h4>

* src/ 所有.ts文件放于此(main.ts为入口文件)
* dist/ 编译后的bundle.js在此文件（该文件夹在编译后会出现）
* resource/ 图片等资源文件放于此
* index.html display
* app.js server