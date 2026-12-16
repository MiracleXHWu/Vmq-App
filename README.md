# Vmq-App - 免 Root 个人收款监听助手

## 项目简介

这是一款基于V免签开发的 Android 收款监听应用，**无需 Root 权限和框架**即可实现**支付宝**和**微信**收款消息的自动监听与回调。

本项目在[V免签-Pro](https://github.com/shinian-a/Vmq-App)的基础上主要进行了以下优化：

1. 去除了软件打开时的广告；
2. 支队了右上角三个点的赞赏码弹出的广告；
3. 删除了打赏逻辑代码、 收款码图片；
4. 删除了不必要的跳转，如跳转到QQ群；
4. 去除了冗余第三方 SDK，如微博、QQ、邮件、腾讯统计等 6 个无引用 jar包（原本会在 APK 中残留 `libwbsafeedit` 等文件）
5. 原本App 解析扫码结果时要求格式为 host/key（无协议头），新增支持host/key、http://host/key、https://host/key、带尾斜杠的写法等配置数据。

效果：安装包从7.7M下降到2.8M，**功能完全一致**且**精简无广告**。 

<img src="README.assets/Screenshot_20261127_223329.jpg" style="zoom: 67%;" />

## PC安卓端监控/官网：[Android_Vmq_Pro](https://github.com/MiracleXHWu/Vmq-App)：去广告版优化版（本项目）
## PC服务端：[PC_Vmq_Pro_Server](https://github.com/hulisang/vmqphp): 已从php5.1升级至php8.0，兼容性更好。

## 免部署支持个人收款：[青柚支付](https://vpay.resfox.dpdns.org)
如果不想自己安装，可以直接用我部署好的，3分钟注册完即可使用，具体界面如下：

<img src="README.assets\ScreenShot_225832_215.png" style="zoom: 67%;" />
<img src="README.assets\ScreenShot001.png" style="zoom: 67%;" />

## 安装使用

### 方式一：直接安装（推荐）

从 Releases下载最新 APK 安装包，完成以下操作：

1. 安装 APK 到 Android 设备
2. 授予必要的权限（通知读取、自启动等）
3. 二维码扫描或手动配置服务端信息
4. 保持应用在前台或后台运行

### 方式二：源码构建

#### IntelliJ IDEA 构建
```code
# 克隆项目到本地
git clone https://github.com/MiracleXHWu/Vmq-App.git

# 使用 IntelliJ IDEA 打开项目(请提前安装Android插件)
# 等待 Gradle 同步完成
# 点击 Build → Build Bundle(s) / APK(s) → Build APK(s)
```

### 联系方式
邮箱：xhwu03@qq.com


### 致谢
本项目基于[V免签](https://github.com/szvone/Vmq)和[V免签-Pro](https://github.com/shinian-a/Vmq-App)

---

**如果这个项目对您有帮助，请给一个免费的 Star⭐！**