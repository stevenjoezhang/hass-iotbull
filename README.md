# MosHome (Bull IoT) for Home Assistant

[![通过HACS添加集成](https://my.home-assistant.io/badges/hacs_repository.svg)][hacs]

![](https://cdn.jsdelivr.net/gh/andrewsbarbaro/for-the-badge@master/public/badges/made-with-python.svg)
![](https://cdn.jsdelivr.net/gh/andrewsbarbaro/for-the-badge@master/public/badges/powered-by-electricity.svg)
![](https://cdn.jsdelivr.net/gh/andrewsbarbaro/for-the-badge@master/public/badges/makes-people-smile.svg)

* 本集成（Integration）支持将 MosHome（公牛智家）智能设备自动接入 [Home Assistant](https://www.home-assistant.io)
* 支持 Home Assistant 后台 Web 界面设置，无需编写 yaml 配置文件
* 能够控制开关、插座、灯具、窗帘、充电桩等设备
* 能够自动更新设备的在线状态、开关状态和传感器状态
* 对于支持电量统计的设备能够显示功率、电压、电流等数据

## 添加设备

首先在手机上下载「MosHome（公牛智家）」App，并按照提示将家中的公牛智能设备接入网络。如果您是通过手机验证码登录的 App，还需要为账户设置密码，因为本集成只支持通过用户名和密码登录。

> **密码长度提示：** 部分 App 版本（已确认 5.1.13）的密码登录和修改密码输入框最多接收 12 个字符，较长的密码可能无法完整输入，导致 App 实际使用的密码与您认为设置的密码不同。本集成使用您输入的完整密码，不会自动截断。如果 App 可以登录，但本集成提示用户名或密码错误，且您的密码超过 12 位，请核对 App 实际接收的密码是否只有前 12 位；也可以在 App 中重新设置符合其长度限制的密码，再使用相同密码配置本集成。相关用户反馈见 [Issue #36](https://github.com/stevenjoezhang/hass-iotbull/issues/36)。

添加设备后，您可以在 App 中设置好设备所处的房间（例如「客厅」「卧室」等）和设备名称（例如「吊灯」「灯带」等），本集成能够自动读取相关信息并显示在 Home Assistant 中。

## 安装集成

在将所有设备添加完成后，将本集成安装到 Home Assistant。

### 通过 HACS 安装

如果您使用 HACS，可以直接点击[安装链接][hacs]，然后按照提示操作即可。

### 手动安装

如果不使用 HACS，可以手动安装集成。具体方法是，先克隆这个仓库到部署 Home Assistant 的主机上：

```sh
git clone https://github.com/stevenjoezhang/hass-iotbull
```

然后，将其中的`custom_components/bull`子目录复制进 Home Assistant 的数据目录。例如，数据目录是`~/hass`，那么执行以下命令：

```sh
cp -r hass-iotbull/custom_components/bull ~/hass/custom_components
```

## 配置方式

安装完成后，重启 Home Assistant。待 Home Assistant 启动后，在「设置」菜单中点击「设备与服务」选项，在新界面中选择「添加集成」，搜索「Bull IoT」，按照提示操作即可。

如果在设置时，集成正确识别了设备数量，但部分设备无法添加到 Home Assistant，说明您的设备不在列表中（见本页最下方「支持的设备」章节）。请检查错误日志，欢迎提交 Issue 或 Pull Request。

## 隐私

本集成可能会收集您所使用的设备的`globalProductId`、`productName`和`property`信息。这些信息不包含任何隐私数据，它们对于所有购买了同款设备的用户都是相同的。这些数据仅用于帮助集成作者分析是否有新款设备加入，并对它们进行适配。

## 免责声明

请注意，对 Home Assistant 或本集成的使用可能带来安全风险。例如，通过 Home Assistant 自动化定时启动、关闭加热设备，可能因软硬件故障导致火灾风险。

本集成仅供研究学习使用。请您注意用电安全，本集成作者不对由使用该集成产生的任何后果负责。

## 支持的设备

目前已适配的公牛智能设备请参考 [DEVICES.md](DEVICES.md)。

以下两款 7kW 交流充电桩支持通过 Home Assistant 蓝牙适配器或 ESPHome Bluetooth Proxy 接入：

- D3-B32EB（优享蓝牙款，PID 309）
- D3-B32EA（元星蓝牙款，PID 312，待实机验证）

D3-B32EB 用户如需通过 ESP32-C3、4G DTU 和 BLE 接入，请参阅独立项目 [hass-bull-d3-gateway](https://github.com/stevenjoezhang/hass-bull-d3-gateway)。

[hacs]: https://my.home-assistant.io/redirect/hacs_repository/?owner=stevenjoezhang&repository=hass-iotbull&category=integration
