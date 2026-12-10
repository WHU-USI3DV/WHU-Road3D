# WHU-Road3D: A dataset and benchmark towards fine-grained road surface mapping

## Dataset overview

WHU-Road3D is a multimodal dataset for fine-grained road surface mapping across three districts in China. It covers urban streets and expressway sections and combines mobile laser scanning (MLS) point clouds, panoramic images, vehicle trajectories, vectorized road-element annotations, and pointwise instance annotations.

The dataset contains 15 semantic categories of road surface elements, including road boundaries, dashed and solid lane dividers, crosswalks, stop lines, and ten types of direction symbols. It supports research on road-element instance segmentation, extraction, and mapping, with additional applications in road topology reasoning, map updating, and street scene generation.

**Keywords:** mobile laser scanning; LiDAR; panoramic imagery; road surface mapping; road markings; vectorized annotations; instance segmentation; autonomous driving.

## Data contents

| Component | Description |
| --- | --- |
| MLS point clouds | Three-dimensional laser scanning observations of road surfaces and surrounding streetscapes. |
| Panoramic images | Street-scene imagery associated with the MLS surveys. |
| Vehicle trajectories | Vehicle pose observations recorded during data collection. |
| Vectorized annotations | Geometric representations of road elements, including polylines, polygons, oriented bounding boxes, and outline contours. |
| Pointwise instance annotations | Instance-level annotations associated with individual road surface points. |

## File organization

The extracted dataset is organized under `WHU-Road3D/data/` by district. In the tree below, `<session>` is a session prefix, `<segment>` is a complete road-segment filename stem, and `<view>` is an image-view suffix.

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

WH follows the same LiDAR and annotation layout as SH. The inspected CM directory contains LiDAR and annotations only.

**File inventory**

| District directory | Session prefixes | LAS segments | Shapefile layers | Panoramic JPGs | Perspective JPGs |
| --- | --- | ---: | ---: | ---: | ---: |
| `District_SH` | `181013`, `190122`, `190702`, `190712`, `190731` | 196 | 20 | 2101 | 12606 |
| `District_WH` | `210524` | 196 | 16 | 1974 | 11844 |
| `District_CM` | `190309` | 157 | 15 | 0 | 0 |
| Total | 7 sessions | 549 | 51 | 4078 | 24462 |

The inspected data tree contains 31,462 files totaling approximately 242.84 GB before compression. Each of the 549 LAS segments has a trajectory TXT and one annotation file in each of the JSON, CSV, and DOTA-style TXT formats. Counts refer to files, including empty annotation files, rather than unique annotated objects. Shapefile layer counts exclude their companion files.

**File formats and segment matching**

| Location or filename pattern | Contents |
| --- | --- |
| `LiDAR/<session>_las/*.las` | Road-segment point clouds in LAS format. |
| `LiDAR/<session>_traj/*.txt` | Per-segment trajectories: headerless, comma-separated `x,y,z,t` rows. |
| `LiDAR/<session>_traj_merged_xyzt.txt` | A merged trajectory file for the session, with the same four-column layout. |
| `Annotation/road-segment/<session>_hdmap/*.json` | Lists of vector-map objects with `semantic`, `instance`, `seq`, `seq_len`, `init_vertex`, and `end_vertex` fields. `seq` stores XYZ coordinate triples. |
| `Annotation/road-segment/<session>_mark_outline/*.csv` | COCO-style road-marking annotations stored as headerless CSV: polygon outer-contour points or polyline centerline points, preceded by `semantic_id` and `instance_id`. |
| `Annotation/road-segment/<session>_mark_dota3d/*.txt` | DOTA-style oriented rectangles in 3D coordinates: four XYZ corners, a class-name token, and a difficulty placeholder fixed to `0` by the 3D exporter. |
| `Annotation/region-wide_shp/` | District-wide vector layers grouped into `polylines`, `polygons`, and `extra_format` (`extra-format` in CM). Keep each `.shp` with its matching `.shx` and `.dbf`; `.prj` and `.cpg` accompany some layers. |

