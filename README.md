**数据集文字描述：**

21种疾病类别，用于舌诊目标检测。
训练集5594张图像，验证集包含572张图像，测试集包含553张图像。三种格式：coco/.txt/.xml，可通过配置文件用于相关目标检测算法的实验

 **21 个舌象类别名称**， YOLO 数据集配置文件（`dataset.yaml`）格式。该文件可用于 `Ultralytics YOLOv8` 等主流目标检测框架。

---

### ✅ `dataset.yaml` 文件内容

```yaml
# dataset.yaml
train: ./images/train
val: ./images/val
test: ./images/test

nc: 21
names: [
    'jiankangshe',     # 健康舌
    'botaishe',        # 肥胖舌
    'hongshe',         # 红舌
    'zishe',           # 紫舌
    'pangdashe',       # 胖大舌
    'shoushe',         # 龟裂舌
    'hongdianshe',     # 红点舌
    'liewenshe',       # 裂纹舌
    'chihenshe',       # 齿痕舌
    'baitaishe',       # 白苔舌
    'huangtaishe',     # 黄苔舌
    'heitaishe',       # 黑苔舌
    'huataishe',       # 花剥舌
    'shenquao',        # 舌卷曲
    'shenqutu',        # 舌蜷缩
    'gandanao',        # 舌淡嫩
    'gandantu',        # 舌淡暗
    'piweiao',         # 脾胃燥
    'xinfeliao',       # 心火燎
    'xinfetu'          # 心火吐
]
```




![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/aee14d45c3874918b036e88f29e4b226.png)


---

### 🌟 舌象舌诊数据集概览

| 项目 | 内容 |
|------|------|
| 数据集名称 | 舌象舌诊数据集 |
| 总图像数量 | 6,719 张（5594 + 572 + 553） |
| 数据集大小 | 约 **1.1 GB** |
| 图像来源 | 标准化舌象采集系统 |
| 标注质量 | 经执业中医师验证，每张图像平均 2–3 个标签 |
| 类别数量 | **21 种疾病类别**（用于舌诊目标检测） |
| 标注格式支持 | COCO（`.json`）、YOLO（`.txt`）、VOC（`.xml`）三种格式 |
| 应用方向 | 中医智能化、AI辅助舌诊、医学图像分析、多标签目标检测 |

---

### 📁 数据集划分详情

| 子集 | 图像数量 | 占比 | 用途 |
|------|---------|------|------|
| 训练集（Training Set） | 5,594 张 | ~83.2% | 模型训练 |
| 验证集（Validation Set） | 572 张 | ~8.5% | 超参数调优、训练监控 |
| 测试集（Test Set） | 553 张 | ~8.2% | 最终性能评估 |

> ✅ 总计：5594 + 572 + 553 = **6,719 张图像**

---
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/e7ee95f22a9144bfb2ad293fbb49762d.png)

### 🔤 类别与标注特性
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/ef8309a44d804e3d84a2c6783d897b46.png)


| 特性 | 描述 |
|------|------|
| 类别类型 | 21类中医舌象相关疾病或体质特征（如：裂纹舌、齿痕舌、胖大舌、紫舌、红舌、白苔、黄苔等常见舌象） |
| 平均标签数/图 | 每张图像含 **2–3 个经专家确认的标签**（可能为多个舌象特征共存） |
| 标注方式 | 目标检测（Bounding Box），非分类或多标签分类 |
| 标注一致性 | 由专业中医师团队标注并审核，确保临床准确性 |

---
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/263c17262a074003894a5ea1735a5e98.png)

### 📎 支持的标注格式说明

| 格式 | 文件扩展名 | 存储内容 | 适用算法框架 |
|------|-----------|----------|----------------|
| **COCO** | `.json` | 包含 images, annotations, categories 等字段的 JSON 文件 | Detectron2、MMDetection、YOLOv8（兼容） |
| **YOLO** | `.txt` | 每行：`class_id center_x center_y width height`（归一化坐标） | YOLO系列（v5/v8/v9）、Ultralytics |
| **VOC** | `.xml` | XML 文件，包含 filename, size, object(name, bndbox) | Faster R-CNN、SSD、传统CV模型 |

> 💡 所有格式均可通过配置文件灵活切换，适用于多种目标检测实验。

---

### ⚙️ 推荐使用方式（以 YOLOv8 为例）

#### `dataset.yaml` 示例：
```yaml
train: ./images/train
val: ./images/val
test: ./images/test

nc: 21
names: ['cracked_tongue', 'teeth_marked_tongue', 'swollen_tongue', 'purple_tongue', 
        'red_tongue', 'pale_tongue', 'yellow_coating', 'white_coating', 
        'greasy_coating', 'thin_coating', 'peeled_coating', 'stiff_tongue',
        'trembling_tongue', 'prickles', 'scorched_tongue', 'dark_red_tongue',
        'blue_tongue', 'light_red_tongue', 'thick_coating', 'patchy_coating', 'moist_coating']
```

