<p align="center">
  <img src="./assets/lintnk.jpg" width="100%" alt="LinTnk 的工作台，示波器、键盘、NAS 和红外网关">
</p>

<p align="center">
  <strong>Forward Deployed Engineer</strong> · <a href="https://github.com/linw-dev/linw-dev/blob/main/README.en.md" title="English">EN</a>
</p>

你好，我是 **LinTnk**。白天，我在云仓现场把 AI 接入一线作业。下班后，我喜欢折腾软硬件，哪怕只是为了少找一次遥控器、少切一次窗口。

## 把遥控器接入 Home&nbsp;Assistant

为了在 NAS 上管理家里的遥控器，我改造了 [Tomer Klein 的原项目](https://github.com/t0mer/broadlinkmanager-docker)。我的 [**BroadlinkManager 非官方分支**](https://github.com/linw-dev/broadlinkmanager-docker) 支持用 Docker Compose 部署，重建容器后仍能保留遥控码。

以空调为例，在浏览器里逐个学习和测试红外按键，就能导出 Home Assistant 配置或 SmartIR 文件。换成射频遥控器，还可以在学习信号时手动指定频率。

[![红外遥控器发出信号，BroadLink 学习按键，导出 YAML 后由用户导入 Home Assistant](./assets/infrared.svg)](https://github.com/linw-dev/broadlinkmanager-docker/blob/master/README.zh-CN.md#home-assistant-配置生成器)

[NAS 部署](https://github.com/linw-dev/broadlinkmanager-docker/blob/master/README.zh-CN.md#在-nas-上快速启动) &nbsp;·&nbsp; [界面截图](https://github.com/linw-dev/broadlinkmanager-docker/blob/master/README.zh-CN.md#fork-功能截图) &nbsp;·&nbsp; [我的提交](https://github.com/linw-dev/broadlinkmanager-docker/commit/3febce977e6356d8c7eeeb2c1ed10ee49c13c215)

## 在 Mac 上少切一次窗口

**macOS 菜单栏工具** &nbsp; `构思中`

写邮件时，我想选中一段话，翻译或润色后直接写回原处。我还打算加上摘要和格式转换功能，并把这个小工具开源。

<details>
<summary><strong>我为什么喜欢折腾</strong></summary>

小时候玩游戏，我总好奇外挂是怎么改变游戏行为的。为了弄明白这件事，我开始学编程。后来一路摸索软件保护、逆向工程和系统安全，还自学了渗透测试。

现在遇到好用的工具，我还是习惯先拆开看看它是怎么工作的，再试着把它改得更顺手。

</details>

---

<p align="center"><strong>科技改变生活，生命不息，折腾不止。</strong></p>
