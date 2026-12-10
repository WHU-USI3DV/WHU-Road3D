# WHU-Road3D：面向精细路表制图的数据集与基准

## 数据集概述

WHU-Road3D 是面向精细路表制图的多模态数据集，覆盖中国三个分区的城市道路和高速公路路段。数据包括移动激光扫描（MLS）点云、全景影像、车辆轨迹、道路要素矢量标注和逐点实例标注。

数据集包含 15 个道路表面要素语义类别，涵盖道路边界、虚线与实线车道分隔线、人行横道、停止线，以及 10 类方向符号。数据可用于道路要素实例分割、提取与制图研究，也可用于道路拓扑推理、地图更新和街景生成等任务。

**关键词：** 移动激光扫描；LiDAR；全景影像；路表制图；道路标线；矢量标注；实例分割；自动驾驶。

## 数据内容

| 数据组成 | 说明 |
| --- | --- |
| MLS 点云 | 道路表面及周边街景的三维激光扫描观测数据。 |
| 全景影像 | 与 MLS 采集过程关联的街景影像。 |
| 车辆轨迹 | 数据采集过程中记录的车辆位姿观测数据。 |
| 矢量标注 | 道路要素的几何表示，包括折线、多边形、有向包围框和外轮廓。 |
| 逐点实例标注 | 与道路表面点对应的实例级标注。 |

## 文件组织结构

解压后的数据按分区存放于 `WHU-Road3D/data/`。下列目录树中，`<session>` 表示采集批次前缀，`<segment>` 表示不含扩展名的完整道路分段文件名，`<view>` 表示影像视图后缀。

```text
WHU-Road3D/
└── data/
    ├── District_SH/
    │   ├── LiDAR/
    │   │   ├── <session>_las/<segment>.las
    │   │   ├── <session>_traj/<segment>.txt
    │   │   └── <session>_traj_merged_xyzt.txt
    │   ├── Annotation/
    │   │   ├── region-wide_shp/
    │   │   │   ├── polylines/
    │   │   │   ├── polygons/
    │   │   │   └── extra_format/
    │   │   └── road-segment/
    │   │       ├── <session>_hdmap/<segment>.json
    │   │       ├── <session>_mark_outline/<segment>.csv
    │   │       └── <session>_mark_dota3d/<segment>.txt
    │   ├── PANO/<image_name>.jpg
    │   ├── perspective_imgs/<image_name>_<view>.jpg
    │   ├── panorama_cam_info.json
    │   └── perspectives_cam_info.json
    ├── District_WH/
    │   ├── LiDAR/
    │   ├── Annotation/
    │   ├── PANO/
    │   ├── perspective_imgs/
    │   ├── pano_cam_info.json
    │   └── perspectives_cam_info.json
    └── District_CM/
        ├── LiDAR/
        └── Annotation/
            ├── region-wide_shp/
            │   ├── polylines/
            │   ├── polygons/
            │   └── extra-format/
            └── road-segment/
                ├── 190309_hdmap/
                ├── 190309_mark_outline/
                └── 190309_mark_dota3d/
```

WH 的 LiDAR 与标注目录结构与 SH 相同。当前 CM 数据目录仅包含 LiDAR 和标注数据。

**文件数量**

| 分区目录 | 采集批次前缀 | LAS 分段数 | Shapefile 图层数 | 全景 JPG 数量 | 透视 JPG 数量 |
| --- | --- | ---: | ---: | ---: | ---: |
| `District_SH` | `181013`, `190122`, `190702`, `190712`, `190731` | 196 | 20 | 2101 | 12606 |
| `District_WH` | `210524` | 196 | 16 | 1974 | 11844 |
| `District_CM` | `190309` | 157 | 15 | 0 | 0 |
| 合计 | 7 个采集批次 | 549 | 51 | 4078 | 24462 |

当前数据副本共包含 31,462 个文件，未压缩总大小约为 242.84 GB。549 个 LAS 分段均各有一份对应的轨迹 TXT，以及 JSON、CSV、DOTA 风格 TXT 三种格式的逐分段标注文件。上述数量统计包含空标注文件，表示文件数量；标注对象的去重数量需另行统计。Shapefile 图层数量不包含其配套文件。

**文件格式与分段对应关系**

