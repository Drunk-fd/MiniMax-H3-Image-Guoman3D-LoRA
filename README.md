# MiniMax-H3-Image-Guoman3D-LoRA

3D国漫写实画风 LoRA for MiniMax-H3-Image, trigger `gm3d_cg`

## 模型介绍

这是为 **MiniMax-H3-Image** 训练的 3D 国漫写实画风 LoRA，用于生成具有 3D 国漫 CG 质感的写实风格图像。

- **基础模型**：MiniMax-H3-Image
- **触发词**：`gm3d_cg`
- **建议 LoRA 强度**：0.8-1.2

## 使用方法

在提示词中加入触发词 `gm3d_cg`，并将 LoRA 强度设置在 0.8-1.2 之间，例如：

```text
gm3d_cg, 一位身穿红色长裙的少女, 3D国漫写实画风, 精致面部, 电影级光影
```

## 权重下载

权重文件通过本仓库的 [Releases](https://github.com/Drunk-fd/MiniMax-H3-Image-Guoman3D-LoRA/releases) 附件提供，每个文件约 489 MB：

| 步数版本 | 文件名 |
| --- | --- |
| step1000 | `MiniMaxH3Image_LoRA_step_1000.safetensors` |
| step2000 | `MiniMaxH3Image_LoRA_step_2000.safetensors` |
| step3000 | `MiniMaxH3Image_LoRA_step_3000.safetensors` |
| step4000 | `MiniMaxH3Image_LoRA_step_4000.safetensors` |
| step5000 | `MiniMaxH3Image_LoRA_step_5000.safetensors` |

## 步数版本说明

提供 step1000 / step2000 / step3000 / step4000 / step5000 五个步数版本。一般来说，训练步数越高，画风越强；步数过高（5000 步以上）容易过拟合。请结合下方效果对比图，按自己的画面需求选择版本。

## 效果对比

以下为 A、B 两组在 step2000 / 3000 / 4000 / 5000 四个步数下的效果对比图，单图原图在 `images/` 目录中。

### A 组（四视图）

![A组 step2000-5000 效果对比](images/GRID_A_4view_2000_3000_4000_5000.jpg)

单图：[step2000](images/A_4view_step2000.png) · [step3000](images/A_4view_step3000.png) · [step4000](images/A_4view_step4000.png) · [step5000](images/A_4view_step5000.png)

### B 组（红衣少女）

![B组 step2000-5000 效果对比](images/GRID_B_redgirl_2000_3000_4000_5000.jpg)

单图：[step2000](images/B_redgirl_step2000.png) · [step3000](images/B_redgirl_step3000.png) · [step4000](images/B_redgirl_step4000.png) · [step5000](images/B_redgirl_step5000.png)

## 魔搭（ModelScope）

- 原仓库：https://modelscope.cn/models/sun4148516/MiniMax-H3-Image-Guoman3D-LoRA
- AIGC 版：https://www.modelscope.cn/models/sun4148516/MiniMax-H3-Image-Guoman3D-LoRA-step2000

## 许可证

本仓库采用 [Apache-2.0](LICENSE) 许可证。
