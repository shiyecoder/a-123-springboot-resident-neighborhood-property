# 基于SpringBoot+Vue的居民小区物业管理系统

**项目编号** `A-123`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-123，基于SpringBoot+Vue的居民小区物业管理系统」。具体材料以回复为准。

## 项目简介

本系统是一个基于B/S架构的居民小区物业管理系统，旨在实现物业管理业务流程的线上化、标准化与协同化。系统分为物业后台管理端，采用前后端分离架构开发。

为管理员提供检查、报修、用户、仪表盘、Owner、菜单等后台管理能力，保证基础数据可维护、业务记录可追溯。

后端由 BillController、PaymentRecordController 承载，对应前端页面 1 个。

#### 适用角色

- **管理员（admin）**　系统最高权限，可管理所有功能模块。
- **物业人员（staff）**　物业工作人员，可处理报修、投诉等日常工作。
- **业主（owner）**　小区业主，可查看信息、报修、缴费等。

#### 核心功能

**系统管理模块**

- **用户管理**　用户列表、新增/编辑/删除用户、分配角色、重置密码。
- **角色管理**　角色列表、新增/编辑/删除角色、为角色分配菜单权限。
- **菜单管理**　菜单列表（树形结构）、新增/编辑/删除菜单（隐藏菜单管理选项）。

**业主管理模块**

- **楼栋管理**　楼栋列表、新增/编辑/删除楼栋信息（楼栋编号、楼栋名称、单元数、楼层数）。
- **房屋管理**　房屋列表、新增/编辑/删除房屋信息（所属楼栋、单元号、房间号、面积、状态）。
- **业主信息管理**　业主列表、新增/编辑/删除业主信息（姓名、性别、电话、身份证号、入住房屋、入住时间）。

**收费管理模块**

- **费用项目管理**　费用项目列表、新增/编辑/删除费用项目（项目名称、计费标准、单位、备注）。
- **账单管理**　账单列表、生成账单、查看账单详情、缴费状态管理（已缴/未缴/逾期）。
- **缴费记录**　缴费记录列表、查看缴费详情。

**报修管理模块**

- **报修工单管理**　工单列表、创建工单（可上传图片）、分配维修人员、处理工单、完成工单、评价。
- **工单状态流转**　待处理 → 处理中 → 已完成 → 已评价。

- **投诉建议管理**　投诉列表、提交投诉/建议（可上传图片）、处理投诉、回复投诉。

**设备巡检模块**

- **设备管理**　设备列表、新增/编辑/删除设备信息（设备名称、设备类型、安装位置、状态）。
- **巡检计划管理**　巡检计划列表、新增/编辑/删除巡检计划。
- **巡检记录**　巡检记录列表、新增巡检记录（巡检结果、备注）。

- **公告管理**　公告列表、新增/编辑/删除公告（标题、内容、类型、发布状态）。

**个人中心**

- **个人信息**　查看/修改个人信息。
- **头像上传**　上传头像并同步显示在右上角。

- **展示列**　菜单名称 / 父菜单ID(0为顶级) / 路由地址 / 组件路径 / 图标 / 排序 / 菜单类型(0目录 1菜单 2按钮) / 是否可见(0隐藏 1显示)。

- **展示列**　楼栋ID / 单元号 / 房间号 / 面积(㎡) / 状态(0空置 1已入住 2装修中) / 描述 / 创建时间 / 更新时间。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:02](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-123/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-123/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-123/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-123/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-123/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-123/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-123/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-123/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-123/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-123/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-123/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-123/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-123/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-123/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-123/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-123/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-123/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-123/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-123/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-123/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-123」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