Layer names include `road_edge`, `dashed_lane`, `solid_lane`, and `stop_line` for polylines, and `arr_*`, `rhombus`, and `zebra_bar` for polygons. Additional representations include `stop_polygon`, `zebra_line`, and `zebra_contour`. Available layers vary by district.

Match a point cloud, its trajectory, and its three annotation files using the full segment filename stem within the same district and session. For example, the following files belong to one SH segment:

```text
data/District_SH/LiDAR/181013_las/181013_030701-11-19-11-670.las
data/District_SH/LiDAR/181013_traj/181013_030701-11-19-11-670.txt
data/District_SH/Annotation/road-segment/181013_hdmap/181013_030701-11-19-11-670.json
data/District_SH/Annotation/road-segment/181013_mark_outline/181013_030701-11-19-11-670.csv
data/District_SH/Annotation/road-segment/181013_mark_dota3d/181013_030701-11-19-11-670.txt
```

**Pointwise LAS labels**

The preprocessing exporter stores semantic IDs in LAS `Classification` and instance codes in `UserData`. Its unlabeled-point convention is semantic ID `0` (`OTHERS`) and instance code `0`.

`UserData` corresponds to local Instance IDs. 

**Polygon and polyline annotations**

The `<session>_mark_outline` directories contain COCO-style road-marking vector annotations stored as headerless CSV. Areal objects (`polygon`) are represented by outer-contour points; linear objects (`polyline`) are represented by centerline points. Each row has the following field order:

```text
semantic_id,instance_id,x1,y1,z1,...,xN,yN,zN
```

The first integer is the semantic ID and the second is the instance ID. The remaining values are ordered XYZ coordinate triples describing the object's polygon boundary or polyline centerline.

**Semantic ID lookup**

The table below lists the 17 semantic IDs observed across the dataset.

| Semantic ID | English semantic | Enum constant | Exported label |
| ---: | --- | --- | --- |
| 2 | Forward arrow | `ARROW_STRAIGHT` | `Arr_str` |
| 3 | Left arrow | `ARROW_LEFT` | `Arr_l` |
| 4 | Right arrow | `ARROW_RIGHT` | `Arr_r` |
| 5 | Forward and left arrow | `ARROW_STRAIGHT_LEFT` | `Arr_s_l` |
| 6 | Forward and right arrow | `ARROW_STRAIGHT_RIGHT` | `Arr_s_r` |
| 7 | Round arrow | `ARROW_ROUND_F` | `Arr_round` |
| 8 | Forbidden symbol | `FORBIDDEN` | `Forbidden` |
| 9 | Round arrow | `ARROW_ROUND` | `Arr_round` |
| 10 | Rhombus | `RHOMBUS_HALLOW` | `Diamond` |
| 11 | Curve arrow | `ARROW_CURVE` | `Arr_curve` |
| 12 | Left and right arrow | `ARROW_DOUBLE` | `Arr_double` |
| 13 | Solid lane divider | `LANE_WHITE_SOLID_15` | `Solid_lane` |
| 19 | Dashed lane divider | `LANE_WHITE_DASH_204015` | `Dashed_lane` |
| 23 | Zebra crossing | `ZEBRA_CROSSING` | `Zebra_crossing` |
| 24 | Stop line | `LANE_STOP` | `Stop_lane` |
| 29 | Road boundary | `ROAD_EDGE_REGULAR` | `Road_edge` |
| 30 | Road isolation | `ROAD_ISOLATION` | `Road_isolation` |

IDs 7 and 9 are distinct enum entries with the same exported label `Arr_round`. ID 30 represents road isolation and corresponds to the vector-layer semantic name `road_split`. 


**Images and camera metadata**

Panoramas are stored in `PANO/` and perspective images in `perspective_imgs/`. Perspective filenames use the suffixes `f`, `l`, `b`, `r`, `u`, and `d`. Match image files to camera records using the exact `image_name` value plus the `.jpg` extension; image identifiers are local to each district.

| District | Panorama metadata file | Panorama records | Perspective metadata file | Perspective parent records |
| --- | --- | ---: | --- | ---: |
| SH | `panorama_cam_info.json` | 2102 | `perspectives_cam_info.json` | 2101 |
| WH | `pano_cam_info.json` | 1975 | `perspectives_cam_info.json` | 1974 |

