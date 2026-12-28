# Two calls, one take · 一镜两声

These original prompts are experiments to try separately. They have not been run through the models. Check the [release](https://huggingface.co/LINs-lab/NextGAN-Models), [source code](https://github.com/LINs-lab/NextGAN) and applicable model terms before use.

## NextGAN2.0 with native MiniMax-H3 · sound and picture

> Frame a painted teal cuckoo clock head-on against a soft, snowy mountain village at night. A minute hand clicks upright. Two red shutters swing outward on brass hinges. A single copper bird steps out and raises a blue enamel wing. At two seconds its lower beak drops with a short high wooden whistle. Hold a quiet gap. At three and a half seconds the beak opens once more with a lower whistle. Ease back until the full dial is visible. Keep the bird outside, silent, looking left. One continuous shot with small mechanical clicks. No music, speech or captions.

> 正对一座孔雀绿布谷钟，远处雪村的窗灯虚化。分针咔哒归位，红门沿黄铜铰链向外转。一只铜鸟走到门槛，抬起蓝釉翅。第 2 秒下喙落下，短促的高音木哨响起。停顿后第 3.5 秒再张嘴一次，哨声低一些。镜头退回完整表盘，鸟留在门外望向左边。全程一镜，保留机械轻响，无配乐、对白和字幕。

## NextGAN2.0 Wan2.1 · motion only

> One frontal shot of a winter cuckoo clock. The two red doors hinge outward, exposing a single little brass bird. It opens and closes its beak twice with a clear pause between movements. Each movement lifts a hinged wing. Keep the dial round, the feet planted and the doors open at the end.

> 雪夜布谷钟正面固定镜头。两扇红门向外转，露出一只黄铜鸟。鸟喙开合两次，中间停顿，每次开口翅膀也跟着抬起。保持表盘正圆、双脚落在门槛上，最后两扇门都敞开。

Compare the same Wan prompt and seed at one, two and four generator calls when supported. Count distinct beak openings and check whether the hinge and feet stay in place. For native audio clips, mark the first audible attack of each call and compare it to the first visible opening. Divide the frame difference by the clip’s actual frame rate. The supplied 24 fps local control shifts both events by six frames.

在支持的 Wan 配置中固定提示词和种子，分别用一、二、四次生成器调用进行对照。数清开口次数，检查铰链和鸟爪是否漂移。对有声音的片段，分别标出鸟鸣起点和张嘴起点，用帧差除以实际帧率。离线示范为每秒 24 帧，延迟版两声各推迟六帧。
