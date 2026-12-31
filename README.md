<div align="center">
  <img src="./logo.png" alt="ComeCut Logo" width="120" />
  <h1>ComeCut 「来剪」</h1>
  <p><b>A Free, Lightweight, and AI-Powered Video Editing Suite for Web & Desktop</b></p>

  <p>
    <img src="https://img.shields.io/badge/License-AGPL%203.0-blue.svg" alt="License" />
    <img src="https://img.shields.io/badge/Version-Beta-orange.svg" alt="Version" />
    <img src="https://img.shields.io/badge/Platform-Web%20|%20Win%20|%20Mac%20|%20Linux-brightgreen.svg" alt="Platform" />
    <a href="https://juntaosun.github.io/ComeCut/"><img src="https://img.shields.io/badge/Demo-Online-red.svg" alt="Online Demo" /></a>
  </p>

  <h3>
    <a href="README.md">English</a> | <a href="README_ZH.md">简体中文</a> | <a href="https://github.com/juntaosun/ComeCut/releases">releases</a>  
  </h3>
</div>

---

<div align="center">
  <img src='./example/image00.png' width="75%" style="border-radius: 10px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);" />
</div>

## 🎁 Why ComeCut?

Our vision is to empower everyone with a professional-grade, AI-enhanced video editing experience. By leveraging the open-source community, we provide a truly free and scalable ecosystem.  
Fully Automatic Video Translation: One-click workflow: Speech Recognition (ASR) → Subtitle Translation → Speech Synthesis (TTS) → Video Synthesis.  

*   ✨ **Completely Free**: No hidden costs, unlimited usage.
*   🚀 **No Registration**: Start creating immediately—no account required.
*   🔒 **Privacy First**: Fully localized processing ensures your data stays yours.
*   🤖 **AI-Driven**: Seamlessly integrates state-of-the-art AI models.
*   🎨 **Powerful Tools**: A full-featured editor right in your browser or desktop.
*   👉 **Ultra-Fast Cutout**: Integrated cutout, one-click instant cutout, hair-level cutout!  
*   👉 **GIF GIFs**: Integrated GIF export for one-click generation, enjoy playing with GIFs and emojis!  
*   👉 **Chroma Key**: Instant green-screen keying—faster than any competing software!  
*   👉 **Masking**: Professional-grade masking with support for multiple sets and various shapes; works for both videos and images!  
*   👉 **Speed ​​Control**: Now supports multi-level speed adjustments for both video and audio!  
*   👉 **Animation**: Apply a wide range of "In/Out/Loop" animations to videos, images, and subtitles!  
*   👉 **Blending**: Adjust opacity with a choice of 16 different blend modes—covering all your everyday needs!  
*   👉 **Mirroring**: Easily flip your footage horizontally or vertically!  
*   👉 **Color Grading**: Cinematic-quality adjustments for color, brightness, and effects—includes HSL, curves, and color wheels!  
*   👉 **Beat Detection**: Add beats to DJ or dance tracks to effortlessly create rhythm-synced videos!  

*   👉 **Multilingual Support**: Simplified Chinese, Traditional Chinese, English, Japanese, Korean, and now Vietnamese!  
*   👉 **Right-Click Menu**: A completely redesigned right-click menu for a better user experience!  
*   👉 **Copy & Paste**: Easily copy and paste clips along the timeline—now fully supported!
*   👉 **Subtitle Generation**: Automatically generate subtitles from audio or video using local, offline models!  
*   👉 **Script Matching**: Input text or lyrics to automatically sync them to the timeline, matching content word-for-word!  
*   👉 **Animated Lyrics**: Karaoke-style, word-by-word lyrics and dynamic, eye-catching animations (currently in development)!  
*   👉 **Enhanced Transitions**: Select a clip to add a transition—the position is detected automatically, and you can easily adjust the duration using a slider!  

*   👉 **AI Assistant 2.0**: A newly designed AI assistant to support you throughout your editing and creative process!  
*   👉 **MCP**: Use MCP to integrate ChatGPT or Codex CLI for automated editing—endless fun!  
*   👉 **Ultra-Compact**: A lightweight installation package (just over 10MB) with lightning-fast video export—small, speedy, and memory-efficient!  
*   ⬇️ **Desktop version**: The desktop version (Windows) has been successfully compiled and is now available for download!      

➡ Naturally, many features are still in the incubation phase, so bugs are inevitable. We are working quickly to make improvements—please feel free to leave a comment if you encounter any issues!  

---  
<br>
<div align="center">
  <img src='./example/comecut01.jpg' width="100%" />
</div>  

## ✨ Your AI Assistant v2.0 （Beta） 

I'm very pleased that AI assistant capabilities are finally highly integrated into video editing. It can help you find materials, edit, adjust volume, modify subtitles, translate subtitles, and generate images and videos using ComfyUI, all within the Agent chat.  

<div align="center">
  <img src='./example/image05.jpg' width="80%" />
</div>

---

👉 What can this AI assistant do?  
- Translate the current subtitle into English.  
- Find and correct typos in the subtitles.  
- Find music and add it to the track.  
- Create a beautiful girl using ComfyUI.  
- Find a specific subtitle and position it on the timeline.  
- Delete or trim a clip.  
- Add music to the track and adjust the volume to 50%.  
- Save the project.  
- You can delegate anything to it...  
- This is your AI assistant; it can do everything!    

