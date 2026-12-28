# 两点钟

[看有声短片](demo.mp4) · [提示词与检查方法](prompts.md) · [English](README.md)

雪夜里，红木门打开，一只黄铜小鸟先高后低叫了两声。把声音推迟六帧，哪一次更容易看出嘴和声音错开？

1. 在 [index.html](index.html) 页面选择下载原始文件，用浏览器离线打开。保留 **Sound**，点 **Play** 播放同步版。
2. 选 **Audio +250 ms** 重播。画面完全相同，整条音轨延后四分之一秒。建议用同一设备比较，耳机和扬声器可能有不同的播放延迟。
3. 点 **First call** 看第 51 帧的下喙，拖动进度条在 3.50 秒附近检查第二次开口。点 **Save PNG** 保存当前画面。预览动图无声，MP4 保留同步版音效。

下载[关门](before.png)和[开门](after.png)两张原图，在 [Teruns 双图工具](https://teruns.com/before-after-studio?utm_source=github&utm_medium=two_oclock&utm_campaign=before-after-studio&utm_content=before-after-studio) 分别载入，选 **Side by side** 并让两图完整显示，导出对照图。也可以固定手机，拍下盒盖打开前后的变化。齿轮运动和声音延迟实验在离线文件里完成。[更多可试做案例](https://github.com/Haihe2026/awesome-ai-motion-examples)

[NextGAN2.0 模型卡](https://huggingface.co/LINs-lab/NextGAN-Models)展示了原生 H3 文本生成音视频的样例，另有 Wan2.1 视频权重。[作者的验证说明](https://huggingface.co/LINs-lab/NextGAN-Models/blob/main/h3/validation.md)中，转换后适配器在 ComfyUI 里输入首尾帧的完整生成仍待验证。

本片由 Teruns 用代码原创绘制，声音在本地合成。没有调用模型或使用外部媒体，不能据此判断模型性能。MIT 许可仅覆盖本仓库原创文件。外部模型另有许可及地区限制。
