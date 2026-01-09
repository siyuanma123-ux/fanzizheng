# 泛癌症核心实验代码

## 目录结构

```
代码1234/
├── CLAM/          # CLAM模型
├── MIREL/         # MIREL模型
└── requirements.txt
```

## CLAM

### 安装
```bash
pip install -r requirements.txt
```

### 使用
```bash
# 1. 创建patches
python CLAM/create_patches_fp.py --source DATA_DIR --save_dir RESULTS_DIR --patch_size 256 --seg --patch

# 2. 特征提取
python CLAM/extract_features_fp.py --data_h5_dir PATCHES_DIR --data_slide_dir DATA_DIR --csv_path CSV_FILE --feat_dir FEAT_DIR

# 3. 训练
python CLAM/main.py --data_root_dir FEAT_DIR --results_dir RESULTS_DIR --exp_code EXP_NAME --task task_1_tumor_vs_normal --model_type clam_sb --k 10

# 4. 评估
python CLAM/eval.py --data_root_dir FEAT_DIR --results_dir RESULTS_DIR --models_exp_code EXP_NAME --save_exp_code EVAL_NAME --task task_1_tumor_vs_normal --model_type clam_sb --k 10
```

## MIREL

### 使用
```bash
# 训练
python MIREL/main.py --config MIREL/config/wsi-c16/cfg_abmil_mirel.yaml --handler clf --multi_run

# 测试
python MIREL/main.py --config MIREL/config/wsi-c16/cfg_abmil_mirel.yaml --handler clf
```