> AI Assistant: Supports protocols such as Gemini and OpenAI, including Qwen 3.8, as well as local Ollam and LM Studio, llama-cpp !  


## ✨ MCP – ChatGPT Collaboration （Beta）      

<div align="center">
  <img src='./example/chat00.jpg' width="95%" />
</div>  

> How do I use the MCP service?
- Once MCP is enabled, configure and launch the ChatGPT desktop app within ComeCut.
- Type `/MCP` in ChatGPT to check the service status `comecut`.
- Trigger the initial call by entering a command in ChatGPT,for example: `"@comecut view project properties"`.
- From there, simply continue collaborating on your edits using natural language!


Configuration example:  `~/.codex/config.toml`  
```
[mcp_servers.comecut]
url = "http://127.0.0.1:18989/mcp"
http_headers = { Authorization = "Bearer XXXXXXX-key-XXXXXXX" }
```
> The IP and key are set when the MCP is launched within ComeCut.   

---

## ✨ AI-Powered Ecosystem

### 🌐 100+ Global APIs & Large Models
ComeCut integrates with the world's leading AI providers to bring you the latest in generative video and audio technology.

<div align="center">
  <img src='./example/api.png' width="80%" />
</div>

### 📝 Smart Subtitle Translation (SRT/VTT/LRC)
Effortlessly translate subtitles into multiple languages with one click, supporting dual-language display.

<div align="center">
  <img src='./example/image02.png' width="90%" style="border-radius: 8px; margin-top: 20px;" />
</div>

---

## 🗺️ Roadmap (In Progress)

<div align="center">
  <img src='./example/dubbing.jpg' width="90%" style="border-radius: 8px; margin-top: 20px;" />
<br>Speech Recognition (ASR) → Subtitle Translation → Speech Synthesis (TTS) → Video Synthesis.     
</div><br>  

- [x] 🎙️ **AI Voice Recognition**: Automatically generate subtitles from audio tracks ( Completed ).
- [x] 🎬 **AI Video Translation & Dubbing**: One-click localized dubbing (e.g., English to Mandarin) ( Completed ).
- [ ] 🎭 **AI Creative Studio**: Moving forward, the focus will be on developing content for video creation, enabling the easy production of AI-powered short dramas and animated series..  

> Prioritizes support for the MiniMax-H3 local video generation capability, offering an end-to-end creative workflow:
- Scriptwriting → Character Development → Storyboarding → Generation → Editing → Video Delivery  

---

## ⚡ Get Started

### Online Demo
Try the latest canary build directly in your browser:
👉 **[Canary Build Online Demo](https://juntaosun.github.io/ComeCut/)**

| Windows | MacOS | Linux |
| :---: | :---: | :---: |
| ✅ Beta | ✅ Beta | ✅ Beta |

---

## 💬 Community & Support

- 🌟 **Early Stage**: This project is growing fast! We have many exciting features in the pipeline.
- 💡 **Feedback**: Have an idea or found a bug? Open an [Issue](https://github.com/juntaosun/ComeCut/issues)!
- 🤝 **Contributing**: We appreciate your interest! We recommend waiting for the project to stabilize before making major contributions.

## 👏 News  
- **[2027-01-01]** 🚀 **release v0.2.8** （Fix）
- **[2027-01-01]** 🚀 **release v0.2.7** （Happy New Year）
- **[2026-12-30]** 🚀 **release v0.2.6**   
- **[2026-12-25]** 🚀 **release v0.2.5** （Merry Chrismas!） 
- **[2026-11-30]** 🚀 **release v0.2.4** 
- **[2026-11-03]** 🚀 **release v0.2.3** 
- **[2026-10-28]** 🚀 **release v0.2.2** 
- **[2026-10-20]** 🚀 **release v0.2.1** 
- **[2026-10-19]** 🚀 **release v0.2.0** 
- **[2026-10-07]** 🚀 **release v0.1.9** 
- **[2026-10-05]** 🚀 **release v0.1.8** 
- **[2026-09-14]** 🚀 **release v0.1.7** 
- **[2026-08-30]** 🚀 **release v0.1.6** 
- **[2026-08-12]** 🚀 **release v0.1.5** 
- **[2026-06-13]** 🚀 **release v0.1.4**  
- **[2026-06-10]** 🚀 **release v0.1.3**  
- **[2026-06-06]** 🚀 **release v0.1.2**  
- **[2026-06-05]** 🚀 **release v0.1.1**  
- **[2026-05-18]** 🚀 **Compiled desktop version, website showcase, documentation, and changelog.**    
- **[2025-09-07]** 🚀 **ComeCut project officially started!**

<details>
<summary>View More</summary>
...
</details>

## Acknowledgements

- [audio.cpp](https://github.com/0xShug0/audio.cpp) by ShugoAI — the local audio inference engine.

---

## 🛡️ Privacy & Security
- **No Data Collection**: We don't track you or collect personal information.
- **Local Storage**: All project data is stored in your browser's local storage or your local machine.
- **API Access**: You are responsible for the privacy of the API model and the third-party API and you.  

## 🔑 License
Copyright © 2025 **juntaosun** and contributors.
Licensed under the [GNU Affero General Public License v3.0](LICENSE).

> **Disclaimer**: ComeCut is for educational and research purposes. Users are responsible for complying with local laws and the terms of this license.

---

<div align="center">
  <b>If you find ComeCut helpful, please give us a star! ⭐⭐⭐⭐⭐</b>
</div>
