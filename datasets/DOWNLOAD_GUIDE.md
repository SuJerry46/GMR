# 数据下载指南

## 1. SMPL-X 身体模型（必需）

### 下载步骤：

1. **访问 SMPL-X 官网**：https://smpl-x.is.tue.mpg.de/

2. **注册账户**：
   - 点击 "Register" 
   - 填写表格（需要机构邮箱）
   - 同意使用条款

3. **下载模型文件**：
   登录后下载以下文件：
   - `SMPLX_NEUTRAL.pkl`
   - `SMPLX_FEMALE.pkl`
   - `SMPLX_MALE.pkl`

4. **放置文件**：
   将下载的文件放到此目录：
   ```
   assets/body_models/smplx/
   ├── SMPLX_NEUTRAL.pkl
   ├── SMPLX_FEMALE.pkl
   └── SMPLX_MALE.pkl
   ```

---

## 2. AMASS 运动数据集（推荐）

### 下载步骤：

1. **访问 AMASS 官网**：https://amass.is.tue.mpg.de/

2. **注册并登录**

3. **下载数据集**：
   - 下载 **SMPL-X** 格式数据（不要下载 SMPL+H）
   - 推荐下载的子数据集：
     - CMU (Carnegie Mellon University)
     - BMLmovi
     - ACCAD
     - BMLhandball
     - DanceDB
     
4. **存放位置**：
   可以放在任意文件夹，例如：
   ```
   ~/datasets/AMASS/
   ├── CMU/
   ├── BMLmovi/
   └── ...
   ```

---

## 3. LAFAN1 BVH 数据（舞蹈动作）

### 下载步骤：

1. **访问 GitHub**：https://github.com/ubisoft/ubisoft-laforge-animation-dataset

2. **下载文件**：
   直接下载 [lafan1.zip](https://github.com/ubisoft/ubisoft-laforge-animation-dataset/blob/master/lafan1/lafan1.zip)

3. **解压**：
   ```bash
   mkdir -p ~/datasets/LAFAN1
   unzip lafan1.zip -d ~/datasets/LAFAN1
   ```

---

## 4. OMOMO 数据集（可选）

### 下载步骤：

1. **访问 Google Drive**：
   https://drive.google.com/file/d/1tZVqLB7II0whI-Qjz-z-AU3ponSEyAmm/view?usp=sharing

2. **下载并处理**：
   ```bash
   # 下载后运行转换脚本
   python scripts/convert_omomo_to_smplx.py --input <omomo_data_path> --output <output_path>
   ```

---

## 快速验证

下载完成后，验证文件结构：

```bash
# 检查 SMPL-X 模型
ls -lh assets/body_models/smplx/

# 应该看到：
# SMPLX_NEUTRAL.pkl
# SMPLX_FEMALE.pkl
# SMPLX_MALE.pkl
```

---

## 下载状态检查

运行以下命令检查是否已下载必需文件：

```bash
python -c "
import os
smplx_dir = 'assets/body_models/smplx'
required_files = ['SMPLX_NEUTRAL.pkl', 'SMPLX_FEMALE.pkl', 'SMPLX_MALE.pkl']
for f in required_files:
    path = os.path.join(smplx_dir, f)
    status = '✓' if os.path.exists(path) else '✗'
    print(f'{status} {f}')
"
```

---

## 注意事项

1. **SMPL-X 模型是必需的**，没有这些文件无法运行
2. **运动数据集是可选的**，用于测试和训练
3. 所有数据集都需要注册并同意使用条款
4. 下载可能需要较长时间，建议使用稳定网络
5. AMASS 数据集很大（约 40GB+），可以只下载部分子数据集
