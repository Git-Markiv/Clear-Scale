<div align="center">

# ✨ ClearScale: AI Image & Video Upscaler

**Upload an image or video → get a sharper, larger version**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-F97316?style=for-the-badge&logo=gradio&logoColor=white)
![Super Resolution](https://img.shields.io/badge/Super%20Resolution-8A2BE2?style=for-the-badge)
![GPU Recommended](https://img.shields.io/badge/GPU-Recommended-brightgreen?style=for-the-badge)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Git-Markiv/ClearScale/blob/main/Upscaler.ipynb)

<img src="results.jpg" alt="Original frames compared with upscaled frames" width="70%"/>

*Left: original · Right: upscaled*

</div>

---

## 📌 Overview

ClearScale is an **AI upscaler for images and videos** that runs in Google Colab. It enlarges your media 2× or 4× and sharpens it, through a dark web interface that works on phones and computers.

## ✨ Features

- 🎨 Two AI models: **Real life** and **Anime Pro**
- 🔍 2× or 4× upscaling, with optional 1080p output
- 📂 Several files at once, by upload, direct link or Google Drive link
- 🎛️ Detail recovery, sharpen, denoise, de-halo, film grain and `.cube` color LUT
- 🎞️ Frame rate doubling and 10-bit HDR10 export
- 🎬 H.264 or H.265, with quality, compression and audio settings
- ⏱️ Time remaining, cancel, auto download and optional Google Drive copy

## 🛠️ Tech Stack

| Area | Tools |
|---|---|
| Language | Python |
| Deep learning | PyTorch, spandrel |
| Models | Real-ESRGAN, Real-CUGAN |
| Web interface | Gradio |
| Video processing | FFmpeg, OpenCV |

## 🔄 How It Works

```
Image / Video → Frames → AI Model → Fine Tuning → Encode → Download
```

1. **Input:** upload a file or paste a link.
2. **Upscale:** the chosen model enlarges each image or video frame.
3. **Tune:** your sharpening, grain and color settings are applied.
4. **Export:** download the finished PNG or MP4.

---

## 🚀 Getting Started

> **Requirements:** a Google account. No installation on your own device.

1. Click the **Open In Colab** button above.
2. Choose **Runtime → Change runtime type → T4 GPU**.
3. Choose **Runtime → Run all**.
4. Open the `gradio.live` link shown at the bottom.

> 🔒 Anyone with that link can use your session, so keep it private.

## 📊 Limits

| Item | Limit |
|---|---|
| Image size | About 4 megapixels |
| Video size | Up to 1080p, 3,600 frames |
| File size | 500 MB |
| Output | 8192 px on the longer side |

## ⚠️ Important Notes

- **Upscaling cannot restore lost detail.** It makes media look cleaner and sharper.
- **Speed depends on the GPU** that Colab gives you. Long videos take a while.
- **HDR export** converts SDR to the HDR10 format and does not add real dynamic range.
- **Use content you have the right to use.**

## 🔮 Future Improvements

- [ ] AI frame interpolation
- [ ] Faster GPU processing
- [ ] Video before-and-after preview

## 🙏 Credits

- [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) (BSD-3-Clause)
- [Real-CUGAN](https://github.com/bilibili/ailab/tree/main/Real-CUGAN) (MIT)
- [spandrel](https://github.com/chaiNNer-org/spandrel) and [Gradio](https://github.com/gradio-app/gradio)

## 📄 License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.

## 👤 Author

**Vikram Mali**
[Portfolio](https://vikram-mali-portfolio.vercel.app/) • [LinkedIn](https://www.linkedin.com/in/vikram-mali-660a34438) • vikram2k04@gmail.com

<div align="center">

⭐ If you find this project useful, please give it a star!

</div>
