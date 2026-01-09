# 泛癌症核心实验代码

本目录包含泛癌症研究项目的核心实验代码，已排除所有可视化相关代码，仅保留核心训练、评估和数据处理功能。

## 目录结构

```
代码1234/
├── CLAM/                    # CLAM模型核心代码
│   ├── main.py              # 训练主程序
│   ├── eval.py              # 评估脚本
│   ├── models/              # 模型定义
│   ├── utils/               # 工具函数
│   ├── dataset_modules/     # 数据集模块
│   ├── wsi_core/            # WSI处理核心
│   ├── create_patches.py    # 创建patches（旧版）
│   ├── create_patches_fp.py # 创建patches（快速版）
│   ├── extract_features.py  # 特征提取（旧版）
│   └── extract_features_fp.py # 特征提取（快速版）
│
├── MIREL/                   # MIREL模型核心代码
│   ├── main.py              # 训练主程序
│   ├── model/               # 模型定义
│   ├── dataset/             # 数据集模块
│   ├── loss/                # 损失函数
│   ├── eval/                # 评估模块
│   ├── utils/               # 工具函数
│   ├── optim/               # 优化器
│   └── config/              # 配置文件
│
└── requirements.txt         # Python依赖包

```

## CLAM 使用说明

CLAM (Clustering-constrained Attention Multiple Instance Learning) 是一个用于全切片图像(WSI)分类的弱监督学习方法。

### 1. 环境配置

推荐使用conda环境：

```bash
conda env create -f CLAM/env.yml
conda activate clam_latest
```

或使用pip安装：

```bash
pip install -r requirements.txt
```

### 2. 数据预处理

#### 步骤1: 创建patches（推荐使用快速版本）

```bash
python CLAM/create_patches_fp.py \
    --source DATA_DIRECTORY \
    --save_dir RESULTS_DIRECTORY \
    --patch_size 256 \
    --seg --patch --stitch
```

#### 步骤2: 特征提取

```bash
python CLAM/extract_features_fp.py \
    --data_h5_dir PATCHES_DIRECTORY \
    --data_slide_dir DATA_DIRECTORY \
    --csv_path CSV_FILE \
    --feat_dir FEATURES_DIRECTORY \
    --batch_size 256
```

### 3. 训练模型

```bash
python CLAM/main.py \
    --data_root_dir FEATURES_DIRECTORY \
    --results_dir RESULTS_DIR \
    --exp_code EXPERIMENT_NAME \
    --task task_1_tumor_vs_normal \
    --model_type clam_sb \
    --model_size small \
    --k 10 \
    --max_epochs 200 \
    --lr 1e-4
```

### 4. 评估模型

```bash
python CLAM/eval.py \
    --data_root_dir FEATURES_DIRECTORY \
    --results_dir RESULTS_DIR \
    --models_exp_code EXPERIMENT_NAME \
    --save_exp_code EVAL_EXPERIMENT_NAME \
    --task task_1_tumor_vs_normal \
    --model_type clam_sb \
    --model_size small \
    --k 10
```

## MIREL 使用说明

MIREL (Multi-Instance Residual Evidential Learning) 用于多实例不确定性估计。

### 1. 训练模型

```bash
python MIREL/main.py \
    --config MIREL/config/wsi-c16/cfg_abmil_mirel.yaml \
    --handler clf \
    --multi_run
```

### 2. 测试模型

```bash
python MIREL/main.py \
    --config MIREL/config/wsi-c16/cfg_abmil_mirel.yaml \
    --handler clf
```

### 3. 配置文件

配置文件位于 `MIREL/config/` 目录下，包括：
- `mnist-bags/`: MNIST数据集配置
- `cifar10-bags/`: CIFAR10数据集配置
- `wsi-c16/`: CAMELYON16数据集配置

## 依赖包

主要依赖包包括：

- PyTorch >= 1.9.0
- torchvision >= 0.10.0
- numpy >= 1.21.0
- pandas
- h5py
- openslide-python
- scikit-learn
- scipy
- tqdm
- timm
- PyYAML

完整依赖列表请参考 `requirements.txt`。

## 注意事项

1. **数据路径**: 请根据实际情况修改代码中的数据路径
2. **GPU要求**: 训练过程需要GPU支持，建议使用CUDA
3. **内存要求**: WSI处理需要较大内存，建议至少16GB RAM
4. **OpenSlide**: 处理WSI文件需要安装OpenSlide库

## 引用

如果使用CLAM，请引用：
```
@article{lu2020data,
  title={Data-efficient and weakly supervised computational pathology on whole-slide images},
  author={Lu, Ming Y and Williamson, Drew FK and Chen, Tiffany Y and Chen, Richard J and Barbieri, Matteo and Mahmood, Faisal},
  journal={Nature biomedical engineering},
  year={2020}
}
```

如果使用MIREL，请引用：
```
@InProceedings{pmlr-v235-liu24ac,
    title = {Weakly-Supervised Residual Evidential Learning for Multi-Instance Uncertainty Estimation},
    author = {Liu, Pei and Ji, Luping},
    booktitle = {Proceedings of the 41st International Conference on Machine Learning},
    year = {2024}
}
```

## 许可证

- CLAM: GPLv3 License (非商业学术用途)
- MIREL: 请参考原始仓库的许可证

## 联系方式

如有问题，请参考原始项目仓库：
- CLAM: https://github.com/mahmoodlab/CLAM
- MIREL: https://github.com/liupei101/MIREL

