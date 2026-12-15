# 基于SpringBoot+微信小程序的租房管理系统设计与实现

**项目编号** `A-242`  
**技术栈** SpringBoot

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-242，基于SpringBoot+微信小程序的租房管理系统设计与实现」。具体材料以回复为准。

## 项目简介

后台管理系统（Vue3 + Element Plus）：供管理员使用。

后端服务（SpringBoot + MyBatis + MySQL）：提供API接口。

**微信小程序（原生语法）**　供房东和租客使用。

为管理员提供支付、角色、用户、文件、房源、菜单等后台管理能力，保证基础数据可维护、业务记录可追溯。

**功能范围覆盖**　小程序房源浏览、房源发布与审核、条件检索与收藏、预约看房管理、租赁申请与合同、租金押金台账。

#### 适用角色

- **管理员**　系统后台管理，负责用户管理、房源审核、数据统计等。
- **房东**　通过小程序发布房源、管理租赁、处理报修等。
- **租客**　通过小程序查找房源、申请租赁、提交报修等。

#### 核心功能

**首页数据统计（Dashboard）**

- **用户总数统计（饼图**　按角色分布）。
- **房源状态统计（柱状图**　待审核/已上架/已下架/已出租）。
- 月度租赁交易量趋势（折线图）。
- **近期报修处理统计（柱状图**　待处理/处理中/已完成）。

用户列表（分页展示，支持按用户名、角色、状态搜索）。

**房源管理**

房源列表（分页展示，支持按标题、区域、状态、房东搜索）。发布房源（标题、描述、区域、地址、面积、户型、租金、配套设施、房源图片上传）。查看房源浏览量和申请记录。

租赁合同列表（分页展示，支持按状态、房东、租客搜索）。

支付记录列表（分页展示，支持按类型、状态搜索）。

日志列表（分页展示，支持按操作人、操作类型搜索）。

- **注意**　在菜单管理和分配菜单中隐藏菜单管理选项。

上传头像（上传后右上角同步显示）。

处理报修（更新状态、填写处理结果）。

房源搜索（按区域、租金范围、户型、面积筛选）。

提交报修（上传故障图片、描述）。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　用户名 / 密码（MD5加密） / 昵称 / 头像地址 / 手机号 / 邮箱 / 性别（0-未知，1-男，2-女） / 角色类型（ADMIN-管理员，LANDLORD-房东，TENANT-租客）。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

**安全设计**

- **认证机制**　登录成功后签发 Token，后续请求在请求头携带。服务端拦截器统一校验。
- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。
- **连接池**　数据库连接由框架连接池统一管理（HikariCP），避免每次请求新建连接。

#### 系统设计

**技术要求**

文件上传保存到D盘项目同名目录。图片使用上传组件，不使用URL。菜单根据角色权限动态获取。每个表有足够测试数据，创建时间分散在不同日期。

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:13](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-242/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-242/01.jpg)
[![系统首页](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-242/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-242/02.jpg)

[![演示视频 00:13](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-242/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-242/03.jpg)
[![演示视频 00:15](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-242/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-242/04.jpg)

[![演示视频 00:19](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-242/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-242/05.jpg)
[![演示视频 00:28](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-242/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-242/06.jpg)

[![演示视频 00:53](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-242/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-242/07.jpg)
[![演示视频 01:14](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-242/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-242/08.jpg)

[![演示视频 01:20](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-242/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-242/09.jpg)

图片来自演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-242」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