| 路径或文件名模式 | 内容说明 |
| --- | --- |
| `LiDAR/<session>_las/*.las` | LAS 格式的道路分段点云。 |
| `LiDAR/<session>_traj/*.txt` | 逐分段轨迹，无表头，使用逗号分隔，字段顺序为 `x,y,z,t`。 |
| `LiDAR/<session>_traj_merged_xyzt.txt` | 同一采集批次的合并轨迹，采用相同的四列格式。 |
| `Annotation/road-segment/<session>_hdmap/*.json` | 矢量地图对象列表，包含 `semantic`、`instance`、`seq`、`seq_len`、`init_vertex` 和 `end_vertex` 字段；`seq` 存储 XYZ 坐标三元组序列。 |
| `Annotation/road-segment/<session>_mark_outline/*.csv` | 以无表头 CSV 存储的 COCO 风格道路标线标注，包含 polygon 外轮廓点或 polyline 中心线点，前两列为 `semantic_id` 和 `instance_id`。 |
| `Annotation/road-segment/<session>_mark_dota3d/*.txt` | DOTA 风格的三维包围框记录，依次包含四个 XYZ 角点、类别名称和末尾的数值标志。 |
| `Annotation/region-wide_shp/` | 分区级矢量图层，按 `polylines`、`polygons` 和 `extra_format` 分类，CM 使用 `extra-format`。每个 `.shp` 应与同名 `.shx` 和 `.dbf` 一同保留；部分图层还附有 `.prj` 和 `.cpg`。 |

折线图层名称包括 `road_edge`、`dashed_lane`、`solid_lane` 和 `stop_line`；多边形图层名称包括 `arr_*`、`rhombus` 和 `zebra_bar`。附加表示包括 `stop_polygon`、`zebra_line` 和 `zebra_contour`。各分区包含的具体图层有所不同。

在同一分区和采集批次内，使用完整的分段文件名主干关联点云、轨迹及三种标注。以下文件对应 SH 的同一个道路分段：

```text
data/District_SH/LiDAR/181013_las/181013_030701-11-19-11-670.las
data/District_SH/LiDAR/181013_traj/181013_030701-11-19-11-670.txt
data/District_SH/Annotation/road-segment/181013_hdmap/181013_030701-11-19-11-670.json
data/District_SH/Annotation/road-segment/181013_mark_outline/181013_030701-11-19-11-670.csv
data/District_SH/Annotation/road-segment/181013_mark_dota3d/181013_030701-11-19-11-670.txt
```

**面状与线状要素标注**

`<session>_mark_outline` 目录包含以无表头 CSV 存储的 COCO 风格道路标线矢量标注。面状对象（`polygon`）使用外轮廓点表示，线状对象（`polyline`）使用中心线点表示。每行字段顺序如下：

```text
semantic_id,instance_id,x1,y1,z1,...,xN,yN,zN
```

第一个整数为语义 ID，第二个整数为实例 ID，其余数值为按顺序排列的 XYZ 坐标三元组，用于描述对象的多边形外轮廓或折线中心线。

**语义 ID 对照表**

下表列出数据集 549 个轮廓 CSV 文件中实际出现的 17 个语义 ID。英文语义、枚举名及导出标签保留原文，便于与代码和数据对照。

| 语义 ID | 中文语义 | 英文语义 | 枚举常量 | 导出标签 |
| ---: | --- | --- | --- | --- |
| 2 | 直行箭头 | Forward arrow | `ARROW_STRAIGHT` | `Arr_str` |
| 3 | 左转箭头 | Left arrow | `ARROW_LEFT` | `Arr_l` |
| 4 | 右转箭头 | Right arrow | `ARROW_RIGHT` | `Arr_r` |
| 5 | 直行或左转箭头 | Forward and left arrow | `ARROW_STRAIGHT_LEFT` | `Arr_s_l` |
| 6 | 直行或右转箭头 | Forward and right arrow | `ARROW_STRAIGHT_RIGHT` | `Arr_s_r` |
| 7 | 掉头箭头 | Round arrow | `ARROW_ROUND_F` | `Arr_round` |
| 8 | 禁止标志 | Forbidden symbol | `FORBIDDEN` | `Forbidden` |
| 9 | 掉头箭头 | Round arrow | `ARROW_ROUND` | `Arr_round` |
| 10 | 菱形标志 | Rhombus | `RHOMBUS_HALLOW` | `Diamond` |
| 11 | 弯曲箭头 | Curve arrow | `ARROW_CURVE` | `Arr_curve` |
| 12 | 左转或右转箭头 | Left and right arrow | `ARROW_DOUBLE` | `Arr_double` |
| 13 | 实线车道分隔线 | Solid lane divider | `LANE_WHITE_SOLID_15` | `Solid_lane` |
| 19 | 虚线车道分隔线 | Dashed lane divider | `LANE_WHITE_DASH_204015` | `Dashed_lane` |
| 23 | 人行横道 | Zebra crossing | `ZEBRA_CROSSING` | `Zebra_crossing` |
| 24 | 停止线 | Stop line | `LANE_STOP` | `Stop_lane` |
| 29 | 道路边界 | Road boundary | `ROAD_EDGE_REGULAR` | `Road_edge` |
| 30 | 道路隔离 | Road isolation | `ROAD_ISOLATION` | `Road_isolation` |

