## 前言

随着我国城市化进程的加快，人们生活节奏日益加快，家政服务行业逐渐成为人们生活中不可或缺的一部分。针对这一市场需求，我们开发了这款基于SSM框架的同城家政服务项目。

## 内容介绍

本项目是一个同城家政服务平台，主要提供家政服务预约、查询、支付等功能。用户可以通过平台轻松找到合适的家政服务人员，同时服务人员也可以通过平台接到更多的订单。项目采用前后端分离的设计，后端采用Java语言，前端使用Uniapp框架。

## 技术介绍

### 语言：Java

### 使用框架：

- Spring
- Spring MVC
- MyBatis
- 微信小程序

### 前端技术：

- JS
- Vue
- CSS3
- Uniapp

### 开发工具：

- IDEA/Eclipse
- Uniapp

### 数据库：

- MySQL 5.7/8.0

### 数据库管理工具：

- phpstudy/Navicat

### JDK版本：

- jdk1.8

### Maven：

- apache-maven 3.8.1-bin

### 前端环境：

- Node.Js 12\14\16

## 核心代码

以下是一段关于家政服务查询的核心代码：

```java
// HomeServiceController.java
@RestController
@RequestMapping("/homeService")
public class HomeServiceController {

    @Autowired
    private HomeServiceService homeServiceService;

    @GetMapping("/list")
    public ResponseEntity<List<HomeService>> listHomeServices(@RequestParam("city") String city,
                                                             @RequestParam("serviceType") String serviceType) {
        List<HomeService> homeServices = homeServiceService.listHomeServices(city, serviceType);
        return ResponseEntity.ok(homeServices);
    }
}
```

## 免费源码获取

```
5000套系统成品在线演示视频，复制到流浪器： 
```
```
https://www.yuque.com/yuqueyonghux32e1j/kxdc9g/ad8oz3bamkxmay0e#Cxun
```
![下载](https://img12.360buyimg.com/ddimg/jfs/t1/339687/11/1349/28408/68ad865fF412d7877/adaa650483a100f2.jpg)

## 项目截图
![封面图片](https://img12.360buyimg.com/ddimg/jfs/t1/349389/28/3129/80195/68c5a666F92f89120/8f4b6059ef0cf702.jpg)

![介绍图片](https://img14.360buyimg.com/ddimg/jfs/t1/347007/5/3075/11334/68c5a63eFa4db1247/75ac982edd33de15.jpg)

![介绍图片](https://img14.360buyimg.com/ddimg/jfs/t1/334628/29/12907/9598/68c5a63eF64a330b8/edc0a0961d22b5e5.jpg)

![介绍图片](https://img11.360buyimg.com/ddimg/jfs/t1/350404/23/3098/13349/68c5a63eF1fe84f00/5ee25ac25d2f7358.jpg)

![介绍图片](https://img11.360buyimg.com/ddimg/jfs/t1/337949/18/10330/23293/68c5a63eF4c2f8937/65e355add02adb10.jpg)

![介绍图片](https://img13.360buyimg.com/ddimg/jfs/t1/327925/3/19839/16801/68c5a63fFca8edf86/6c9d29f4a7445cc8.jpg)

![介绍图片](https://img13.360buyimg.com/ddimg/jfs/t1/330142/21/12941/23337/68c5a63fF024ffdc2/d8ef380558dc3425.jpg)

![介绍图片](https://img13.360buyimg.com/ddimg/jfs/t1/345965/9/3181/39652/68c5a640F1f2b2f07/da746fc31d47193b.jpg)

![介绍图片](https://img12.360buyimg.com/ddimg/jfs/t1/332201/21/13002/16000/68c5a640F74172223/285e386f54af860b.jpg)

![介绍图片](https://img14.360buyimg.com/ddimg/jfs/t1/336370/3/10302/30858/68c5a641F15eabd64/ee17bffa0f2e7df7.jpg)


## 万字文档
![文档介绍](https://img14.360buyimg.com/ddimg/jfs/t1/338393/1/3576/156947/68b1ad0cF74dc525c/ff9cd6c574295685.jpg)
