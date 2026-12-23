<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/night.webp">
  <img width="100%" src="./assets/day.webp" alt="LinTnk · An orange robot packs orders by the harbor by day and writes code at home by night.">
</picture>
</p>

<p align="center">
  <strong>Forward Deployed Engineer</strong> · <a href="https://github.com/linw-dev/linw-dev/blob/main/README.zh-CN.md">中文</a>
</p>

Hi, I’m **LinTnk**. By day, I build AI tools alongside warehouse teams. By night, I write Swift for my Mac, build Android tools in Kotlin and teach my air conditioner to take orders from a NAS.

[![OneclickAI · macOS · Swift](./assets/oneclick.svg)](https://github.com/linw-dev/OneclickAI)

I built [**OneclickAI**](https://github.com/linw-dev/OneclickAI) for the Mac menu bar so I can compare two AI translations without leaving an email draft. It also fixes awkward line breaks in text copied from PDFs, entirely offline.

[Source preview](https://github.com/linw-dev/OneclickAI/releases/tag/v1.2.0) · [Build](https://github.com/linw-dev/OneclickAI/blob/v1.2.0/README.md#start-here) · [Screenshots](https://github.com/linw-dev/OneclickAI/blob/v1.2.0/README.md#stay-in-your-editor)

<details>
<summary><strong>When does ↵ become a space?</strong></summary>

These three examples come from the tests. Each ↵ marks a line break.

| Copied from a PDF | Joined locally |
| --- | --- |
| It is a↵line break. | It is a line break. |
| 这是一段↵测试。 | 这是一段测试。 |
| well-↵known | well-known |

I check the characters on both sides of the break. English words usually need a space. I skip the space between Chinese characters or after a hyphen. An empty line still starts a new paragraph.

[Read the Swift rule](https://github.com/linw-dev/OneclickAI/blob/v1.2.0/Sources/OneclickCore/TextLines.swift#L163-L180) · [Check the tests](https://github.com/linw-dev/OneclickAI/blob/v1.2.0/Tests/OneclickAITests/WorkbenchTests.swift#L5-L8)

</details>

[![BroadlinkManager · Home Assistant · NAS](./assets/broadlink.svg)](https://github.com/linw-dev/broadlinkmanager-docker)

My [**BroadlinkManager fork**](https://github.com/linw-dev/broadlinkmanager-docker) learns infrared commands and generates Home Assistant or SmartIR files in the browser. For RF remotes, I added the option to set the frequency by hand.

[NAS setup](https://github.com/linw-dev/broadlinkmanager-docker#quick-start-on-a-nas) · [Screenshots](https://github.com/linw-dev/broadlinkmanager-docker#fork-feature-screenshots) · [Commit](https://github.com/linw-dev/broadlinkmanager-docker/commit/3febce977e6356d8c7eeeb2c1ed10ee49c13c215)

<details>
<summary><strong>One AC remote, 113 slots?</strong></summary>

An AC remote can send a whole setting in one infrared message. Cooling at 24 °C with the fan on low gets its own slot, separate from cooling at 24 °C with the fan on high.

The default grid has **2 modes × 4 fan settings × 14 temperatures** (17–30 °C). That’s 112 combinations, plus one for **off**. You can change the range to match your unit.

[Default settings](https://github.com/linw-dev/broadlinkmanager-docker/blob/3febce977e6356d8c7eeeb2c1ed10ee49c13c215/broadlinkmanager/web/src/pages/HAPage.tsx#L45-L49) · [The count](https://github.com/linw-dev/broadlinkmanager-docker/blob/3febce977e6356d8c7eeeb2c1ed10ee49c13c215/broadlinkmanager/web/src/pages/HAPage.tsx#L259) · [YAML generator](https://github.com/linw-dev/broadlinkmanager-docker/blob/3febce977e6356d8c7eeeb2c1ed10ee49c13c215/broadlinkmanager/web/src/lib/haYaml.ts#L363-L380)

This is my unofficial fork of [Tomer Klein’s original project](https://github.com/t0mer/broadlinkmanager-docker).

</details>

[![Pixel Helper · Android · Kotlin](./assets/pixel-helper.svg)](https://github.com/linw-dev/pixel-helper)

My Pixel can show “IMS registered” while Wi-Fi Calling is unavailable. I built [**Pixel Helper**](https://github.com/linw-dev/pixel-helper) to see each SIM’s registration path and Wi-Fi voice status on one timeline. With 4.1, I can also track how long Android takes to validate Wi-Fi after a switch, without root.

[Network demo · no root](https://linw-dev.github.io/pixel-helper/replay.html#network) · [Wi-Fi Calling demo](https://linw-dev.github.io/pixel-helper/replay.html) · [Device support](https://github.com/linw-dev/pixel-helper#device-support) · [4.1.0 source and offline viewer](https://github.com/linw-dev/pixel-helper/releases/tag/v4.1.0)

<details>
<summary><strong>Where did 50 seconds go?</strong></summary>

One test simulates a phone reporting its status at **0, 5, 15 and 65 seconds**. The last two readings are 50 seconds apart. Was the phone offline that whole time, or did sampling pause?

With a five-second sampling interval, I count gaps longer than 12.5 seconds as unknown. That leaves **15 seconds** of observations for the availability calculation. The missing 50 seconds still show up on the timeline.

[Read the Kotlin rule](https://github.com/linw-dev/pixel-helper/blob/v4.1.0/src/cn/lin/wificalling/WatchLog.kt#L226-L245) · [See the four samples](https://github.com/linw-dev/pixel-helper/blob/v4.1.0/tests/WatchLogTest.java#L16-L33)

</details>

---

<details>
<summary><strong>📦 Open the last parcel</strong></summary>

I got into programming as a kid because I wanted to understand how game cheats worked. That curiosity took me into reverse engineering and systems security. The pixel art is a little nod to those games.

I turned both shifts into desktop wallpapers. Can you spot where the cat sleeps in each one? Click a scene for the full-size PNG.

<p align="center">
  <a href="https://raw.githubusercontent.com/linw-dev/linw-dev/main/assets/wallpapers/day.png"><img src="./assets/wallpapers/day-preview.webp" width="49%" alt="Day shift · warehouse wallpaper"></a>
  <a href="https://raw.githubusercontent.com/linw-dev/linw-dev/main/assets/wallpapers/night.png"><img src="./assets/wallpapers/night-preview.webp" width="49%" alt="Night shift · workshop wallpaper"></a>
</p>

<p align="center"><a href="https://raw.githubusercontent.com/linw-dev/linw-dev/main/assets/wallpapers/day.png">Day shift</a> &nbsp;·&nbsp; <a href="https://raw.githubusercontent.com/linw-dev/linw-dev/main/assets/wallpapers/night.png">Night shift</a></p>

</details>

<p align="center"><strong>Stay curious. Keep tinkering.</strong></p>
