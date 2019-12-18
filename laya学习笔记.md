解决LayaBox2.2.0beta4版本TS项目无法断点问题  
compile.js中的sourcemap属性修改为true  
![修改compile.js](https://s2.ax1x.com/2019/12/11/QrlbPH.png)
修改config.json中sourceMap属性为true  
![修改config.json](https://s2.ax1x.com/2019/12/11/QrloVO.png)  

可以通过单点调试查看js源码  

当我们用TS版本开发时，如果想修改引擎源码，则需要到JS里修改（通过搜索 var空格类名 再加上检测大小写即可定位你要修改的类）

官方文档 LayaAir脚本参数说明：

