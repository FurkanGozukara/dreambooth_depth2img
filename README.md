<!-- SECOURSES:START -->
<div align="center">

# DreamBooth for Stable Diffusion 2 Depth: Train the depth2img Model

**A training script by epitaque that teaches a new subject to the Stable Diffusion 2 depth model, using depth maps that it makes from your training photos.**

<a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="SECourses on Patreon"></a>
<a href="https://furkangozukara.com/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=TBq1bhY8BOc"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **SECourses keeps this copy for its Patreon members.** Our own 1-click installers, apps and updates are on Patreon: **[SECourses on Patreon](https://www.patreon.com/c/SECourses)**
>
> Questions? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [epitaque/dreambooth_depth2img](https://github.com/epitaque/dreambooth_depth2img)

This project changes the DreamBooth script of Diffusers so that it can train the Stable Diffusion 2 depth model. It creates a depth map for every training image and gives it to the network as an extra condition. A notebook shows how to use it.

It dates from December 2022; the trainers below cover current models.

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=TBq1bhY8BOc"><img src="https://img.youtube.com/vi/TBq1bhY8BOc/maxresdefault.jpg" width="100%" alt="Make Epic 3D Text With Free AI, No Photoshop or Design Skills: Stable Diffusion Depth (2023)"></a><br><a href="https://www.youtube.com/watch?v=TBq1bhY8BOc"><b>Make Epic 3D Text With Free AI, No Photoshop or Design Skills: Stable Diffusion Depth (2023)</b></a><br><a href="https://furkangozukara.com/videos/how-to-generate-stunning-epic-text-by-stable-diffusion-ai-no/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=Bdl-jWR3Ukc"><img src="https://img.youtube.com/vi/Bdl-jWR3Ukc/maxresdefault.jpg" width="100%" alt="Teach Stable Diffusion Your Own Face With Just 12 Photos: DreamBooth Guide (Automatic1111, 2023)"></a><br><a href="https://www.youtube.com/watch?v=Bdl-jWR3Ukc"><b>Teach Stable Diffusion Your Own Face With Just 12 Photos: DreamBooth Guide (Automatic1111, 2023)</b></a><br><a href="https://furkangozukara.com/videos/zero-to-hero-stable-diffusion-dreambooth-tutorial-by-using/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 📖 Guides on furkangozukara.com

- [LoRA and Fine-Tuning Training: Kohya, Musubi Tuner, OneTrainer, AI Toolkit](https://furkangozukara.com/topics/lora-training/): Train your own LoRAs and full checkpoints (FLUX, Qwen Image, Wan, SDXL, SD 1.5): 1-click trainer installers, the best configs, full tutorials and our training research.
- [AI Model Training Tutorials: LoRA, DreamBooth & Fine-Tuning (Kohya, OneTrainer)](https://furkangozukara.com/playlists/master-stable-diffusion-dreambooth/): Train AI image and video models on your own photos: LoRA training, DreamBooth and full fine-tuning for Stable Diffusion, SDXL, FLUX, Qwen Image, Wan and more.

## 🧩 Related SECourses apps and posts

- **[Musubi Tuner App: 1-Click LoRA & Fine-Tune Training With 435 Presets](https://www.patreon.com/posts/137551634)**: SECourses Musubi Tuner trains LoRAs and full fine-tunes of Qwen Image, Wan 2.2, FLUX 2, Z Image and LTX 2.3 on Windows or cloud GPUs with 435 ready presets. ([guide](https://furkangozukara.com/apps/musubi-tuner-app-1-click-lora-fine-tune-training-with-435-presets/))
- **[Ostris AI-Toolkit 1-Click Installers: LoRA Training on Windows & Cloud](https://www.patreon.com/posts/140089077)**: Ostris AI-Toolkit installs automatically on Windows, RunPod, SimplePod and Massed Compute and is now patched to train on custom single-file base models. ([guide](https://furkangozukara.com/apps/ostris-ai-toolkit-1-click-installers-lora-training-on-windows-cloud/))

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

## Original project README

<!-- SECOURSES:END -->

# Dreambooth with depth2image
This repo adapts the dreambooth script from diffusers to train the [stabilityai/stable-diffusion-2-depth](https://huggingface.co/stabilityai/stable-diffusion-2-depth) model.  
It works by creating a depth map from all the input images, then adds those depth maps as conditioning to the unet.  
Check out the notebook for a demo of how to use the script.  
I used the conda `environment.yaml` from the stable diffusion GitHub repo.  

## NOTICE
At the time of writing, `StableDiffusionDepth2ImgPipeline` is supported only on the `main` branch of `transformers`. Install it with the following:
```
pip uninstall -y transformers
pip install git+https://github.com/huggingface/transformers.git@main
```