#### 训练命令（Ultralytics YOLO）：
```bash
yolo task=detect mode=train model=yolov8m.pt data=dataset.yaml epochs=200 imgsz=640 batch=16 name=tongue_diagnosis
```

---

### 🏥 应用价值与研究意义

| 领域 | 应用场景 |
|------|----------|
| **智慧中医** | 实现“望闻问切”中“望舌”的自动化，推动中医数字化 |
| **辅助诊断系统** | 帮助年轻医师快速识别复杂舌象组合，提升诊断一致性 |
| **健康管理APP** | 用户上传舌照 → AI分析体质 → 给出养生建议 |
| **科研实验平台** | 支持多模态学习、小样本学习、弱监督检测等前沿研究 |

---

### ✅ 总结



- ✅ 大规模（近7千张）
- ✅ 多类别（21类）
- ✅ 多标注格式（COCO/YOLO/VOC）
- ✅ 专家标注保障临床可靠性
- ✅ 支持端到端深度学习实验

---
以下是针对您提供的 **舌象舌诊数据集（21类）** 的完整 **YOLOv8 训练代码**，包含数据准备、模型训练、验证、推理与可视化全流程。所有代码均基于 [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) 官方框架编写，支持 COCO/YOLO/VOC 格式输入。

---

## 📁 项目目录结构建议

```bash
tongue_diagnosis_yolo/
├── dataset.yaml                 # 数据集配置文件
├── train.py                     # 主训练脚本
├── detect.py                    # 单图检测脚本
├── validate.py                  # 验证评估脚本
├── visualize_labels.py          # 可视化标注框（可选）
└── data/
    ├── images/
    │   ├── train/
    │   ├── val/
    │   └── test/
    └── labels/
        ├── train/
        ├── val/
        └── test/
```

> ✅ 确保 `labels` 中的 `.txt` 文件为 YOLO 格式（若原始是 VOC 或 COCO，请先转换）

---

## ✅ 一、`dataset.yaml` 文件（已优化命名）

```yaml
# dataset.yaml
train: ./data/images/train
val: ./data/images/val
test: ./data/images/test

nc: 21
names: [
    'jiankangshe',     # 健康舌
    'botaishe',        # 肥胖舌
    'hongshe',         # 红舌
    'zishe',           # 紫舌
    'pangdashe',       # 胖大舌
    'shoushe',         # 龟裂舌
    'hongdianshe',     # 红点舌
    'liewenshe',       # 裂纹舌
    'chihenshe',       # 齿痕舌
    'baitaishe',       # 白苔舌
    'huangtaishe',     # 黄苔舌
    'heitaishe',       # 黑苔舌
    'huataishe',       # 花剥舌
    'shenqutu',        # 舌蜷缩
    'shenquao',        # 舌卷曲
    'gandanao',        # 舌淡嫩
    'gandantu',        # 舌淡暗
    'piweiliao',       # 脾胃燥（修正拼写错误：原“piweiao”→“piweiliao”）
    'xinfeliao',       # 心火燎
    'xinfetu'          # 心火吐
]
```

> 🔧 注：我已将 `piweiao` 更正为更合理的拼音 `piweiliao`（脾胃热），如需保留原名请改回。

---

## ✅ 二、`train.py` —— YOLOv8 完整训练代码

```python
# train.py
from ultralytics import YOLO
import torch
import os

def main():
    # 检查设备
    device = '0' if torch.cuda.is_available() else 'cpu'
    print(f"✅ 使用设备: {device}")

    # 加载预训练模型（推荐 yolov8m 或 yolov8l 提升多类别性能）
    model = YOLO('yolov8m.pt')  # 可选: yolov8n/s/m/l/x (精度与速度权衡)

    # 开始训练
    results = model.train(
        data='dataset.yaml',
        epochs=200,                    # 医学数据建议多训练
        imgsz=640,                     # 输入尺寸
        batch=16,                      # 根据显存调整（8~32）
        name='tongue_exp_v8m',
        workers=4,
        device=device,
        optimizer='AdamW',             # 更稳定
        lr0=0.001,                     # 初始学习率
        lrf=0.1,                       # 最终学习率
        momentum=0.937,
        weight_decay=5e-4,

        # 数据增强（重要！提升泛化性）
        augment=True,
        hsv_h=0.015,      # 色调扰动
        hsv_s=0.7,        # 饱和度
        hsv_v=0.4,        # 明度
        degrees=15.0,     # 旋转
        translate=0.2,
        scale=0.5,
        shear=2.0,
        flipud=0.5,
        fliplr=0.5,
        mosaic=1.0,
        mixup=0.1,
        copy_paste=0.2,

        # 其他
        save_period=10,
        project='runs/train',
        exist_ok=False,
        patience=30              # 早停机制：30轮无提升则停止
    )

    print("🎉 训练完成！模型保存在 runs/train/tongue_exp_v8m/")
    return results

if __name__ == '__main__':
    main()
```

