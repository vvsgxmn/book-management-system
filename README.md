# 基于SpringBoot+Vue的图书管理系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向中小型图书馆、校园图书室与社区图书角场景的数字化图书管理平台，针对传统手工登记借还易出错、馆藏在馆状态不透明以及借阅数据统计困难等痛点，将图书分类编目、多维检索、在线借还流转、收藏评论互动以及公告管控整合于统一前后端分离工程中，构建“编目上架—检索借阅—归还核销—统计运营”的完整图书管理闭环。

系统采用 Spring Boot + MyBatis + Vue3 前后端分离架构，实现普通读者与图书管理员双角色界面分流与身份校验；内置图书在馆库存与借阅状态流转、管理员强行归还管控、封面文件统一管理及 ECharts 馆藏数据可视化看板等核心功能，适合作为毕业设计、课程设计与轻量级馆藏信息化实践参考。

## 主要功能模块

- **双端登录与账户管理**：支持图书管理员与普通读者注册登录及角色权限隔离，提供个人信息维护、登录密码修改以及后台用户账号的统一管控功能
- **首页仪表盘与数据概览**：集成 ECharts 图表与卡片化展示，实时统计全馆图书总量、分类数量、借阅记录数及注册用户规模，直观呈现馆藏动态
- **图书信息维护与检索**：支持图书信息的新增、编辑、删除与封面图片上传，读者与管理员均可通过书名、作者及图书类型进行多维度分页检索
- **图书分类体系管理**：支持管理员灵活维护图书分类目录，实现图书类型的新增、修改与删除操作，并与前台图书筛选及统计报表联动更新
- **在线借阅与归还流转**：完整记录图书借出与归还状态，支持读者在线发起借阅归还及管理员监控借阅记录、按条件筛选查询与强行归还处理
- **图书收藏与评论互动**：读者可将感兴趣的图书加入个人收藏夹以便快速查找，同时支持在图书信息下发表阅读评论与书评交流，提升阅读参与度
- **馆内公告发布与管理**：支持图书管理员在线编辑、发布、修改和删除系统公告，及时向读者端推送新书上架通知、开馆安排与借阅规范信息
- **文件与封面资源管理**：提供专门的文件上传与管理视图，统一处理图书封面、用户头像等静态资源存储与调用，保障页面图文展示清晰规范

## 技术架构

- **后端**：Spring Boot 2.5.6 + MyBatis + Lombok
- **前端**：Vue 3.4 + Vue Router + Pinia + Element Plus + Vite + ECharts
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/book-management-system/01-%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="01-登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/book-management-system/08-%E8%AF%BB%E8%80%85%E9%A6%96%E9%A1%B5.png" alt="08-读者首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/book-management-system/02-%E9%A6%96%E9%A1%B5%E4%BB%AA%E8%A1%A8%E7%9B%98.png" alt="02-首页仪表盘" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/book-management-system/03-%E5%9B%BE%E4%B9%A6%E4%BF%A1%E6%81%AF%E7%AE%A1%E7%90%86.png" alt="03-图书信息管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/book-management-system/04-%E5%80%9F%E9%98%85%E4%BF%A1%E6%81%AF%E7%AE%A1%E7%90%86.png" alt="04-借阅信息管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/book-management-system/05-%E5%9B%BE%E4%B9%A6%E7%B1%BB%E5%9E%8B%E7%AE%A1%E7%90%86.png" alt="05-图书类型管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/book-management-system/06-%E5%85%AC%E5%91%8A%E7%AE%A1%E7%90%86.png" alt="06-公告管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/book-management-system/07-%E7%94%A8%E6%88%B7%E7%AE%A1%E7%90%86.png" alt="07-用户管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/book-management-system/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/book-management-system/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/book-management-system/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