ID 7 和 ID 9 是不同的枚举项，但导出标签均为 `Arr_round`。ID 30 表示道路隔离，对应矢量图层中的语义名称 `road_split`。

**影像与相机元数据**

全景影像存放于 `PANO/`，透视影像存放于 `perspective_imgs/`。透视影像文件名使用 `f`、`l`、`b`、`r`、`u` 和 `d` 后缀。使用相机记录中完整的 `image_name` 值加 `.jpg` 扩展名匹配影像；影像编号的作用范围为各自分区。

| 分区 | 全景相机元数据文件 | 全景记录数 | 透视相机元数据文件 | 透视父记录数 |
| --- | --- | ---: | --- | ---: |
| SH | `panorama_cam_info.json` | 2102 | `perspectives_cam_info.json` | 2101 |
| WH | `pano_cam_info.json` | 1975 | `perspectives_cam_info.json` | 1974 |

全景记录包含 `image_name`、`gps_time`、`projection_model`、`camera_axes`、`angle_units`、`image_size`、`global2cam` 和 `angles2img`。记录声明的投影模型为 `equirectangular`，影像尺寸为 `[8192, 4096]`。透视记录包含 `image_name`、`gps_time` 和 `views` 字典；每个视图分别具有自己的 `image_name`、`global2cam` 和 `cam2img`。

透视 JSON 文件提供 `f`、`l`、`b` 和 `r` 视图记录；`u`、`d` 方向的 JPG 没有对应的视图条目。

## 数据采集与空间覆盖

数据由车载移动测量系统采集，系统集成激光扫描仪、惯性测量单元（IMU）、全球导航卫星系统（GNSS）接收机和高分辨率全景相机。车辆沿道路行驶过程中，各传感器保持空间与时间同步。

三个分区使用的采集系统如下：

| 采集说明中的分区标识 | 移动测量系统 | 道路环境 |
| --- | --- | --- |
| SH | AS-900HL 多平台 LiDAR 测量系统 | 城市道路和高速公路路段 |
| WH | HiScan-Z 三维激光移动测量系统 | 城市道路 |
| CM | CHCNAV AS-900HL 系统 | 城市道路 |

表 1 列出了各分区的道路里程和标注统计。表中道路长度合计为 **95.518 km**。长度单位为千米，其余项为数量统计。

**表 1. WHU-Road3D 各分区数据统计。**

| 分区 | 道路长度（km） | 道路边界（km） | 虚线车道分隔线（km） | 实线车道分隔线（km） | 人行横道外轮廓（个） | 人行横道条带（个） | 停止线（个） | 方向符号（个） | 场景 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| SH | 35.153 | 51.407 | 36.860 | 30.156 | 163 | 2447 | 168 | 633 | 城市道路与高速公路 |
| WH | 26.180 | 23.300 | 22.797 | 34.490 | 88 | 1195 | 51 | 438 | 城市道路 |
| CM | 34.185 | 32.782 | 73.779 | 47.178 | 65 | 1350 | 71 | 511 | 城市道路 |



## 标注类别与几何表示

15 个语义类别按道路要素划分为五组：

| 道路要素组 | 类别数 | 类别与标注表示 |
| --- | ---: | --- |
| 道路边界 | 1 | 使用带语义标签的折线表示，沿路缘石垂直面与水平路面的交线进行标注，并对数据缺失区域中的边界进行补全。 |
| 车道分隔线 | 2 | 包括虚线与实线，使用带语义标签的折线表示。 |
| 人行横道 | 1 | 提供整体多边形、单个条带及条带中心线三种表示。 |
| 停止线 | 1 | 提供中心线与条带表示。 |
| 方向符号 | 10 | 使用有向包围框及三维外轮廓表示，不同类别采用相应数量的轮廓顶点，例如直行箭头的外轮廓使用七个顶点。 |

10 类方向符号分别为直行箭头、左转箭头、右转箭头、直行或左转箭头、直行或右转箭头、菱形标志、掉头箭头、禁止标志、左转或右转箭头和弯曲箭头。

表 2 保留了原始统计中的类别及数量。除 10 类方向符号外，该表还包含停止线条带和斑马线条带；这两类条带单独统计。

