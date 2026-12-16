# Star Arm 102 规格与硬件资源

[← 首页](../README.zh.md)　|　<sub>[English](README.md) / **简体中文**</sub>

**目录：**

- [🔧 产品规格](#product-specifications)
- [🔢 关节与舵机 ID 对照](../docs/specifications.zh.md#joint-ids-and-names)
- [🛠️ DIY 装配](../docs/diy-assembly/)
- [📂 目录结构](#directory-structure)

**按型号查看详情：**

<table width="100%">
<tr>
<td width="33%" align="center" valign="top">
<a href="102-ld/"><img src="images/102-ld-model-preview.png" alt="Star Arm 102-LD 产品图" width="100%"><br><strong>Star Arm 102-LD</strong></a>
<br><sub>示教主臂</sub>
</td>
<td width="33%" align="center" valign="top">
<a href="102-hd/"><img src="images/102-hd-model-preview-mirrored.png" alt="Star Arm 102-HD 产品图" width="100%"><br><strong>Star Arm 102-HD</strong></a>
<br><sub>姿态保持主臂</sub>
</td>
<td width="33%" align="center" valign="top">
<a href="102-fl/"><img src="images/102-fl-model-preview.png" alt="Star Arm 102-FL 产品图" width="100%"><br><strong>Star Arm 102-FL</strong></a>
<br><sub>执行从臂 · 摄像头选配</sub>
</td>
</tr>
</table>

配件文件：**[摄像头模组](camera-module/)** · **[柔性夹爪](flexible-gripper/)**。BOM：[摄像头模组（选配）](102-fl/README.zh.md#camera-module-bom) · [柔性夹爪](102-fl/README.zh.md#flexible-gripper-bom)。

<a id="product-specifications"></a>

## 产品规格

| 规格 | Star Arm 102-LD | Star Arm 102-HD | Star Arm 102-FL |
| --- | --- | --- | --- |
| 产品类型 | 示教主臂（Leader Arm） | 姿态保持主臂（Leader Arm） | 执行从臂（Follower Arm） |
| 电源规格 | 12 V / 3 A | 12 V / 5 A | 12 V / 10 A |
| 臂展 | 420mm | 420mm | 420mm |
| 自由度 | 6+1 | 6+1 | 6+1 |
| 负载 | — | — | 500g（建议在 70% 臂展处使用） |
| 重复定位精度／编码器 | 12-bit 磁编码器 | 12-bit 磁编码器 | 2mm |
| 关节运动范围 | 关节 1: ±110°<br>关节 2: 0°–180°<br>关节 3: 0°–270°<br>关节 4: ±90°<br>关节 5: ±65°<br>关节 6: ±150°<br>手柄: 0°–90° | 关节 1: ±110°<br>关节 2: 0°–180°<br>关节 3: 0°–270°<br>关节 4: ±90°<br>关节 5: ±65°<br>关节 6: ±150°<br>手柄: 0°–90° | 关节 1: ±110°<br>关节 2: 0°–180°<br>关节 3: 0°–270°<br>关节 4: ±90°<br>关节 5: ±65°<br>关节 6: ±150°<br>夹爪: 0°–90° |
| 舵机配置 | RA8-U01H-M × 4<br>RA8-U02H-M × 1<br>RA8-U03H-M × 2 | RP8-U45H-M × 4<br>RP8-U45H-M-C029 × 1<br>RP8-U45H-M-C028 × 2 | RA8-U35H-M × 3<br>RX8-U48H-M × 2<br>RA8-U27H-M-C005 × 1<br>RA8-U35H-M-C047 × 1 |
| 本机重量 | 764g | 934g | 865g |
| 通信方式 | UART / UC-01 | UART / UC-01 | UART / UC-01 |
| 工作温度 | 0–40°C | 0–40°C | 0–40°C |

表中的关节 1–6（J1–J6）对应舵机 ID 0–5，手柄／夹爪对应 ID 6；HD 按钮板使用 ID 7。 [关节与舵机 ID 对照](../docs/specifications.zh.md#joint-ids-and-names)。

<a id="directory-structure"></a>

## 目录结构

三个型号的目录结构一致：整机 STEP 装配模型直接放在 step/；3mf/ 用于提供 3D 打印文件。[102-FL 的 3MF 文件](102-fl/3mf/)与 [102-LD 的 3MF 文件](102-ld/3mf/)已提供，HD 文件待提供。下方展开 LD 的目录，各型号的 README 内含对应 BOM。

配件目录提供 STEP 模型、图纸，以及[柔性夹爪 3MF 打印文件](flexible-gripper/3mf/)和[摄像头模组 3MF 打印文件](camera-module/3mf/)。柔性夹爪和摄像头模组的 BOM 集中在 102-FL 页面。

```text
hardware/
├── README.md
├── README.zh.md
├── 102-ld/
│   ├── README.md
│   ├── README.zh.md
│   ├── step/
│   │   └── star-arm-102-ld-assembly-export-2026-11-01.step
│   ├── 3mf/
│   ├── drawings/
│   └── urdf/
│       ├── downloads/
│       │   └── star-arm-102-ld-hd-urdf-2026-10-21.zip
│       └── stararm102-ld-hd-description/
├── 102-hd/
├── 102-fl/
├── camera-module/
│   ├── step/
│   ├── 3mf/
│   └── drawings/
└── flexible-gripper/
    ├── step/
    ├── 3mf/
    └── drawings/
```

`step/` 存放 CAD 装配模型；装配、PID 设置与零位校准集中在 [DIY 装配指南](../docs/diy-assembly/README.zh.md)。各型号的 ROS 1 源码与完整 ZIP：[LD](102-ld/urdf/)、[HD](102-hd/urdf/)、[FL](102-fl/urdf/)。LD 与 HD 包含相同模型。

## 许可

硬件许可仍待明确，见 [许可范围](../LICENSE.md)。复制或重命名文件不授予新的许可。
