![10Eros H3 for ComfyUI](https://raw.githubusercontent.com/acdevmedia/comfyui-eros-h3/develop/docs/banner.png)

**Make videos with sound from a sentence or a photo.** This template runs [10Eros-Max H3](https://huggingface.co/TenStrip/10Eros-Max) (MiniMax H3 with an 8-step turbo merged in) in ComfyUI. Everything installs itself: no terminal, no downloads by hand.

> **New to Runpod?** A *Pod* is a GPU computer you rent by the hour. This *template* sets it up for you. You pay while it runs, so **Terminate** it when you're done.

## What you need

- **A GPU with 80 GB or more:** A100 80 GB (tested), H100, or RTX PRO 6000 (faster).
- **The 200 GB container disk** the template sets. Don't make it smaller.
- *Optional:* a Hugging Face token (see Tips). The models download without one.

## Start in 4 steps

1. Click **Deploy**, choose an 80 GB GPU and keep the default disk.
2. Open the Pod's **Logs**. The first start downloads and checks about **63 GB** of models, which takes a few minutes.
3. Wait for **ComfyUI is READY on port 8188**.
4. Click **Connect → HTTP 8188 (ComfyUI)**.

## Make your first video

Open **Workflows** (left sidebar) → **H3 video (10Eros beta7 fix1)**:

| Workflow | You give it | Start here if… |
|---|---|---|
| **01 Image to Video** | a photo and a prompt | you have a picture to bring to life |
| **02 Text to Video** | a prompt | you're starting from words |
| 03 / 04 Standard 20-step | same as 01 / 02 | you want to compare with base H3 (slower) |
| 05 Text to Audio | a description | you only want sound (FLAC) |
| 06 Audio to Video | an audio clip and a prompt | you have your own soundtrack |
| 07 Reference Video to Video | a 2–15 s clip | you want to change an existing shot |

Type your prompt in **01 · Describe your shot**. H3 makes the audio from the same prompt, so describe the sound and any dialogue too. For image-to-video, upload your photo in **Starting image**. Then click **Run**.

**Speed:** a 10 s clip takes about 1.6 minutes on an A100, and the default 30 s clip about 7.5 minutes. Set **Duration**, size and **Seed** in **02 · Shot settings**. The seed changes every run; fix it to repeat a take.

## Save your videos

- Each result has a download button in **03 · Your video**.
- **To download a whole folder:** before deploying, add two Runpod **Secrets**, `COPYPARTY_USERNAME` and `COPYPARTY_SECRET` (any name and password you choose). Then open **Connect → HTTP 3923 (Copyparty)** and sign in. It's read-only.
- **The disk is temporary.** Download what you want to keep before you stop or terminate the Pod.

## Tips

- **Smaller download:** set `MODEL_MODE` to `eros` (about 42 GB, workflows 01, 02, 05–07 only).
- **Hugging Face token:** in Runpod open **Settings → Secrets**, add `HUGGINGFACE_TOKEN` with a *Read* token from [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens). It avoids download rate limits.
- **Pod won't start or shows a CUDA error?** This image needs a CUDA 13 driver. On the Deploy page, filter by CUDA version 13.0.
- **Connect shows 403?** Open `https://<your-pod-id>-8188.proxy.runpod.net` in a new tab.
- **Long clips:** H3 was trained on 5–15 s clips. Longer works, but watch for repeating motion or audio drift.

📖 **Full guide** (speed settings, every option, how it's built): [github.com/acdevmedia/comfyui-eros-h3](https://github.com/acdevmedia/comfyui-eros-h3)