Panorama records contain `image_name`, `gps_time`, `projection_model`, `camera_axes`, `angle_units`, `image_size`, `global2cam`, and `angles2img`. Their declared projection model is `equirectangular`, with image size `[8192, 4096]`. Perspective records contain `image_name`, `gps_time`, and a `views` dictionary; each view has its own `image_name`, `global2cam`, and `cam2img`.

The camera matrices use homogeneous row vectors. For a point in the coordinate frame associated with the camera JSON, the transform is:

```text
p_camera = [x, y, z, 1] @ global2cam
```

For panorama projection, `angles2img` acts on `[azimuth/(2*pi), polar/pi, 1]`; the declared camera-axis convention is `x_forward_y_left_z_up`.

The perspective JSON files provide `f`, `l`, `b`, and `r` view records; the `u` and `d` JPGs have no corresponding view entries. 


## Data acquisition and spatial coverage

The data were collected using vehicle-mounted mobile measurement systems combining a laser scanner, an inertial measurement unit (IMU), a global navigation satellite system (GNSS) receiver, and a high-resolution panoramic camera. The sensors were synchronized in space and time while the vehicle moved along the surveyed roads.

The collection systems reported for the three districts were:

| District label in the collection description | Mobile measurement system | Surveyed road environment |
| --- | --- | --- |
| SH | AS-900HL multi-platform LiDAR measurement system | Urban streets and expressway sections |
| WH | HiScan-Z 3D laser mobile measurement system | Urban streets |
| CM | CHCNAV AS-900HL system | Urban streets |

Table 1 gives the district-level road lengths and annotation statistics. The listed road lengths sum to **95.518 km**. Lengths are expressed in kilometers; other quantities are counts.

**Table 1. WHU-Road3D statistics in each district.**

| District | Road length (km) | Road boundary (km) | Lane divider: dashed (km) | Lane divider: solid (km) | Crosswalk: outline (count) | Crosswalk: stripe (count) | Stop line (count) | Direction symbol (count) | Scenario |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| SH | 35.153 | 51.407 | 36.860 | 30.156 | 163 | 2447 | 168 | 633 | Urban street + expressway |
| WH | 26.180 | 23.300 | 22.797 | 34.490 | 88 | 1195 | 51 | 438 | Urban street |
| CM | 34.185 | 32.782 | 73.779 | 47.178 | 65 | 1350 | 71 | 511 | Urban street |



## Annotation categories and representations

The 15 semantic categories are organized into five road-element groups:

| Road-element group | Number of categories | Categories and annotation representations |
| --- | ---: | --- |
| Road boundaries | 1 | Road boundaries are represented as polylines with semantic labels. Annotations follow intersections between vertical curb faces and horizontal road surfaces and include completed segments across data gaps. |
| Lane dividers | 2 | Dashed and solid lane dividers are represented as polylines with semantic labels. |
| Crosswalks | 1 | Crosswalks are represented as whole polygon patches, individual stripes, and stripe centerlines. |
| Stop lines | 1 | Stop lines are represented using centerline and stripe annotations. |
| Direction symbols | 10 | Symbols are represented by oriented bounding boxes and three-dimensional outline contours with a category-specific number of vertices. For example, a forward-arrow outline uses seven vertices. |

The ten direction-symbol categories are forward arrow, left arrow, right arrow, forward and left arrow, forward and right arrow, rhombus, round arrow, forbidden symbol, left and right arrow, and curve arrow.

Table 2 preserves the category names and counts from the dataset statistics. It includes stop stripes and zebra-crossing stripes in addition to the ten direction-symbol categories. These two stripe rows are separate from the ten-category direction-symbol group.

**Table 2. Counts of direction symbols, stop stripes, and zebra-crossing stripes by district.**

