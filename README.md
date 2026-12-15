# 基于HTML5的森林环保

**项目编号** `A-031`  
**技术栈** 见项目说明

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-031，基于HTML5的森林环保」。具体材料以回复为准。

## 项目简介

随着政务治理信息化建设的推进，政府部门对业务办理的规范性、数据留痕的完整性以及查询统计的实时性提出了更高要求。在森林环保这类场景中，业务通常横跨业务数据、用户、统计等多个环节，参与者既有辖区群众，也有后台管理人员。

为管理员提供基础数据等后台管理能力，保证基础数据可维护、业务记录可追溯。

**功能范围覆盖**　环保专题图文、物种图鉴、互动问答、主题分类浏览、留言讨论、内容发布维护。

在部署上只依赖 Python 运行环境与 MySQL，不引入 Redis、消息队列等中间件，保证在单机上可完整运行。

#### 适用角色

- **管理员**　系统最高权限，负责全局监管、用户管理、数据维护、统计分析。
- **普通用户**　注册登录后使用系统的核心业务功能。

#### 核心功能

**页面结构与交互**

- **所有页面共用同一套版式**　顶部为 navbar 导航条（品牌名 + 菜单 + 当前用户），主体为内容区，管理端页面在左侧多一列功能菜单，窄屏时自动收起。
- admin-activities.html｜森林环保系统 - 活动管理 —— 管理端首页页面，内联脚本 1 段负责数据渲染。
- admin-articles.html｜森林环保系统 - 内容管理 —— 管理端列表页页面，数据表格列为 文章、分类、作者、发布时间、阅读量、状态、操作，内联脚本 1 段负责数据渲染。
- admin-home.html｜森林环保系统 - 管理后台 —— 管理端列表页页面，数据表格列为 用户、手机号、注册时间、地区、状态，内联脚本 1 段负责数据渲染。
- forest-knowledge.html｜森林环保系统 - 森林科普 —— 内容展示页页面，内联脚本 1 段负责数据渲染。
- user-home.html｜森林环保系统 - 用户首页 —— 内容展示页页面，内联脚本 1 段负责数据渲染。

系统共 12 个页面，按用途分为内容展示页 4 个、管理端列表页 4 个、管理端首页 1 个、登录页 1 个、注册页 1 个、个人中心 1 个，全部页面共用同一套导航与版式。

样式写在各页 的内联 中，用 CSS3 的 Flex 布局做左右分栏，媒体查询在窄屏时把侧边栏折叠为顶部菜单。交互写在页面底部的内联 中，不依赖 jQuery 或任何前端框架。

表格数据由页面内数组渲染。顶部搜索框按关键字过滤。每行的「编辑 / 删除」按钮通过 DOM 事件定位到对应记录，删除后重绘表格。

表单校验用户名长度、两次密码一致、邮箱格式，通过后写入演示用户列表并跳回登录页。

- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。四个层次全部在浏览器内完成，不需要服务端参与。页面之间通过 location.href 与表单 action 跳转。

本系统前端为静态页面，未使用前端框架，页面之间通过超链接跳转，数据由后端模板或接口直接渲染。

## 界面截图

[![演示视频 00:25](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-031/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-031/01.jpg)
[![演示视频 00:34](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-031/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-031/02.jpg)

[![演示视频 00:47](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-031/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-031/03.jpg)
[![演示视频 01:06](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-031/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-031/04.jpg)

[![演示视频 01:24](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-031/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-031/05.jpg)
[![演示视频 01:28](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-031/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-031/06.jpg)

[![演示视频 01:31](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-031/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-031/07.jpg)
[![演示视频 01:42](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-031/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-031/08.jpg)

图片来自演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-031」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
