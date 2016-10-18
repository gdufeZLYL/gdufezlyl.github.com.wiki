# Orz to dalao（未完待续，持续更新中...）
## Team
* gdufeZLYL(曾庆熙)
<br>email: 18027894043@163.com<br>
* nimahai  (李志云)
<br>email: 907753094@qq.com<br>
* yxc888   (杨晓城)
<br>email: 546392507@qq.com<br>
* hoong123 (梁伟宏)
<br>email: 895364020@qq.com<br>
<br>
<br>

***
##  Short description
远程桌面监控系统<br>
    该系统分为学生端（被监控端）和教师端（监控端），该系统利用类似机房中的局域网完成教师端（监控端）对学生端（被监控端）进行监控，同时该系统也实现教师端（监控端）和学生端（被监控端）的文件共享、消息传输。

***
##  Software Function
1. 远程桌面监控（finished）
2. 文件上传(学生端)(finished)
3. 文件发送(教师端)
4. 桌面广播

***
## Product Backlog
<table>
     <tr><td colspan="6" align="center">产品BACKLOG</td></tr>
     <tr>
         <td>ID</td>
         <td>Name</td>
         <td>Priority</td>
         <td>How to Demo</td>
         <td>Notes</td>
     </tr>
     <tr>
         <td>1</td>
         <td>学生登录</td>
         <td>40</td>
         <td>学生输入个人信息登录系统
         </td>
         <td>无
         </td>
     </tr>
     <tr>
         <td>2</td>
         <td>学生信息查看、功能选择</td>
         <td>35</td>
         <td>登录系统后，显示学生基本信息，学生在该页面可以文件上传、文件下载、进入聊天室
         </td>
         <td>无
         </td>
     </tr>
     <tr>
         <td>3</td>
         <td>教师对学生桌面监控、功能选择</td>
         <td>35</td>
         <td>教师登录系统后显示帮助教师桌面监控学生端，教师可以通过该页面进入聊天室
         </td>
         <td>无
         </td>
     </tr>
     <tr>
         <td>4</td>
         <td>远程桌面监控(教师端)</td>
         <td>30</td>
         <td>登录进入系统，系统自动对学
             生端监控，如果此时登录学生
             端,教师端自动生成对学生端
             桌面监控
         </td>
         <td>
             获取学生端ip, 利用多线程编程、
             socket网络编程实现
         </td>
     </tr>
     <tr>
         <td>5</td>
         <td>文件上传(学生端)</td>
         <td>15</td>
         <td>登录进入系统，点击“文件
             上传”，选择要上传的文件
             返回上传文件成功或者失败
         </td>
         <td>无
         </td>
     </tr>
     <tr>
         <td>6</td>
         <td>文件发送(教师端)</td>
         <td>15</td>
         <td>教师点击“文件
             发送”，选择要发送的文件
             即可发送指定的文件到学生端电脑桌面
         </td>
         <td>无
         </td>
     </tr>
     <tr>
         <td>7</td>
         <td>桌面广播(教师端)</td>
         <td>10</td>
         <td>教师如果需要向全体学生发布信息，
             教师可以通过“桌面广播”功能向学生信息
         </td>
         <td>无
         </td>
     </tr>
     <tr>
         <td>8</td>
         <td>学生退出系统(学生端)</td>
         <td>10</td>
         <td>学生想下课，可以选择“退出系统”功能完成学生脱离教师端对学生端桌面监控
         </td>
         <td>无
         </td>
     </tr>
</table>

***
## Architecture & Design
1.用例图： 
![UseCaseDiagram](https://github.com/gdufeZLYL/gdufezlyl.github.com/blob/master/UseCaseDiagram/1.png)
4.
![UseCaseDiagram](https://github.com/gdufeZLYL/gdufezlyl.github.com/blob/master/UseCaseDiagram/4.png)
5.
![UseCaseDiagram](https://github.com/gdufeZLYL/gdufezlyl.github.com/blob/master/UseCaseDiagram/5.png)
6.
![UseCaseDiagram](https://github.com/gdufeZLYL/gdufezlyl.github.com/blob/master/UseCaseDiagram/6.png)
7.
![UseCaseDiagram](https://github.com/gdufeZLYL/gdufezlyl.github.com/blob/master/UseCaseDiagram/7.png)
***
## Sprint Planning
[Sprint Planning1](https://github.com/gdufeZLYL/gdufezlyl.github.com/wiki/Sprint-Planning1(2016.9.29))<br>
[Sprint Planning2](https://github.com/gdufeZLYL/gdufezlyl.github.com/wiki/Sprint-Planning2(2016.10.8))
***
## Scrum Meeting
[Scrum Meeting1](https://github.com/gdufeZLYL/gdufezlyl.github.com/wiki/Scrum-Meeting1(2016.9.29))<br>
[Scrum Meeting2](https://github.com/gdufeZLYL/gdufezlyl.github.com/wiki/Scrum-Meeting2(2016.10.8))<br>
[Scrum Meeting3](https://github.com/gdufeZLYL/gdufezlyl.github.com/wiki/Scrum-Meeting3(2016.10.13))

***
## Demo & Retrospectives
1.demo2:学生登录 && 功能&& 桌面监控
 ![demo2](https://github.com/gdufeZLYL/gdufezlyl.github.com/blob/master/demo/demo2.gif)
2.demo3:学生文件上传
 ![demo3](https://github.com/gdufeZLYL/gdufezlyl.github.com/blob/master/demo/demo3.gif)
3.demo4:教师文件发送
 ![demo4](https://github.com/gdufeZLYL/gdufezlyl.github.com/blob/master/demo/demo4.gif)

***
## Testing

***
## Process description

***
## Communications

***
## Calendar

***
## Tools
* MyEclipse 2014
* MySQL