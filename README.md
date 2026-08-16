# 天气预报APP（刚刚天气）

> GangGang Weather Report —— 基于 Android + Spring Boot 的天气预报应用

本项目是一款天气预报程序：服务器端负责管理天气注意事项、账号密码和网页；客户端调用腾讯城市接口获取全国省市县数据，调用腾讯天气接口获取天气数据，并通过腾讯地图定位 SDK 实现连续定位，为移动端用户提供实时的天气预报服务。

---

## 目录

- [项目简介](#项目简介)
- [项目结构](#项目结构)
- [技术栈与开发工具](#技术栈与开发工具)
- [功能特性](#功能特性)
- [系统架构](#系统架构)
- [服务器端介绍](#服务器端介绍)
  - [构建步骤](#构建步骤)
  - [RESTful 接口文档](#restful-接口文档)
  - [数据库设计](#数据库设计)
- [在线 API 调研](#在线-api-调研)
- [Android 端介绍](#android-端介绍)
  - [代码模块划分](#代码模块划分)
  - [关键技术点](#关键技术点)
- [运行指南](#运行指南)
- [测试说明](#测试说明)
- [小组分工](#小组分工)

---

## 项目简介

- 服务器端管理**天气注意事项**、**账号密码**和**网页**，采用 JavaEE（Spring Boot）技术开发，为移动端提供数据。
- 调用**腾讯城市接口**获取全国省市县数据，调用**腾讯天气接口**获取天气数据，通过**腾讯地图定位 SDK** 使用地图定位服务。
- 移动端（Android）实现用户注册登录、搜索城市、管理城市和数据展示。

## 项目结构

```text
刚刚天气预报/
├── Android端/                      # Android 移动客户端
│   └── GangGangWeather/
│       ├── app/                    # 应用模块（Java 源码、资源）
│       ├── build.gradle            # 项目级构建脚本
│       ├── gradle/                 # Gradle Wrapper
│       ├── README.md               # 腾讯天气 API 抓取详解
│       └── 腾讯天气API.md          # 腾讯天气 API 说明
├── 服务器端/                        # JavaEE 服务器端
│   ├── weather6/                   # Spring Boot 工程（Maven）
│   │   ├── src/main/               # 源码与资源配置
│   │   ├── pom.xml                 # Maven 依赖配置
│   │   └── target/                 # 打包产物
│   ├── 刚刚天气网页/                 # 网页（HTML + CSS + JS）
│   └── db01.sql                    # MySQL 数据库脚本
└── 答辩.pptx                       # 项目答辩演示文稿
```

## 技术栈与开发工具

### 服务器端

| 项目 | 版本 / 说明 |
| --- | --- |
| Java | Java 8 |
| Spring Boot | 2.7.1（依赖：Spring Web、MySQL Driver、MyBatis Framework、Lombok） |
| MySQL | 5.7.19（图形化管理工具：SQLyog） |
| Maven | 3.8.1 |
| IntelliJ IDEA | 2022.1.3 |
| 接口测试工具 | Postman |
| Git | 2.33.0 |

### Android 端

| 项目 | 版本 / 说明 |
| --- | --- |
| Android Studio | 2021.3.3 |
| compileSdk / targetSdk | 29 |
| minSdk | 23 |
| 网络请求 | OkHttp 3.14.6 / 4.9.3 |
| JSON 解析 | Gson 2.8.5 / 2.8.6 |
| 图片加载 | Glide 4.11.0 |
| 地图定位 | 腾讯地图定位 SDK（TencentLocationSdk-openplatform 7.2.5） |
| 事件总线 | AutoBus v1.0.3 |
| 其他 | RecyclerView、Material Design、AppCompat |

### 网页端

| 项目 | 说明 |
| --- | --- |
| 开发工具 | Visual Studio Code |
| 技术 | HTML + CSS + JavaScript |
| 小型实时服务器 | Live Server（端口 8002） |

## 功能特性

移动客户端具备以下功能：

1. 实现**闪屏页**，缓解用户直接进入 APP 等待数据加载的焦虑感；
2. 用户**注册和登录**；
3. 进入刚刚天气**网页**；
4. 进入**天气注意事项**；
5. 访问**开源地址**；
6. 实现**重新登录**；
7. **搜索城市和管理城市**；
8. 展示天气信息，实现**实时更新和城市更换**；
9. 实现**通话和位置信息权限管理**；
10. 使用地图定位服务，**连续定位**手机所在省市县。

### 主要功能一览

| 功能 | 说明 |
| --- | --- |
| 注册登录系统 | 提供注册系统与登录验证系统 |
| 添加常用城市 | 左右滑动可以存储多个城市天气 |
| 天气转变提示 | 根据不同的天气类型提供不同的提示 |
| 天气预报功能 | 可以浏览各地天气预报 |
| 城市管理页 | 返回首页 / 添加常用城市 / 删除常用城市 |
| 启动页缓冲 | 等待 5s 自动进入首页，点击右上角可跳过 |

## 系统架构

```text
┌───────────────────────────┐      ┌───────────────────────────┐
│        Android 端          │      │        服务器端             │
│  ┌─────────────────────┐  │ HTTP │  ┌─────────────────────┐  │
│  │ UI / 活动 / 碎片      │  │◄────►│  Controller 层        │  │
│  ├─────────────────────┤  │      │  ├─────────────────────┤  │
│  │ JavaBean / Gson 解析  │  │      │  │ Mapper 层（MyBatis） │  │
│  ├─────────────────────┤  │      │  ├─────────────────────┤  │
│  │ OkHttp 网络请求       │  │      │  │ MySQL（db01）        │  │
│  ├─────────────────────┤  │      │  └─────────────────────┘  │
│  │ SQLite 本地存储       │  │      └───────────────────────────┘
│  ├─────────────────────┤  │      ┌───────────────────────────┐
│  │ 腾讯定位 SDK          │  │      │      在线 API             │
│  └─────────────────────┘  │      │  腾讯城市接口 / 腾讯天气接口 │
└───────────────────────────┘      └───────────────────────────┘
```

- **手机客户端**：Android 技术开发，负责 UI 展示与交互。
- **服务器端**：JavaEE（Spring Boot）技术开发，为移动端提供数据。
- **数据库**：服务器端使用 MySQL，客户端使用 SQLite 存储城市天气信息。
- **在线 API**：腾讯城市接口（全国省市县数据）、腾讯天气接口（天气数据）、腾讯地图定位服务。

## 服务器端介绍

### 构建步骤

1. 创建本地 MySQL 数据库 `db01`（端口 3306），创建表 `db01` 和 `user`；
2. `db01` 的属性有 `id`、`type`（天气类型）和 `notice`（注意事项）；`user` 的属性有 `id`、`username`（账号）和 `password`（密码）；
3. 新建一个 Spring Boot 工程，配置相关参数和项目依赖；
4. 在 `application.properties` 中配置数据源和 Mapper 接口位置，设置 `server.port=8001`；
5. 创建 `controller`、`entity`、`mapper` 包：创建 Mapper 接口、`User` 实体类和 `Db01` 实体类；`Db01Controller` 查询 db01 表数据，`UserController` 对 user 表进行增删改查，通过 `@RequestMapping()` 和 `@GetMapping()` 注解更改请求地址；
6. 将项目打包成 jar 包；
7. 使用 VS Code + HTML + CSS + JavaScript 制作网页，安装 Live Server 并设置端口为 8002。

### RESTful 接口文档

服务器默认地址：`http://localhost:8001`（Android 模拟器访问宿主机使用 `http://10.0.2.2:8001`）

| 方法 | 接口地址 | 说明 |
| --- | --- | --- |
| GET | `/Db01` | 查询天气注意事项（db01 表） |
| GET | `/User/getMethod` | 查询全部用户 |
| GET | `/User/getMethod/{id}` | 按 id 查询用户 |
| POST | `/User/postMethod` | 新增用户（注册） |
| PUT | `/User/putMethod` | 修改用户信息 |
| DELETE | `/User/deleteMethod/{id}` | 按 id 删除用户 |

**网页端**：`http://localhost:8002/刚刚天气网页.html`（Live Server）

### 数据库设计

数据库脚本见 [`服务器端/db01.sql`](服务器端/db01.sql)，包含两张表：

**表 `db01`（天气注意事项）**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | varchar(255) | 主键 |
| type | varchar(255) | 天气类型（如 小雨 / 多云 / 晴 / 阴 / 中雨） |
| notice | varchar(255) | 注意事项文案 |

**表 `user`（用户）**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | int(11) | 自增主键 |
| username | varchar(255) | 账号（与 id 构成联合主键） |
| password | varchar(255) | 密码 |

## 在线 API 调研

### 腾讯天气接口（[wis.qq.com](https://wis.qq.com)）

**城市接口**：按关键字模糊匹配全国省市县数据

```text
https://wis.qq.com/city/like?source=pc&city=北
```

**天气接口**：获取指定城市的天气数据（观测、指数、日出日落、预警、空气、提示、24 小时预报等）

```text
https://wis.qq.com/weather/common?source=pc&weather_type=observe%7Cindex%7Crise%7Calarm%7Cair%7Ctips%7Cforecast_24h&province=四川省&city=成都市
```

> 详细接口参数、返回示例与代码实现见 [`Android端/GangGangWeather/README.md`](Android端/GangGangWeather/README.md)。

### 其他资源

| 资源 | 说明 |
| --- | --- |
| [JSON在线编辑器 - BeJSON.com](https://www.bejson.com) | 接口返回数据格式化调试 |
| [Android定位SDK | 腾讯位置服务](https://lbs.qq.com) | 腾讯地图定位服务 |
| 天气图标资源 | 腾讯天气白天/夜晚图标（gtimg.com） |

## Android 端介绍

### 代码模块划分

客户端代码位于 `com.ljg.ganggangweather` 包下：

| 包名 | 职责 |
| --- | --- |
| `txweather` | 腾讯天气接口帮助类、位置监听器和定位请求类 |
| `util` | 工具相关代码（网络辅助、日期等） |
| `view` | 活动（Activity）和碎片（Fragment）相关代码 |
| `bean` | 根据接口返回的 JSON 数据一一对应创建的 JavaBean |
| `db` | SQLite 数据库模型相关代码 |
| `net` | 使用 OkHttp 进行网络请求相关代码 |

### 关键技术点

- **WebView**：加载和显示网页（刚刚天气网页）；
- **Handler**：使用 `postDelayed()` 方法实现延时消息（闪屏页缓冲）；
- **Menu**：使用 `onCreateOptionsMenu()` 创建菜单，`onOptionsItemSelected()` 处理菜单选中事件；
- **Intent**：使用显式 Intent 在活动之间穿梭；
- **OkHttp**：通过 HTTP 协议访问网络；
- **Gson**：解析 JSON 格式数据；
- **SQLite**：Android 内置轻量级关系型数据库，用于存储用户保存的天气及城市信息；
- **连续定位**：发起一次定位请求后，位置服务按用户指定周期周期性返回定位结果，连续定位手机所在省市县。

## 运行指南

### 1. 服务器端

```bash
# 1. 导入数据库
#    使用 SQLyog 执行 服务器端/db01.sql，创建数据库 db01 及表 db01、user

# 2. 修改数据源配置（服务器端/weather6/src/main/resources/application.properties）
#    spring.datasource.username=root
#    spring.datasource.password=你的MySQL密码

# 3. 启动 Spring Boot 工程（端口 8001）
cd 服务器端/weather6
mvn spring-boot:run
# 或打包运行：mvn package && java -jar target/weather6-0.0.1-SNAPSHOT.jar
```

### 2. 网页端

使用 VS Code 打开 `服务器端/刚刚天气网页/刚刚天气网页.html`，安装 Live Server 插件并启动（端口 8002），浏览器访问 `http://localhost:8002/刚刚天气网页.html`。

### 3. Android 端

1. 使用 Android Studio 打开 `Android端/GangGangWeather`；
2. 在 `AndroidManifest.xml` 中配置腾讯定位 SDK 所需的权限与 Key；
3. 运行到模拟器或真机（模拟器访问宿主机服务器地址为 `http://10.0.2.2:8001`，真机请改为电脑局域网 IP）；
4. 启动顺序：先启动 MySQL → 服务器端（8001）→ 网页端（8002）→ Android 端。

## 测试说明

| 场景 | 测试结果 |
| --- | --- |
| 启动页 | 网络检测后缓冲，等待 5s 自动进入首页，也可点击右上角跳过 |
| 注册页-密码为空 | 弹出"密码不能为空"提示 |
| 注册页-账号为空 | 弹出"账号不能为空"提示 |
| 注册页-两次密码不一致 | 弹出"两次输入密码不一致"提示 |
| 注册页-已注册账号 | 提示"账号已存在，请重新输入" |
| 注册页-正确填写 | 注册成功并返回登录页 |
| 登录页-账号密码为空 | 弹出对应"不能为空"提示 |
| 登录页-错误账号/密码 | 提示"用户不存在，请注册" |
| 关闭服务器端 | 显示"网络操作失败" |
| 权限管理 | 请求管理通话权限；请求定位权限后自动获取定位并显示当地天气 |
| 进入网页提示 | 点击确定访问介绍网页，点击取消返回首页 |
| 天气注意事项 | 根据不同的天气类型显示不同提示 |
| 开源地址 | 显示开源地址的属性、源代码等 |
| 登出 | 点击确定登出并跳转到登录界面，重新登录后才能使用功能 |
| 常用城市 | 添加常用城市后首页可上下滑动查看；城市管理页支持搜索添加、定位添加、删除 |

## License

本项目遵循 MIT License，详见 [`Android端/GangGangWeather/LICENSE`](Android端/GangGangWeather/LICENSE)。
