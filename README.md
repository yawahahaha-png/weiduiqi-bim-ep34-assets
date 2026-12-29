# 未对齐BIM 第 34 期｜深基坑内支撑拆除施工模拟（Opus 动画制作精简素材包）

本仓库仅包含第 34 期 9:16 竖版三维工程 MG 动画制作所需的**全部必要精简资产**（共 29 个文件，约 41.9 MB，单文件均小于 9 MB，无原始 `.skp`/`.max` 重型源文件）。

## 目录结构

```text
├── 01_分镜与文案/
│   ├── 第34期_视频分镜脚本_v1_浅色等轴测工程图解版.md   # 16幕逐帧蓝图、0-5秒留存、气口留白与附录
│   ├── 第34期_口播稿_v1.md                                # 1466字自然口播稿
│   └── 第34期_深基坑内支撑拆除施工模拟_参考资料汇编.md    # 规范依据（GB 55003/JGJ 120/GB 50497/GB 6722）
├── 02_配音与字幕/
│   ├── 第34期_原配音_v1_温柔学姐_1.15x.mp3               # 实测 05:34 无水印原配音（保留原件不删词不变速）
│   └── 第34期_原配音_v1_校对版.srt                        # 132条字级时间戳校对定稿，末时刻 00:05:33,960
├── 03_视觉与参考图/
│   ├── 第34期_视觉风格参考图_浅色等轴测工程图解.jpg      # 本期锁定视觉基准
│   ├── 账号头像原图.png                                   # 品牌原头像（按比例嵌入，禁止重绘变形）
│   ├── 14_深基坑换撑传力带示意图_1.jpg                    # 换撑传力带剖面构造参考
│   ├── 10_绳锯静力切割内支撑_1.png                        # 绳锯梁顶实拍比例参考
│   └── 17_内支撑拆除施工现场_2.jpg                        # 支撑梁分段切断实景参考
├── 04_音乐/
│   └── mixkit-deep-urban-623.mp3                          # 本期必备 BGM 实体文件（8.81 MB）
└── 05_3D模型_glb/
    ├── all_models_preview.png                             # 15件GLB总览预览图
    ├── glb_manifest.json                                  # 几何包围盒、面数、朝向与元数据清单
    ├── convert_report.md                                  # 转换说明与可动子节点运动轴说明
    └── *.glb (15件)                                       # 全部已通过 Three.js GLTFLoader 校验
```

## 关键可动 3D 节点速查
- `wire_saw_stand.glb`：`FeedCarriage.position.y`、`DriveWheel/StorageWheel/GuidePulley_01~04.rotation.z`
- `hydraulic_jack.glb`：`Plunger.position.y`（沿局部 +Y 伸出）
- `hydraulic_pump.glb`：`GaugeNeedle.rotation.z`（指针轴心在表盘中心）
- `excavator_rigged.glb`：`Boom → Stick → Bucket`（局部 Z 轴驱动）
