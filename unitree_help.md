# Unitree G1 與 Qmini 使用指南

本文檔整理了 Unitree G1 和 Qmini 機器人在 GMR (General Motion Retargeting) 系統中的使用方法。

---

## 📋 目錄

- [機器人規格對比](#機器人規格對比)
- [Unitree G1 使用指令](#unitree-g1-使用指令)
- [Qmini 使用指令](#qmini-使用指令)
- [常見動作類型](#常見動作類型)
- [進階參數說明](#進階參數說明)
- [故障排除](#故障排除)

---

## 機器人規格對比

| 項目 | Unitree G1 | Unitree G1 with Hands | Qmini |
|------|-----------|----------------------|-------|
| **總自由度 (DoF)** | 29 | 43 | 10 |
| **腿部** | 2×6 = 12 DoF | 2×6 = 12 DoF | 2×5 = 10 DoF |
| **腰部** | 3 DoF | 3 DoF | - |
| **手臂** | 2×7 = 14 DoF | 2×7 = 14 DoF | - |
| **手部** | - | 2×7 = 14 DoF | - |
| **支援數據格式** | SMPL-X, BVH, FBX | SMPL-X, BVH, FBX | SMPL-X, BVH |
| **機器人類型** | 全身人形 | 全身人形+靈巧手 | 雙足機器人 |

---

## Unitree G1 使用指令

### 1. SMPL-X 格式轉換 (AMASS/OMOMO 數據集)

#### 基本轉換
```bash
# 單個文件轉換
python scripts/smplx_to_robot.py \
    --smplx_file datasets/AMASS/BMLrub/rub081_0031_rom_stageii.npz \
    --robot unitree_g1 \
    --save_path outputs/g1_motion.pkl
```

#### 帶有靈巧手的版本
```bash
python scripts/smplx_to_robot.py \
    --smplx_file datasets/AMASS/BMLrub/rub081_0031_rom_stageii.npz \
    --robot unitree_g1_with_hands \
    --save_path outputs/g1_with_hands_motion.pkl
```

#### 批量處理數據集
```bash
python scripts/smplx_to_robot_dataset.py \
    --robot unitree_g1
```

### 2. BVH 格式轉換 (LAFAN1 數據集)

#### 舞蹈動作
```bash
# 轉換
python scripts/bvh_to_robot.py \
    --bvh_file datasets/LAFAN1/dance1_subject1.bvh \
    --robot unitree_g1 \
    --save_path outputs/g1_dance.pkl

# 可視化
python scripts/vis_robot_motion.py \
    --robot unitree_g1 \
    --robot_motion_path outputs/g1_dance.pkl
```

#### 走路動作
```bash
python scripts/bvh_to_robot.py \
    --bvh_file datasets/LAFAN1/walk1_subject1.bvh \
    --robot unitree_g1 \
    --save_path outputs/g1_walk.pkl \
    --motion_fps 30
```

#### 跳躍動作
```bash
python scripts/bvh_to_robot.py \
    --bvh_file datasets/LAFAN1/jumps1_subject1.bvh \
    --robot unitree_g1 \
    --save_path outputs/g1_jump.pkl
```

#### 打鬥動作
```bash
python scripts/bvh_to_robot.py \
    --bvh_file datasets/LAFAN1/fight1_subject2.bvh \
    --robot unitree_g1 \
    --save_path outputs/g1_fight.pkl
```

### 3. FBX 格式轉換 (OptiTrack 數據)

#### 離線 FBX 轉換
```bash
python scripts/fbx_offline_to_robot.py \
    --fbx_file path/to/mocap.fbx \
    --robot unitree_g1 \
    --save_path outputs/g1_mocap.pkl
```

#### 實時 OptiTrack 轉換
```bash
python scripts/optitrack_to_robot.py \
    --robot unitree_g1
```

### 4. 視頻轉機器人動作 (GVHMR)

```bash
# 使用 GVHMR 從單目視頻提取人體姿態並轉換
python scripts/gvhmr_to_robot.py \
    --video_path path/to/video.mp4 \
    --robot unitree_g1 \
    --save_path outputs/g1_from_video.pkl
```

### 5. 可視化與錄影

#### 基本可視化
```bash
python scripts/vis_robot_motion.py \
    --robot unitree_g1 \
    --robot_motion_path outputs/g1_motion.pkl
```

#### 錄製視頻
```bash
python scripts/vis_robot_motion.py \
    --robot unitree_g1 \
    --robot_motion_path outputs/g1_motion.pkl \
    --record_video \
    --video_path videos/g1_demo.mp4
```

#### 循環播放
```bash
python scripts/bvh_to_robot.py \
    --bvh_file datasets/LAFAN1/dance1_subject1.bvh \
    --robot unitree_g1 \
    --loop \
    --save_path outputs/g1_dance_loop.pkl
```

### 6. 查看 URDF 模型
```bash
# 使用 Isaac Gym 查看 G1 模型結構
python scripts/vis_robot_urdf.py
# 需要修改腳本內的 asset_file 為：
# asset_file = "unitree_g1/g1.urdf"
```

---

## Qmini 使用指令

### 1. SMPL-X 格式轉換

```bash
# 單個文件轉換
python scripts/smplx_to_robot.py \
    --smplx_file datasets/AMASS/BMLrub/rub081_0031_rom_stageii.npz \
    --robot qmini \
    --save_path outputs/qmini_motion.pkl

# 可視化
python scripts/vis_robot_motion.py \
    --robot qmini \
    --robot_motion_path outputs/qmini_motion.pkl
```

### 2. BVH 格式轉換 (推薦用於 Qmini)

#### 走路動作 (最適合雙足機器人)
```bash
# 基本走路
python scripts/bvh_to_robot.py \
    --bvh_file datasets/LAFAN1/walk1_subject1.bvh \
    --robot qmini \
    --save_path outputs/qmini_walk.pkl

# 不同速度的走路
python scripts/bvh_to_robot.py \
    --bvh_file datasets/LAFAN1/walk2_subject3.bvh \
    --robot qmini \
    --save_path outputs/qmini_walk2.pkl

python scripts/bvh_to_robot.py \
    --bvh_file datasets/LAFAN1/walk3_subject5.bvh \
    --robot qmini \
    --save_path outputs/qmini_walk3.pkl
```

#### 跑步動作
```bash
# 慢跑
python scripts/bvh_to_robot.py \
    --bvh_file datasets/LAFAN1/run1_subject2.bvh \
    --robot qmini \
    --save_path outputs/qmini_run.pkl

# 衝刺
python scripts/bvh_to_robot.py \
    --bvh_file datasets/LAFAN1/sprint1_subject2.bvh \
    --robot qmini \
    --save_path outputs/qmini_sprint.pkl
```

#### 跳躍動作
```bash
python scripts/bvh_to_robot.py \
    --bvh_file datasets/LAFAN1/jumps1_subject1.bvh \
    --robot qmini \
    --save_path outputs/qmini_jump.pkl
```

#### 舞蹈動作 (僅腿部)
```bash
# Qmini 只有腿部，但可以嘗試腿部為主的舞蹈
python scripts/bvh_to_robot.py \
    --bvh_file datasets/LAFAN1/dance1_subject1.bvh \
    --robot qmini \
    --save_path outputs/qmini_dance.pkl
```

#### 障礙物穿越
```bash
python scripts/bvh_to_robot.py \
    --bvh_file datasets/LAFAN1/obstacles1_subject1.bvh \
    --robot qmini \
    --save_path outputs/qmini_obstacles.pkl
```

### 3. 可視化與錄影

#### 基本可視化
```bash
python scripts/vis_robot_motion.py \
    --robot qmini \
    --robot_motion_path outputs/qmini_walk.pkl
```

#### 錄製視頻
```bash
python scripts/vis_robot_motion.py \
    --robot qmini \
    --robot_motion_path outputs/qmini_walk.pkl \
    --record_video \
    --video_path videos/qmini_walk.mp4
```

#### 循環播放
```bash
python scripts/bvh_to_robot.py \
    --bvh_file datasets/LAFAN1/walk1_subject1.bvh \
    --robot qmini \
    --loop \
    --save_path outputs/qmini_walk_loop.pkl
```

### 4. 批量轉換多個動作

創建批量處理腳本 `batch_qmini.sh`：

```bash
#!/bin/bash

# 創建輸出目錄
mkdir -p outputs/qmini

# 走路動作系列
for file in datasets/LAFAN1/walk*.bvh; do
    basename=$(basename "$file" .bvh)
    python scripts/bvh_to_robot.py \
        --bvh_file "$file" \
        --robot qmini \
        --save_path "outputs/qmini/${basename}_qmini.pkl"
done

# 跑步動作系列
for file in datasets/LAFAN1/run*.bvh; do
    basename=$(basename "$file" .bvh)
    python scripts/bvh_to_robot.py \
        --bvh_file "$file" \
        --robot qmini \
        --save_path "outputs/qmini/${basename}_qmini.pkl"
done

# 跳躍動作系列
for file in datasets/LAFAN1/jumps*.bvh; do
    basename=$(basename "$file" .bvh)
    python scripts/bvh_to_robot.py \
        --bvh_file "$file" \
        --robot qmini \
        --save_path "outputs/qmini/${basename}_qmini.pkl"
done

echo "批量轉換完成！"
```

執行批量處理：
```bash
chmod +x batch_qmini.sh
./batch_qmini.sh
```

---

## 常見動作類型

### LAFAN1 數據集動作分類

| 動作類型 | 適合 G1 | 適合 Qmini | 文件範例 |
|---------|---------|-----------|---------|
| **走路** | ✅ 優秀 | ✅ 優秀 | `walk1_subject1.bvh` |
| **跑步** | ✅ 優秀 | ✅ 優秀 | `run1_subject2.bvh` |
| **跳躍** | ✅ 優秀 | ✅ 良好 | `jumps1_subject1.bvh` |
| **舞蹈** | ✅ 優秀 | ⚠️ 部分 | `dance1_subject1.bvh` |
| **打鬥** | ✅ 優秀 | ❌ 不建議 | `fight1_subject2.bvh` |
| **障礙物** | ✅ 優秀 | ✅ 良好 | `obstacles1_subject1.bvh` |
| **跌倒起身** | ✅ 良好 | ⚠️ 困難 | `fallAndGetUp1_subject1.bvh` |
| **衝刺** | ✅ 優秀 | ✅ 優秀 | `sprint1_subject2.bvh` |
| **地面動作** | ✅ 良好 | ❌ 不支援 | `ground1_subject1.bvh` |
| **瞄準** | ✅ 優秀 | ❌ 不支援 | `aiming1_subject1.bvh` |

**說明：**
- ✅ 優秀：完美支援，效果很好
- ✅ 良好：支援良好，可能需要微調
- ⚠️ 部分：僅部分支援（如 Qmini 舞蹈僅有腿部動作）
- ❌ 不建議/不支援：機器人結構限制，不建議使用

---

## 進階參數說明

### 轉換參數

#### `--motion_fps`
設置動作幀率（默認：30 FPS）
```bash
python scripts/bvh_to_robot.py \
    --bvh_file datasets/LAFAN1/walk1_subject1.bvh \
    --robot unitree_g1 \
    --motion_fps 60 \
    --save_path outputs/g1_walk_60fps.pkl
```

#### `--loop`
循環播放動作
```bash
python scripts/bvh_to_robot.py \
    --bvh_file datasets/LAFAN1/walk1_subject1.bvh \
    --robot unitree_g1 \
    --loop
```

#### `--rate_limit`
限制播放速率（實時播放）
```bash
python scripts/bvh_to_robot.py \
    --bvh_file datasets/LAFAN1/dance1_subject1.bvh \
    --robot unitree_g1 \
    --rate_limit
```

#### `--format`
指定 BVH 格式（lafan1 或 nokov）
```bash
python scripts/bvh_to_robot.py \
    --bvh_file path/to/nokov.bvh \
    --format nokov \
    --robot unitree_g1 \
    --save_path outputs/g1_nokov.pkl
```

### 可視化參數

#### `--record_video`
錄製視頻輸出
```bash
python scripts/vis_robot_motion.py \
    --robot unitree_g1 \
    --robot_motion_path outputs/g1_motion.pkl \
    --record_video \
    --video_path videos/demo.mp4
```

---

## 故障排除

### 1. 轉換時出現 "invalid choice: 'qmini'" 錯誤

**原因：** 機器人未添加到腳本的選項列表中

**解決方法：**
確認已修改 `scripts/bvh_to_robot.py` 或 `scripts/smplx_to_robot.py` 中的 `choices` 列表，添加對應機器人名稱。

### 2. 找不到 IK 配置文件錯誤

**錯誤信息：** `KeyError: 'qmini'` 或類似錯誤

**解決方法：**
確認以下文件存在：
- `general_motion_retargeting/ik_configs/smplx_to_qmini.json` (SMPL-X)
- `general_motion_retargeting/ik_configs/bvh_lafan1_to_qmini.json` (BVH)

並且在 `general_motion_retargeting/params.py` 中已正確配置映射。

### 3. Qmini 動作看起來不自然

**原因：** Qmini 只有腿部，無法執行需要手臂的動作

**建議動作類型：**
- ✅ 走路、跑步、衝刺
- ✅ 跳躍
- ✅ 簡單障礙物穿越
- ⚠️ 避免：打鬥、瞄準、需要手部的動作

### 4. G1 手部動作不正確

**解決方法：**
- 如果需要精確手部動作，使用 `unitree_g1_with_hands`
- 確保使用的數據格式支援手部（SMPL-X 或 FBX）

### 5. 視頻錄製失敗

**檢查項目：**
```bash
# 確保輸出目錄存在
mkdir -p videos

# 檢查 FFmpeg 是否安裝
ffmpeg -version

# 如果未安裝
sudo apt-get install ffmpeg
```

### 6. 內存不足錯誤

**解決方法：**
- 減少批量處理的文件數量
- 降低視頻錄製的分辨率
- 關閉其他程序釋放內存

### 7. MuJoCo 可視化窗口無法打開

**檢查項目：**
```bash
# 確認 MuJoCo 正確安裝
python -c "import mujoco; print(mujoco.__version__)"

# 確認顯示環境變量
echo $DISPLAY

# 如果使用遠程連接，啟用 X11 轉發
ssh -X user@host
```

---

## 快速參考表

### Unitree G1 常用指令

```bash
# BVH → G1 → 可視化
python scripts/bvh_to_robot.py --bvh_file datasets/LAFAN1/walk1_subject1.bvh --robot unitree_g1 --save_path outputs/g1.pkl
python scripts/vis_robot_motion.py --robot unitree_g1 --robot_motion_path outputs/g1.pkl

# SMPL-X → G1 → 錄影
python scripts/smplx_to_robot.py --smplx_file datasets/AMASS/xxx.npz --robot unitree_g1 --save_path outputs/g1.pkl
python scripts/vis_robot_motion.py --robot unitree_g1 --robot_motion_path outputs/g1.pkl --record_video --video_path videos/g1.mp4
```

### Qmini 常用指令

```bash
# BVH → Qmini → 可視化
python scripts/bvh_to_robot.py --bvh_file datasets/LAFAN1/walk1_subject1.bvh --robot qmini --save_path outputs/qmini.pkl
python scripts/vis_robot_motion.py --robot qmini --robot_motion_path outputs/qmini.pkl

# 循環播放
python scripts/bvh_to_robot.py --bvh_file datasets/LAFAN1/walk1_subject1.bvh --robot qmini --loop --save_path outputs/qmini_loop.pkl
```

---

## 相關文件

- **機器人模型文件：**
  - G1: `assets/unitree_g1/g1_mocap_29dof.xml`
  - G1 with Hands: `assets/unitree_g1/g1_mocap_29dof_with_hands.xml`
  - Qmini: `assets/Qmini/qmini.xml`

- **IK 配置文件：**
  - G1 SMPL-X: `general_motion_retargeting/ik_configs/smplx_to_g1.json`
  - G1 BVH: `general_motion_retargeting/ik_configs/bvh_lafan1_to_g1.json`
  - Qmini SMPL-X: `general_motion_retargeting/ik_configs/smplx_to_qmini.json`
  - Qmini BVH: `general_motion_retargeting/ik_configs/bvh_lafan1_to_qmini.json`

- **主要腳本：**
  - BVH 轉換: `scripts/bvh_to_robot.py`
  - SMPL-X 轉換: `scripts/smplx_to_robot.py`
  - 可視化: `scripts/vis_robot_motion.py`
  - 批量處理: `scripts/bvh_to_robot_dataset.py`, `scripts/smplx_to_robot_dataset.py`

---

## 更多資源

- **項目主頁：** [GMR GitHub Repository](https://github.com/YanjieZe/GMR)
- **技術論文：** [arXiv:2510.02252](https://arxiv.org/abs/2510.02252)
- **視頻教程：** [Bilibili](https://www.bilibili.com/video/BV1p1nazeEzC/)
- **相關項目：** [TWIST](https://github.com/YanjieZe/TWIST) - 基於 GMR 的全身遙操作系統

---

**最後更新：** 2025-11-05  
**維護者：** Solomon  
**版本：** v1.0