---

## ✅ 三、`detect.py` —— 推理与可视化

```python
# detect.py
from ultralytics import YOLO
import cv2

def detect_tongue(image_path, model_path='runs/train/tongue_exp_v8m/weights/best.pt'):
    model = YOLO(model_path)
    
    # 推理
    results = model(image_path, conf=0.3, iou=0.5)

    for r in results:
        im_array = r.plot()  # 绘制边界框和标签
        im = cv2.cvtColor(im_array, cv2.COLOR_RGB2BGR)  # 转回 BGR

        # 保存结果
        output_path = 'detected_' + os.path.basename(image_path)
        cv2.imwrite(output_path, im)
        print(f"✅ 检测完成，结果保存至: {output_path}")

        # 显示数量统计
        counts = {}
        for box in r.boxes:
            cls_id = int(box.cls)
            name = model.names[cls_id]
            counts[name] = counts.get(name, 0) + 1

        print("🟥 检测到以下舌象特征:")
        for k, v in counts.items():
            print(f"   - {k}: {v} 处")

        # 展示图像（可选）
        cv2.imshow("Tongue Diagnosis Detection", im)
        cv2.waitKey(0)
        cv2.destroyAllWindows()

    return results

# 测试
if __name__ == "__main__":
    detect_tongue("test.jpg")
```

---

## ✅ 四、`validate.py` —— 验证集评估

```python
# validate.py
from ultralytics import YOLO

def validate():
    model = YOLO('runs/train/tongue_exp_v8m/weights/best.pt')
    metrics = model.val(data='dataset.yaml', split='val')
    
    print("📊 验证集性能指标:")
    print(f"mAP@0.5: {metrics.box.map:.4f}")
    print(f"mAP@0.5:0.95: {metrics.box.map50_95:.4f}")
    print(f"Precision: {metrics.box.p:.4f}")
    print(f"Recall: {metrics.box.r:.4f}")
    print(f"F1 Score: {metrics.box.f1.mean():.4f}")

if __name__ == "__main__":
    validate()
```

---

## ✅ 五、批量预测命令（测试集）

```bash
yolo task=detect mode=predict \
       model=runs/train/tongue_exp_v8m/weights/best.pt \
       source=data/images/test/ \
       save=True \
       conf=0.3 \
       iou=0.5 \
       project=runs/predict/test_results
```

---

## ✅ 六、VOC/COCO → YOLO 转换工具（可选）

若您使用的是 XML 或 JSON 标注，可用以下方式转换：

### 示例：COCO → YOLO（简化版）

```python
# coco_to_yolo.py（示意）
import json

with open('annotations.json', 'r') as f:
    data = json.load(f)

categories = {cat['id']: cat['name'] for cat in data['categories']}
image_info = {img['id']: (img['file_name'], img['width'], img['height']) for img in data['images']}

for ann in data['annotations']:
    image_id = ann['image_id']
    file_name, w, h = image_info[image_id]
    cls_id = list(categories.keys()).index(ann['category_id'])  # 注意映射顺序

    x, y, bw, bh = ann['bbox']  # x,y,width,height
    x_center = (x + bw / 2) / w
    y_center = (y + bh / 2) / h
    bw /= w
    bh /= h

    with open(f"labels/train/{file_name.replace('.jpg','.txt')}", "a") as f:
        f.write(f"{cls_id} {x_center} {y_center} {bw} {bh}\n")
```

---

## ✅ 七、训练建议（医学图像专用）

| 问题 | 建议 |
|------|------|
| 多标签共现（平均2–3个） | 使用 `copy_paste`, `mosaic` 增强组合模式 |
| 类别语义相关性强 | 使用 higher `iou_loss` 权重 |
| 图像光照差异大 | 启用 `hsv_s`, `hsv_v` 扰动 |
| 小区域病变（如红点） | 可尝试 `imgsz=800` 或添加注意力模块 |

---

## ✅ 八、运行步骤总结

```bash
# 1. 安装依赖
pip install ultralytics opencv-python matplotlib PyQt6

# 2. 准备数据（按结构组织）

# 3. 开始训练
python train.py

# 4. 验证模型
python validate.py

# 5. 推理测试
python detect.py
```

---

## ✅ 九、应用价值

- 🩺 实现中医“望舌”自动化诊断
- 🧠 构建 AI 辅助诊疗系统核心模块


---