| Category | SH | WH | CM |
| --- | ---: | ---: | ---: |
| Forward arrow | 238 | 263 | 267 |
| Left arrow | 141 | 48 | 36 |
| Right arrow | 54 | 20 | 18 |
| Forward & left arrow | 37 | 39 | 6 |
| Forward & right arrow | 128 | 62 | 39 |
| Rhombus | 9 | 6 | 145 |
| Stop stripe | 168 | 51 | 71 |
| Zebra crossing stripe | 2447 | 1195 | 1350 |
| Round arrow | 10 | 0 | 0 |
| Forbidden symbol | 9 | 0 | 0 |
| Left & right arrow | 1 | 0 | 0 |
| Curve arrow | 6 | 0 | 0 |



## Data preprocessing code

For the data preprocessing code, visit the [WHU-Road3D repository](https://github.com/WHU-USI3DV/WHU-Road3D.git).

## Benchmark protocol

The source benchmark protocol uses **Districts SH and CM for training** and **District WH for testing**. The correspondence between these historical labels and the released directory names remains to be specified.

| Task | Target representation | Reported evaluation metrics | Baseline methods |
| --- | --- | --- | --- |
| Linear road marking mapping | Road boundaries and lane dividers as semantic polylines | Precision, recall, F1-score, and Fréchet distance | WHU-Lane and MapTR |
| Symbolic road marking mapping | Crosswalks, stop lines, and direction symbols as semantic polygons | Precision, recall, F1-score, and intersection over union (IoU) | Modified Oriented R-CNN |

Consult the associated project resources for implementation details, evaluation thresholds, and benchmark result visualizations.

## Data characteristics and interpretation

The three districts differ in point density, semantic category distribution, and street-scene complexity. Observations include road infrastructure, vegetation, vehicles, and pedestrians in addition to the annotated road surface elements.

Vehicles and other objects can occlude the road surface, leaving incomplete point-cloud observations. Road markings may also be worn, particularly on busy urban streets. Because some road-boundary annotations are completed across observation gaps, an annotated boundary segment may extend through an area without directly observed road-surface points.

## Data access

Data access is provided through the project's application forms. Complete either of the following forms to receive download links:

- [Google Forms data request](https://docs.google.com/forms/d/e/1FAIpQLSdNxLERHPY1DxJAmggWMokqFHkshFz_kZl8ABAwe6m3XPFaFA/viewform).
- [Alternative data request form](https://docs.qq.com/form/page/DQm9tenVmSmd0Vm1n).

For data-access inquiries, refer to the project repository and research group website listed below.

## Citation, license, and contact

When using WHU-Road3D, please cite the following paper and the dataset record for the version used. The dataset citation should identify the creators, publication year, title, version, repository, and dataset DOI. Record the dataset DOI and the paper identifier separately.

```bibtex
@article{mi2026whu,
  title={WHU-Road3D: A dataset and benchmark towards fine-grained road surface mapping},
  author={Mi, Xiaoxin and Cao, Zhen and Liu, Chong and Li, Yuhao and Dong, Zhen and Yang, Bisheng and Jia, Yang and Xiong, Shengwu},
  journal={arXiv preprint arXiv:2611.25873},
  year={2026}
}
```

For project information and data-access inquiries, use the [WHU-Road3D project repository](https://github.com/WHU-USI3DV/WHU-Road3D) and the [research group website](http://3s.whu.edu.cn/ybs/index.htm).

## Related resources

- [WHU-Road3D project repository](https://github.com/WHU-USI3DV/WHU-Road3D).
- [LaneMapping: A Benchmark Approach and Dataset for Large-scale Lane Mapping from MLS Point Clouds](https://github.com/WHU-USI3DV/LaneMapping.git).
- [MapTR](https://github.com/hustvl/MapTR.git).
- [OBBDetection](https://github.com/jbwang1997/OBBDetection.git).
- [WHU-Railway3D](https://github.com/WHU-USI3DV/WHU-Railway3D.git).

## Release information

| Item |information |
| --- | --- | 
| Creators | Xiaoxin Mi, Zhen Cao, Chong Liu, Yuhao Li, Zhen Dong, Bisheng Yang, Yang Jia, Shengwu Xiong | 
 affiliations | Wuhan University of Technology, Wuhan University |
| Release identification | V1.0|
| License and access conditions | CC BY-NC-SA 4.0 |
| Contact | Xiaoxin Mi (xiaoxin.mi@whut.edu.cn) |