**表 2. 各分区方向符号、停止线条带与斑马线条带数量。**

| 类别 | SH | WH | CM |
| --- | ---: | ---: | ---: |
| 直行箭头 | 238 | 263 | 267 |
| 左转箭头 | 141 | 48 | 36 |
| 右转箭头 | 54 | 20 | 18 |
| 直行或左转箭头 | 37 | 39 | 6 |
| 直行或右转箭头 | 128 | 62 | 39 |
| 菱形标志 | 9 | 6 | 145 |
| 停止线条带 | 168 | 51 | 71 |
| 斑马线条带 | 2447 | 1195 | 1350 |
| 掉头箭头 | 10 | 0 | 0 |
| 禁止标志 | 9 | 0 | 0 |
| 左转或右转箭头 | 1 | 0 | 0 |
| 弯曲箭头 | 6 | 0 | 0 |

## 数据预处理代码

数据预处理代码请访问 [WHU-Road3D 代码仓库](https://github.com/WHU-USI3DV/WHU-Road3D.git)。

## 基准评测方案

基准采用 **SH 和 CM 分区作为训练集**，**WH 分区作为测试集**。实际应用该划分时，应使用发布数据中已确认的分区标识。

| 任务 | 目标表示 | 评测指标 | 基线方法 |
| --- | --- | --- | --- |
| 线状道路标线制图 | 使用带语义标签的折线表示道路边界与车道分隔线 | 精确率、召回率、F1 分数、Fréchet 距离 | WHU-Lane 和 MapTR |
| 面状道路标线制图 | 使用带语义标签的多边形表示人行横道、停止线和方向符号 | 精确率、召回率、F1 分数、交并比（IoU） | 修改后的 Oriented R-CNN |

实现细节、评测阈值及基准结果可视化请参阅相关项目资源。

## 数据特点与使用说明

三个分区在点密度、语义类别分布和街景复杂度方面存在差异。除已标注的道路表面要素外，观测数据还包含道路基础设施、植被、车辆和行人。

车辆及其他物体遮挡会造成路表点云观测不完整，繁忙城市道路上的标线还可能存在磨损。部分道路边界标注对观测缺失区域进行了补全，因此标注的边界线段可能经过缺少直接路表观测点的区域。

## 数据获取

数据继续通过项目申请表获取。填写以下任一表单后，可获得下载链接：

- [Google Forms 数据申请表](https://docs.google.com/forms/d/e/1FAIpQLSdNxLERHPY1DxJAmggWMokqFHkshFz_kZl8ABAwe6m3XPFaFA/viewform)。
- [备用数据申请表](https://docs.qq.com/form/page/DQm9tenVmSmd0Vm1n)。

如有数据获取相关问题，请参阅下文的项目仓库及课题组网站。

## 引用、许可与联系方式

使用 WHU-Road3D 时，请引用以下论文及实际使用版本的数据集记录。数据集引用信息应包含作者、发布年份、标题、版本、存储库及数据集 DOI。

```bibtex
@article{mi2026whu,
  title={WHU-Road3D: A dataset and benchmark towards fine-grained road surface mapping},
  author={Mi, Xiaoxin and Cao, Zhen and Liu, Chong and Li, Yuhao and Dong, Zhen and Yang, Bisheng and Jia, Yang and Xiong, Shengwu},
  journal={arXiv preprint arXiv:2611.25873},
  year={2026}
}
```

项目及数据获取相关信息可参阅 [WHU-Road3D 项目仓库](https://github.com/WHU-USI3DV/WHU-Road3D) 和 [课题组网站](http://3s.whu.edu.cn/ybs/index.htm)。

## 相关资源

- [WHU-Road3D 项目仓库](https://github.com/WHU-USI3DV/WHU-Road3D)。
- [LaneMapping：面向 MLS 点云大范围车道制图的基准方法与数据集](https://github.com/WHU-USI3DV/LaneMapping.git)。
- [MapTR](https://github.com/hustvl/MapTR.git)。
- [OBBDetection](https://github.com/jbwang1997/OBBDetection.git)。
- [WHU-Railway3D](https://github.com/WHU-USI3DV/WHU-Railway3D.git)。

## 其他信息


| 项目 | 需要补充或确认的信息 |
| --- | --- |
| 作者| 米晓新、曹臻、刘翀、李雨昊、董震、杨必胜、贾洋、熊盛武 |
| 单位 | 武汉理工大学、武汉大学 |
| 版本标识 | V1.0 |
| 许可与访问条件 | CC BY-NC-SA 4.0 |
| 联系方式 | 米晓新(xiaoxin.mi@whut.edu.cn) |


