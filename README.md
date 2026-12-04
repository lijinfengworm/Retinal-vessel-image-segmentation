# MSRNet: Multi-Scale Recurrent Encoder-Decoder Network for Retinal Vessel Segmentation

基于多尺度循环编解码网络（MSRNet）的视网膜血管图像分割。包含模型定义、训练与测试命令行入口：

- **MSRE**（多尺度循环编码器，并行注意力）
- **CAAM**（坐标感知注意力机制）
- **IFEM**（交互式特征增强模块）
- **RADC**（循环注意力解码器）

## 源码下载

从右侧 GitHub Releases 下载 MSRNet.zip 并解压。

## 仓库结构

### 当前版本

```
MSRNet/
├── msrnet.py                # 模型 + 训练/测试入口（单文件 CLI）
├── requirements.txt         # 依赖列表
├── README.md
├── data/                    # 数据目录（按 split 划分）
│   ├── train/
│   │   ├── images/          # 原始眼底图像
│   │   └── masks/           # 血管标注掩膜
│   ├── val/
│   │   ├── images/
│   │   └── masks/
│   └── test/
│       ├── images/
│       └── masks/
└── runs/
    └── seed_42/
        └── best.pt          # 验证集最优权重
```

- `data/` 与 `runs/` 不随源码分发，由使用者按下方说明自行放置。

## 环境要求

### 环境安装

解压源码并放入本地文件夹。

CPU 安装：

```
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements.txt
```

GPU 安装（以 CUDA 12.x 为例）：

```
pip install torch --index-url https://download.pytorch.org/whl/cu121
pip install -r requirements.txt
```

验证：

```
python -c "import torch, numpy, PIL, tqdm; print(torch.__version__, torch.cuda.is_available())"
```

## 数据准备

### 数据集下载

论文在四个公开视网膜血管数据集上评估，官方获取地址：

| 数据集 | 图像数 | 训练/测试划分 | 分辨率 | 官方地址 |
|---|---|---|---|---|
| DRIVE | 40 | 20 / 20 | 568×584 | https://drive.grand-challenge.org/ |
| STARE | 20 | 4-fold 交叉验证 | 700×605 | https://cecas.clemson.edu/~ahoover/stare/ |
| CHASE_DB1 | 28 | 20 / 8 | 900×960 | https://blogs.kingston.ac.uk/retinal/chasedb1/ |
| HRF | 45 | 30 / 15 | 2824×4288 | https://www5.cs.fau.de/research/data/fundus-images/ |

### 目录布局（默认方式）

代码按 `data_root/<split>/images` 与 `data_root/<split>/masks` 查找图像和掩膜：

```
data/
├── train/
│   ├── images/
│   │   ├── 01.jpg
│   │   └── ...
│   └── masks/
│       ├── 01.png
│       └── ...
├── val/
│   ├── images/
│   └── masks/
└── test/
    ├── images/
    └── masks/
```

规则（来自 `find_image_mask_pairs()`）：

- 图像扩展名：`.jpg`、`.jpeg`、`.png`、`.bmp`、`.tif`、`.tiff`。
- 掩膜扩展名：`.png`、`.bmp`、`.tif`、`.tiff`。
- **按文件名 stem 一一匹配**：`images/01.jpg` 必须对应 `masks/01.png`；找不到会抛 `FileNotFoundError`。

### 用 CSV 指定划分（可选）

`--split-csv` 指向一个 CSV 文件，必须包含 `image`、`mask`、`split` 三列：

```
image,mask,split
data/train/images/21.jpg,data/train/masks/21.png,train
data/val/images/05.jpg,data/val/masks/05.png,val
data/test/images/01.jpg,data/test/masks/01.png,test
```

- 编码使用 `utf-8-sig`，兼容 Excel 导出的 BOM。
- STARE 未提供官方划分时，可用 CSV 指定 4-fold 交叉验证的每一折。

## 训练

### 复现（论文设置）

SGD（momentum 0.9）+ 余弦退火学习率，初始学习率 0.001，权重衰减 0.001，最大 epoch 1000，batch size 8：

```
python msrnet.py --mode train --data-root data --output-dir runs/msrnet_drive --device cuda --num-classes 2 --image-size 256 --batch-size 8 --epochs 1000 --lr 0.001 --momentum 0.9 --weight-decay 0.001 --scheduler cosine --grad-clip 1.0 --patience 100 --num-workers 4 --seeds 42
```

- 论文实验环境：Intel i9-12900T CPU、64 GB RAM、NVIDIA GeForce RTX 3090、Ubuntu 18.04。
- `--output-dir` 下按种子生成 `seed_42/best.pt`（验证集最优权重）。

## 测试 / 评估

### 命令

```
python msrnet.py --mode test --checkpoint runs/msrnet_drive/seed_42/best.pt --data-root data --eval-split test --device cuda --image-size 256 --num-classes 2 --batch-size 8 --num-workers 4
```

### 评估指标

Acc、Se（Sensitivity）、Sp（Specificity）、AUC、F1、MCC。

论文报告的 DRIVE 测试集结果：

| Acc | Se | Sp | AUC | F1 | MCC |
|---|---|---|---|---|---|
| 0.9743 | 0.8295 | 0.9842 | 0.9905 | 0.8673 | 0.8546 |
