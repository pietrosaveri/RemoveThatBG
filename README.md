
<p align="center">
  <img src="Logos/AppLogo/RemoveThatBG_App.png" width="300">
</p>


<h1 align="center">
RemoveThatBG!



<h1 align="center">
	<p align="center">
  <img src="https://img.shields.io/badge/mac%20os-000000?style=for-the-badge&logo=apple&logoColor=white" style="margin: 0 6px;">
    <a href="https://apps.apple.com/it/app/removethatbg/id6755720387?l=en-GB&mt=12">
    <img src="https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg" height="28" style="margin: 0 6px;">
  </a>
  <img src="https://img.shields.io/badge/swift-orange?style=for-the-badge&logo=swift&logoColor=white" style="margin: 0 6px;">
</p>
<img src="https://img.shields.io/static/v1?label=%F0%9F%8C%9F&message=Is%20Useful&style=flat&color=BC4E99" alt="Star Badge"/>
<img src="https://img.shields.io/static/v1?label=%F0%9F%8E%A8&message=High%20Quality&style=flat&color=6A5ACD" alt="High Quality Badge"/>
<img src="https://img.shields.io/static/v1?label=%F0%9F%96%B1%EF%B8%8F&message=Drag%20&%20Drop&style=flat&color=20B2AA" alt="Drag and Drop Badge"/>
<img src="https://img.shields.io/static/v1?label=%E2%9A%A1&message=Fast&style=flat&color=FFA500" alt="Fast Badge"/>
<img src="https://img.shields.io/static/v1?label=%F0%9F%96%B8&message=All%20Formats&style=flat&color=4B0082" alt="All Formats Badge"/>

</h1>

# About the App

Have you ever had to do a PowerPoint or a presentation where you needed an image, but it had a horrible background?
You probably went on Google and typed "image background removal," and yes, a lot of sites are there, they work great, but wait you have to first decide which site, then you probably get flash-banged by lots of ads, and when you can finally edit your image, WAIT, login! Don’t want to login?
You can only download it in 240p.

I hated that. It takes too long, and I don’t want to lose quality. I wanted something quick, easy to reach, always ready when I needed it the most.
Enter **RemoveThatBG!**, a standalone app that lives rent-free in your top bar menu on your Mac, you (and your CPU/RAM) won’t even notice it’s there! But when you need it, it’s ready for action, always waiting for you.

Just open it and drag and drop (or paste) any image, even the infamous WebP! From anywhere, Finder, Google, WhatsApp...wait just a few seconds and **BOOM!** In just a couple of little seconds, your image will be ready. From now on, it’s pretty easy: you can copy or drag it wherever you want.
Have fun!!

![Demo Video](/Video/screen.gif)


<div align="center">

### Download RemoveThatBG

<div style="display: inline-block; margin-right: 24px; vertical-align: top;">

**Original version (Python backend)**

<a href="https://github.com/pietrosaveri/RemoveThatBG/releases/download/1.0/RemoveThatBG.dmg">
  <img src="https://img.shields.io/badge/Download%20DMG-blue?style=for-the-badge" width="320" />
</a>

<br>
<sub>(Not a scam)</sub>

</div>

<div style="display: inline-block; vertical-align: top;">

**Mac App Store version**

<a href="https://apps.apple.com/it/app/removethatbg/id6755720387?l=en-GB&mt=12">
  <img src="https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg" height="60" style="margin: 0 6px;">
</a>

</div>

</div>


---

# Features
<div align="center">
	<img src="https://img.shields.io/badge/MacOS-Menu%20Bar%20App-blue?style=for-the-badge" />
	<img src="https://img.shields.io/badge/No%20Ads-100%25%20Private-brightgreen?style=for-the-badge" />
	<img src="https://img.shields.io/badge/Open%20Source-rembg%20%26%20SwiftUI-orange?style=for-the-badge" />
</div>

---

**Instant Background Removal:** Drag, drop, or paste any image, RemoveThatBG! instantly removes the background with high accuracy.

**Multi-Format Support:** Works with PNG, JPEG, WebP, and more. Paste or drop images from Finder, browsers, or messaging apps.

**Menu Bar Integration:** Lives in your Mac’s top bar for one-click access. No clutter, always ready.

**No Ads, No Login:** 100% privacy. No registration, no annoying ads, no watermarks.

**High-Quality Output:** Maintains original image resolution and quality.

**Model Selection:**
	The default model is **u2netp.onnx** (the lightest, fastest to download, and works offline immediately). However, it is not the best in terms of background removal quality. 
	For best results, switch to **isnet-general-use** in Settings → Model Tab. This model offers superior performance and accuracy, especially for complex images.
	Choose from a range of state-of-the-art models for portraits, anime, high-res, and more. All models are stored locally for fast, offline use.

**Design Customization:** Personalize your experience with animation and design settings.

**Open Source:** Powered by [rembg](https://github.com/danielgatis/rembg) and modern SwiftUI.

---

# Settings (⌘+,)

RemoveThatBG! offers a beautiful, incredibly good looking intuitive settings page to tailor the app to your workflow:

### 📦 Model Tab
- **Default Model:** `u2netp.onnx` is selected by default for instant, lightweight performance. For higher quality, switch to `isnet-general-use`.
- **Model Selection:** Pick from a curated list of background removal models, each optimized for different scenarios (general, human, anime, high-res, etc.).
- **Model Status:** Instantly see if a model is downloaded and ready to use. Models are stored in `'/Users/<USER_NAME>/Library/Application Support/RemoveThatBG/models'` for offline performance. Note to the `Library` foleder is a hidden folder, use `cmd+shift+.` to find it.
- **Speed & Performance:** The first use of a new model downloads it automatically. Subsequent uses are much faster. Swift–Python integration is actively optimized for speed.
- **Descriptions:** Each model includes a detailed description to help you choose the best fit for your needs.

### 🎨 Design Tab
- **Animation:** Toggle popover animation for a smoother, more delightful experience.
- **Modern UI:** Enjoy a clean, elegant interface with accent colors and smooth transitions.
- **Future Features:** More design customization options are planned, including themes and advanced UI tweaks.

# Installation

1. **Download:** Get the latest release of RemoveThatBG!
2. **Install:** Drag the app into your Applications folder.
3. **Launch:** Click the RemoveThatBG! icon in your Mac’s top bar.

---

# Usage

1. Click the menu bar icon to open RemoveThatBG!.
2. Drag and drop or paste your image into the app window.
3. Wait a few seconds while the background is removed.
4. Copy or drag the processed image wherever you need it.

# ! NEW *(sad)* UPDATE !
There a 2 main branches: 

- **main:** This is the original app, built with a Python backend and using [rembg](https://github.com/danielgatis/rembg). It supports multiple specialized local models and can run fully offline. Truly amazing, created by my own original mind. (this version is only avaible here on github in the releases section)

- **appleAPI:** This is the App Store friendly version. It can be sandboxed, doesn’t rely on a Python backend, and instead uses Apple’s official API. I know, It's sadder, less customizable and feature-rich, kinda mainstream, but hey i can sell it on the App Store (please support me) => [DOWLOAD HERE FROM APPSTORE!!](https://apps.apple.com/it/app/removethatbg/id6755720387?l=en-GB&mt=12)

---
# 🙏 Credits & Thanks

- **Background removal powered by [rembg](https://github.com/danielgatis/rembg)**
- Created by Pietro Saveri for a real need.

---

