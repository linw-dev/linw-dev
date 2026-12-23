<p align="center">
  <img src="./assets/lintnk.jpg" width="100%" alt="LinTnk’s workbench with an oscilloscope, keyboard, NAS and infrared hub">
</p>

<p align="center">
  <strong>Forward Deployed Engineer</strong> · <a href="https://github.com/linw-dev/linw-dev/blob/main/README.zh-CN.md">中文</a>
</p>

Hi, I’m **LinTnk**. I help warehouse teams use AI in their day-to-day work. At home, I tinker with hardware and software so I can spend less time switching between apps or hunting for remotes.

## [OneclickAI](https://github.com/linw-dev/OneclickAI) · Translating text in place

I built this macOS menu bar app to translate a sentence without leaving an email draft. With two AI providers configured, you can compare translations in a floating panel and write the one you prefer back into the draft.

It also fixes awkward line breaks in text copied from PDFs, entirely offline.

<p align="center">
  <a href="https://github.com/linw-dev/OneclickAI#stay-in-the-editor"><img src="https://raw.githubusercontent.com/linw-dev/OneclickAI/main/docs/images/comparison.png" width="420" alt="OneclickAI’s floating panel shows two sample translations and controls to copy, append or replace the selected text"></a>
</p>

[v1.1.0 source preview](https://github.com/linw-dev/OneclickAI/releases/tag/v1.1.0) · [Build on your Mac](https://github.com/linw-dev/OneclickAI#start-here) with Swift 6.

## Bringing my remotes into Home&nbsp;Assistant

I wanted to manage my remotes from my home NAS, so I built [**an unofficial fork of BroadlinkManager**](https://github.com/linw-dev/broadlinkmanager-docker) based on [Tomer Klein’s project](https://github.com/t0mer/broadlinkmanager-docker).

To set up my AC, I can record and test each infrared command in the browser, then export a Home Assistant configuration or SmartIR files. I also improved data persistence with Docker Compose and added a manual frequency option for learning RF commands.

[![An IR remote sends a command to BroadLink. The user exports YAML and imports it into Home Assistant.](./assets/infrared.svg)](https://github.com/linw-dev/broadlinkmanager-docker#home-assistant-generator)

[NAS setup](https://github.com/linw-dev/broadlinkmanager-docker#quick-start-on-a-nas) &nbsp;·&nbsp; [Screenshots](https://github.com/linw-dev/broadlinkmanager-docker#fork-feature-screenshots) &nbsp;·&nbsp; [Commit](https://github.com/linw-dev/broadlinkmanager-docker/commit/3febce977e6356d8c7eeeb2c1ed10ee49c13c215)

<details>
<summary><strong>How I got into tinkering</strong></summary>

As a kid, I was curious about how cheats changed the way games behaved. I started programming to find out. I went on to explore software protection, reverse engineering and systems security. Later, I taught myself penetration testing.

I still like taking a tool apart to see how it works, then putting it back together in a way that suits me better.

</details>

---

<p align="center"><strong>Make everyday life a little better with technology. Keep tinkering.</strong></p>
