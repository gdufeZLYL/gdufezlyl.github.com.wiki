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
2. 文件上传
3. 文件下载
4. 消息传输（聊天室）
5. 桌面广播

***
## Product Backlog
<table>
     <tr><td colspan="6" align="center">产品BACKLOG</td></tr>
     <tr>
         <td>ID</td>
         <td>Name</td>
         <td>Impl</td>
         <td>Est</td>
         <td>How to Demo</td>
         <td>Notes</td>
     </tr>
     <tr>
         <td>1</td>
         <td>登录界面(学生端）</td>
         <td>40</td>
         <td>1</td>
         <td>学生输入个人信息登录系统
         </td>
         <td>无
         </td>
     </tr>
     <tr>
         <td>2</td>
         <td>学生主页面(学生端）</td>
         <td>35</td>
         <td>1</td>
         <td>登录系统后，显示学生基本信息，学生在该页面可以文件上传、文件下载、进入聊天室
         </td>
         <td>无
         </td>
     </tr>
     <tr>
         <td>3</td>
         <td>教师主页面（教师端）</td>
         <td>35</td>
         <td>1</td>
         <td>教师登录系统后显示帮助教师桌面监控学生端，教师可以通过该页面进入聊天室
         </td>
         <td>无
         </td>
     </tr>
     <tr>
         <td>4</td>
         <td>远程桌面监控（教师端）</td>
         <td>30</td>
         <td>7</td>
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
         <td>文件上传（教师端/学生端）</td>
         <td>15</td>
         <td>7</td>
         <td>登录进入系统，点击“文件
             上传”，选择要上传的文件
             返回上传文件成功或者失败
         </td>
         <td>无
         </td>
     </tr>
     <tr>
         <td>6</td>
         <td>文件下载（教师端/学生端）</td>
         <td>15</td>
         <td>7</td>
         <td>登录进入系统，点击“文件
             下载”，选择要下载的文件
             返回上传文件成功或者失败
         </td>
         <td>无
         </td>
     </tr>
     <tr>
         <td>7</td>
         <td>进入聊天室（教师端/学生端）</td>
         <td>10</td>
         <td>7</td>
         <td>登录进入系统，点击“进入
             聊天室”，聊天室显示“某学
             生或老师进入聊天室”
         </td>
         <td>无
         </td>
     </tr>
</table>

***
## Architecture & Design
1.用例图： 
![UseCaseDiagram](https://github.com/gdufeZLYL/gdufezlyl.github.com/blob/master/UseCaseDiagram/1.png)
***
## Sprint Planning
[Sprint Planning1](https://github.com/gdufeZLYL/gdufezlyl.github.com/wiki/Sprint-Planning1(2016.9.29))<br>
[Sprint Planning2](https://github.com/gdufeZLYL/gdufezlyl.github.com/wiki/Sprint-Planning2(2016.10.8))
***
## Scrum Meeting
--------------------------------------Scrum Meeting1（2016.9.23）------------------------------<br>
1. 学习servlet、jsp<br>
2. 初步完成用户登录以及用户信息传输<br>
3. 完成JDBC连接MySQL<br>
4. 初步认识socket网路编程<br>
5. 开始学习开发用户在线聊天<br>
-----------------------------------------------------------------------------------------------------<br><br>
--------------------------------------Scrum Meeting2（2016.9.29）------------------------------<br>
### 1. 上周干了什么？
   小组一开始基于Web开发远程桌面系统的设计存在技术层面问题，所以本周将重新开始基于桌面程序开发远程
   桌面系统的设计.<br>
### 2. 下周要干什么？
   曾庆熙(ID:gdufeZLYL):重新设计wiki，负责更新wiki，学习socket网络编程和多线程编程，负责教师端（监控端）桌面监控的编写实现，基本实        现远程桌面监控.<br>
   杨晓城(ID:yxc888):完成学生端和教师端登录界面设计，以及实现登录界面跳转<br>
   梁伟宏(ID:hoong123):学习socket网络编程和多线程编程，和志云合作完成学生端桌面图像传输到教师端的编写<br>
   李志云(ID:nimahai)::学习socket网络编程和多线程编程，和伟宏合作完成学生端桌面图像传输到教师端的编写<br>
### 3. 有什么问题？
   * Java图形界面数据获得以及界面跳转，事件触发
   * 不熟悉socket网络编程,以及怎么实现桌面屏幕的捕捉
   * 不熟悉多线程编程，难以实现多学生端连接教师端<br>
-----------------------------------------------------------------------------------------------------<br><br>

***
## Demo & Retrospectives
1.demo2:
 ![demo2](https://github.com/gdufeZLYL/gdufezlyl.github.com/blob/master/demo/demo2.gif)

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