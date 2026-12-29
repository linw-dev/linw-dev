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

I built [**OneclickAI**](https://github.com/linw-dev/OneclickAI) so I can compare two AI translations without leaving an email draft. I select a sentence, drag from the Mac menu bar sparkle to **Translate**, then choose which version to write back. The command-line tool also fixes awkward line breaks in text copied from PDFs, entirely offline.

A floating guide beside System Settings helps you grant access to selected text in other apps. The offline HTML reviewer works without this permission.

[Try the 15:00 meeting](https://linw-dev.github.io/OneclickAI/#en) · [Find a missing task](https://linw-dev.github.io/OneclickAI/#en/tasks) · [Compare your own drafts offline](https://github.com/linw-dev/OneclickAI/blob/v1.8.0/Portable/README.md) · [Screenshots](https://github.com/linw-dev/OneclickAI/blob/v1.8.0/README.md#menu-bar-shortcuts)

[**Download Mac DMG (not notarized)**](https://github.com/linw-dev/OneclickAI/releases/download/v1.8.0/OneclickAI-1.8.0-macOS-universal-adhoc.dmg) · [Installation and permissions](https://github.com/linw-dev/OneclickAI/blob/v1.8.0/README.md#mac-app) · [v1.8.0 preview](https://github.com/linw-dev/OneclickAI/releases/tag/v1.8.0)

<details>
<summary><strong>When does ↵ become a space?</strong></summary>

Here’s how `oneclick join-lines` handles three examples. Each ↵ marks a line break.

| Copied from a PDF | Joined locally |
| --- | --- |
| It is a↵line break. | It is a line break. |
| 这是一段↵测试。 | 这是一段测试。 |
| well-↵known | well-known |

I check the characters on both sides of the break. English words usually need a space. I skip the space between Chinese characters or after a hyphen. An empty line still starts a new paragraph.

[Read the Swift rule](https://github.com/linw-dev/OneclickAI/blob/v1.8.0/Sources/OneclickCore/TextLines.swift#L662-L706) · [Check the tests](https://github.com/linw-dev/OneclickAI/blob/v1.8.0/Tests/OneclickCoreTests/TextToolTests.swift#L58-L71)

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

My Pixel can show “IMS registered” while Wi-Fi Calling is unavailable. I built [**Pixel Helper**](https://github.com/linw-dev/pixel-helper) to compare both SIMs and replay the selected SIM’s registration path and voice status in the full app. In the standalone Android 13+ recorder, tap **Mark now** when a video stalls to review nearby Wi-Fi, mobile and VPN readings. Turn on the change log to [see what happened between checks](https://linw-dev.github.io/pixel-helper/media/review-en.mp4). It works in English and Chinese without root, location or internet permission.

[**Android APK and setup**](https://linw-dev.github.io/pixel-helper/recorder.html?lang=en) · [What can 100% miss?](https://linw-dev.github.io/pixel-helper/replay.html?lang=en#review) · [Try four intervals](https://linw-dev.github.io/pixel-helper/recorder.html?lang=en#sampling) · [Wi-Fi Calling replay](https://linw-dev.github.io/pixel-helper/replay.html?lang=en) · [Test results](https://github.com/linw-dev/pixel-helper/blob/main/docs/validation.md#recorder-480)

<details>
<summary><strong>Does 100% beat 95%?</strong></summary>

In [this example](https://linw-dev.github.io/pixel-helper/replay.html?lang=en#compare), Android validated Wi-Fi for **9½ of 10 minutes** in the first recording. In the second, validation passed for all **9 observed minutes**. The remaining minute is missing.

If validation failed for that whole minute, the second result falls to **90%**. If it passed, the result stays at **100%**. Try both outcomes on the timeline. The example runs in your browser with simulated data.

[Read the Kotlin calculation](https://github.com/linw-dev/pixel-helper/blob/08eb8391a528d5927dce5bfc18aff51bc0a63cd8/src/cn/lin/wificalling/WatchLog.kt#L85-L106) · [See the test](https://github.com/linw-dev/pixel-helper/blob/08eb8391a528d5927dce5bfc18aff51bc0a63cd8/tests/WatchLogTest.java#L59-L72) · [Compare time on each network](https://linw-dev.github.io/pixel-helper/replay.html?lang=en#mix) · [Device support](https://github.com/linw-dev/pixel-helper#device-support)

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
