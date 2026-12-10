# <div align="center"> WHU-Road3D </div>


<p align="center">
  <img src="./media/small-short-whu-road3d_gif.gif" width="85%">
  <figcaption align="center">Figure 1: Summary of WHU-Road3D.</figcaption>
</p>


## 📖 Introduction
**WHU-Road3D: A multimodal benchmark dataset towards fine-grained road surface mapping**

WHU-Road3D is a large-scale multimodal dataset for fine-grained road surface mapping. WHU-Road3D provides approximately 100 km of diverse Chinese highways and urban streets. It features a rich combination of MLS point clouds, associated panoramic images, vehicle trajectories, detailed vectorized annotations, and pointwise instance annotations for road surface elements. The dataset carefully annotates 15 distinct categories of road elements, including common markings like road boundaries, zebra crossings, lane dividers, stop lines, as well as 10 types of direction symbols. To our knowledge, WHU-Road3D stands as the first multimodal dataset for mapping such a comprehensive range of road surface elements, designed to facilitate cutting-edge research in instance segmentation, full-element extraction and mapping on road surfaces. 
Beyond these immediate applications, WHU-Road3D also provides a valuable source for hierarchical road topology reasoning, map updating, and street scene generation.

##  💿 Download
- Please fill out this [Data Request](https://docs.google.com/forms/d/e/1FAIpQLSdNxLERHPY1DxJAmggWMokqFHkshFz_kZl8ABAwe6m3XPFaFA/viewform) if you have access to google forms.

- If not, please fill out [this one](https://docs.qq.com/form/page/DQm9tenVmSmd0Vm1n) (alternative link for Chinese users).

- Or, [NODA](https://www.noda.ac.cn/datasharing/datasetDetails/6b03f815b6a9536aa43cf2fd)

Download links will be sent automatically after completing the application.

Main web page of our group : http://3s.whu.edu.cn/ybs/index.htm

## ✨ Dataset
### Overview
WHU-Road3D involves surveying MLS point clouds, panoramic images, associated vehicle trajectories, vectorized annotations, and point-wise instance annotations of road surface elements. WHU-Road3D intends to be the key supplementary dataset for road surface object extraction and mapping. It features diverse source data and scenario types,fine-grained vectorized and point-wise annotations. Specifically, the WHU-Road3D dataset covers typical highway and urban streets in China with 15 categories of road elements, including road boundaries, direction symbols, crosswalks, and lane dividers. Hopefully, WHU-Road3D will serve as a valuable baseline for the relevant research.

<div align="center">
    <table border="0" cellpadding="0" cellspacing="0">
        <!-- 第一行：放置图片 -->
        <tr>
            <td align="center">
                <img src="./media/Overview-District_SH.jpg" width="800">
            </td>
            <td align="center">
                <img src="./media/Overview-District_WH.jpg" width="800">
            </td>
            <td align="center">
                <img src="./media/Overview-District_CM.jpg" width="800">
            </td>
        </tr>
        <!-- 第二行：放置子标题 -->
        <tr>
            <td align="center">
                <p>(a) District-SH</p>
            </td>
            <td align="center">
                <p>(b) District-WH</p>
            </td>
            <td align="center">
                <p>(c) District-CM</p>
            </td>
        </tr>
    </table>
    <!-- 可选的全局大标题 -->
    <p>Figure 2: LoD2 road maps of three districts in WHU-Road3D. </p>
</div>


### File organization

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
                ├── 190309_maek_outline/
                └── 190309_mark_dota3d/
```

WH follows the same LiDAR and annotation layout as SH. CM uses the same LiDAR layout with session `190309`; its outline and extra-format directory names have the exact spellings `190309_maek_outline` and `extra-format`. The inspected CM directory contains LiDAR and annotations only.

**File inventory**

| District directory | Session prefixes | LAS segments | Shapefile layers | Panoramic JPGs | Perspective JPGs |
| --- | --- | ---: | ---: | ---: | ---: |
| `District_SH` | `181013`, `190122`, `190702`, `190712`, `190731` | 196 | 20 | 2102 | 12606 |
| `District_WH` | `210524` | 196 | 16 | 1976 | 11856 |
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
| `Annotation/road-segment/<session>_mark_outline/*.csv` | Headerless outline records with two integer identifier columns followed by XYZ coordinate triples.  |
| `Annotation/road-segment/<session>_mark_dota3d/*.txt` | DOTA-style 3D box records: four XYZ corners, a class-name token, and a trailing numeric flag. |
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

**Images and camera metadata**

Panoramas are stored in `PANO/` and perspective images in `perspective_imgs/`. Perspective filenames use the suffixes `f`, `l`, `b`, `r`, `u`, and `d`. Match image files to camera records using the exact `image_name` value plus the `.jpg` extension; image identifiers are local to each district.

| District | Panorama metadata file | Panorama records | Perspective metadata file | Perspective parent records |
| --- | --- | ---: | --- | ---: |
| SH | `panorama_cam_info.json` | 2102 | `perspectives_cam_info.json` | 2101 |
| WH | `pano_cam_info.json` | 1975 | `perspectives_cam_info.json` | 1974 |

Panorama records contain `image_name`, `gps_time`, `projection_model`, `camera_axes`, `angle_units`, `image_size`, `global2cam`, and `angles2img`. Their declared projection model is `equirectangular`, with image size `[8192, 4096]`. Perspective records contain `image_name`, `gps_time`, and a `views` dictionary; each view has its own `image_name`, `global2cam`, and `cam2img`.

The perspective JSON files provide `f`, `l`, `b`, and `r` view records; the `u` and `d` JPGs have no corresponding view entries. Some additional JPGs also lack camera records. In SH, perspective metadata references `00000000000000196_{f,l,b,r}.jpg`, whose files are absent from the inspected copy. Check both the metadata entry and the corresponding file when using camera-based projection.


### Data Collection
The WHU-Road3D dataset incorporates surveying MLS point clouds from the mobile measurement system, which is equipped with a long-range and precise laser scanner, a high-precision inertial measurement unit (IMU), an advanced global navigation satellite system (GNSS) receiver, and/or a high-resolution high dynamic range (HDR) panoramic camera. Sensors within the system are spatiotemporal synchronized. With the vehicle platform moving, the mobile measurement system collects LiDAR points and panoramic images and records self-pose simultaneously in the street. The collected data covers road boundaries, lane dividers, crosswalks, stop lines, and direction symbols on the ground.
\par
WHU-Road3D consists of LiDAR points on around 98 km of road covering urban streets and expressways in three different districts in China. Figure  2 presents a visual overview of LoD2 road maps of three districts in WHU-Road3D. The collected data exhibits variations in point density, semantic category distribution, and cityscapes among the three districts. 
Table 1 lists the statistics of each district in WHU-Road3D. The data collected in District A covers a road of around 35.153 km, passing through urban streets and a partial expressway. Ten kinds of direction symbols on the ground are gathered. The AS-900HL multi-platform LiDAR measurement system collected the data in District A. 
The data collected in District B covers the urban street with a length of 26.18 km by the HiScan-Z 3D laser mobile measurement system. 
In District C, the LiDAR points were collected by the CHCNAV AS-900HL system, covering a road with a length of 34.185 km.

<div align="center">
  <p>Table 1: WHU-Road3D statistics in each district.</p>
  <table>
    <thead>
      <tr>
        <th rowspan="3">District</th>
        <th rowspan="3">Road length<br>(km)</th>
        <th colspan="7">Annotation statistics</th>
        <th rowspan="3">Scenario</th>
      </tr>
      <tr>
        <th rowspan="2">Road boundary<br>(km)</th>
        <th colspan="2">Lane divider (km)</th>
        <th colspan="2">Crosswalk (count)</th>
        <th rowspan="2">Stop line<br>(count)</th>
        <th rowspan="2">Direction symbol<br>(count)</th>
      </tr>
      <tr>
        <th>Dashed</th>
        <th>Solid</th>
        <th>Outline</th>
        <th>Stripe</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <th scope="row">SH</th>
        <td>35.153</td>
        <td>51.407</td>
        <td>36.860</td>
        <td>30.156</td>
        <td>163</td>
        <td>2447</td>
        <td>168</td>
        <td>633</td>
        <td>Urban street + expressway</td>
      </tr>
      <tr>
        <th scope="row">WH</th>
        <td>26.180</td>
        <td>23.300</td>
        <td>22.797</td>
        <td>34.490</td>
        <td>88</td>
        <td>1195</td>
        <td>51</td>
        <td>438</td>
        <td>Urban street</td>
      </tr>
      <tr>
        <th scope="row">CM</th>
        <td>34.185</td>
        <td>32.782</td>
        <td>73.779</td>
        <td>47.178</td>
        <td>65</td>
        <td>1350</td>
        <td>71</td>
        <td>511</td>
        <td>Urban street</td>
      </tr>
    </tbody>
  </table>
</div>


The urban streets contain various road infrastructures and dynamic objects, such as poles, traffic signs, traffic lights, trees, bus stops, road intersections, road markings, vehicles, pedestrians, etc. The sizes and shapes of those infrastructures vary between categories and within each category. 
Besides, the interested road surface elements (road boundaries, lane dividers, and direction symbols) suffer significantly from the data incompleteness caused by vehicle occlusion. The busy urban roads usually contain more worn road markings. Figure 3 displays a typical urban street (panoramic image and MLS point clouds). However, the expressway suffers less from data incompleteness and worn road markings than the urban street. Generally, object extraction methods perform better in expressways than on urban streets.

<div align="center">
    <table border="0" cellpadding="0" cellspacing="0">
        <!-- 第一行：放置图片 -->
        <tr>
            <td align="center">
                <img src="./media/urban_road_scenario.jpg" width="800">
            </td>
            <td align="center">
                <img src="./media/urban_road_scenario_pano.jpg" width="800">
            </td>
        </tr>
        <!-- 第二行：放置子标题 -->
        <tr>
            <td align="center">
                <p>(a) MLS point clouds</p>
            </td>
            <td align="center">
                <p>(b) Panoramic image</p>
            </td>
        </tr>
    </table>
    <!-- 可选的全局大标题 -->
    <p>Figure 3: Typical urban street. </p>
</div>

### Annotations
The core component of WHU-Road3D is detailed 3D vectorized annotations of the road surface elements, comprising fifteen categories, including road boundaries, dashed lane dividers, solid lane dividers, crosswalks, stop lines, forward arrows, left turn arrows, right turn arrows, forward and left turn arrows, forward and right turn arrows, turn round arrows, forbidden symbols, rhombus, left and right turn arrows, and curve arrows. Table 2 displays the counts of direction symbols across three districts.

<div align="center">
  <p>Table 2: Statistics of directional symbols in WHU-Road3D.</p>
  <table>
    <thead>
      <tr>
        <th rowspan="2">Category</th>
        <th colspan="3">District</th>
      </tr>
      <tr>
        <th>SH</th>
        <th>WH</th>
        <th>CM</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <th scope="row">Forward arrow</th>
        <td>238</td>
        <td>263</td>
        <td>267</td>
      </tr>
      <tr>
        <th scope="row">Left arrow</th>
        <td>141</td>
        <td>48</td>
        <td>36</td>
      </tr>
      <tr>
        <th scope="row">Right arrow</th>
        <td>54</td>
        <td>20</td>
        <td>18</td>
      </tr>
      <tr>
        <th scope="row">Forward &amp; left arrow</th>
        <td>37</td>
        <td>39</td>
        <td>6</td>
      </tr>
      <tr>
        <th scope="row">Forward &amp; right arrow</th>
        <td>128</td>
        <td>62</td>
        <td>39</td>
      </tr>
      <tr>
        <th scope="row">Rhombus</th>
        <td>9</td>
        <td>6</td>
        <td>145</td>
      </tr>
      <tr>
        <th scope="row">Stop stripe</th>
        <td>168</td>
        <td>51</td>
        <td>71</td>
      </tr>
      <tr>
        <th scope="row">Zebra crossing stripe</th>
        <td>2447</td>
        <td>1195</td>
        <td>1350</td>
      </tr>
      <tr>
        <th scope="row">Round arrow</th>
        <td>10</td>
        <td>0</td>
        <td>0</td>
      </tr>
      <tr>
        <th scope="row">Forbidden symbol</th>
        <td>9</td>
        <td>0</td>
        <td>0</td>
      </tr>
      <tr>
        <th scope="row">Left &amp; right arrow</th>
        <td>1</td>
        <td>0</td>
        <td>0</td>
      </tr>
      <tr>
        <th scope="row">Curve arrow</th>
        <td>6</td>
        <td>0</td>
        <td>0</td>
      </tr>
    </tbody>
  </table>
</div>


**Road boundaries**, also called curbs (stones), are usually used to separate different road functional areas. For instance, typical road boundaries in urban scenarios are displayed in Figure \ref{fig: road boundary annotation}, which are usually artificial road infrastructures with fixed elevation differences to separate the drivable and non-drivable areas for vehicles. We annotate intersections between the vertical curb facade and the horizontal road surface as polylines according to its continuously stretching characteristics. Additionally, we accomplish the complete and continuous annotation in the data hole area.

**Lane dividers** outline the drivable lanes for vehicles, which support an orderly driving environment. It can be divided into dashed and solid lane dividers. Dashed lane dividers indicate the connection of the adjacent lanes, while solid lane dividers indicate the disconnection of the adjoining lanes. Specifically, the connection means the topological connection and permits changing lanes between adjacent lanes. Disconnection means the soft ban on changing lanes between adjacent lanes. Meanwhile, road boundaries usually have hard bans on changing lanes for vehicles.

**Crosswalks** are often found at intersections to assist pedestrians to safely cross the road, where pedestrians usually have priority over vehicular traffic. We annotate crosswalks whose appearances are black and white stripes (resembling a zebra). Specifically, we offer three annotation formats for crosswalks, including whole polygon patches, sets of stripes, and bunches of centerlines of stripes, as shown in Figure \ref{fig: crosswalk annotation}.

<p align="center">
  <img src="./media/crosswalk-annotations.png" width="60%">  
   <figcaption>Figure 4: Three types of crosswalk annotations.</figcaption> 
</p>


**Stop lines** are often found in front of crosswalks at intersections, which remind drivers to stop here until the passing signal is on. They are usually in the form of a slender white rectangle. To fit various mapping preferences, we offer annotation formats in polygon centerlines and stipes, similar to crosswalks annotation.

**Direction symbols** are countable arrows on road surfaces, which usually guide the incoming traffic rules. For instance, arrows on the road surface, such as left turn arrows, mean a left-turn permit from the current lane. And rhombuses indicate the coming crosswalks. In WHU-Road3D, we label 10 kinds of typical common symbols on road surfaces, including forward arrows, left-turn arrows, right-turn arrows, forward and left-turn arrows, forward and right-turn arrows, rhombuses, forbidden symbols, round turn arrows, left and right turn arrows, and curve arrows. 
In the WHU-Road3D dataset, direction symbols are annotated using two forms of vectorized representations: oriented bounding boxes and outline contours characterized by a predetermined number of vertices. For instance, seven ordered vertices define the forward arrow compactly. The 3D outlines are annotated for the 10 kinds of interested direction symbols, as shown in Fig. \ref{fig: road marking annotations}.

<p align="center">
  <img src="./media/10-Direction-symbols-annotation.png" width="70%">  
   <figcaption>Figure 5: Ten direction symbols’ annotations.</figcaption> 
</p>

## 📊 Benchmark
We analyze the characteristics of each kind of object. Road boundaries are far from road centerlines, distinguished by their height and textural difference from the surroundings. Lane dividers vary in visual patterns, including colors, widths, and continuities. Crosswalks, stop lines, and direction symbols are distinguished by their specific shapes and textures. Road boundaries and lane dividers can be represented as polylines with semantics. Direction symbols are represented by polygons with semantics.

We split WHU-Road3D into training and testing sets according to the scenario types and object categories. The training set comprises data from Districts A and C, while the testing set includes data from District B.

### Metrics
**Linear road markings**: Precision, Recall, F1-score, Frechet Distance
**Symbolic road markings**: Precision, Recall, F1-score, IoU

### Benchmark methods

**Linear road markings**: MapTR and WHU-Lane are selected as baselines.

**Symbolic road markings**: the modified Oriented R-CNN serves as baseline. 

The detailed experimental configurations and code for each method are available here.

- [ ] WHU-Lane:
- [ ] MapTR:
- [ ] Modified Oriented RCNN.

### Benchmark results
**Linear road markings**:

<p align="center">
  <img src="./media/baseline-results-linear-road-markings-wide.jpg" width="100%">  
   <figcaption align="center">Figure 6: Visualization results for linear road marking mapping. </figcaption> 
</p>

<p align="center">
<figcaption align="center">Table 3: Quantitative results for linear road marking mapping. </figcaption> 
  <img src="./media/Table-baseline-result-linear.png" width="100%">  
   
</p>


**Symbolic road markings**:
<p align="center">
  <img src="./media/baseline-results-symbolic-road-marking.jpg" width="60%">  
   <figcaption align="center">Figure 7: Visualization results for symbolic road marking mapping.  </figcaption> 
</p>

<p align="center">
   <figcaption align="center">Table 4: Quantitative results for symbolic road marking mapping.  </figcaption> 
  <img src="./media/Table-baseline-result-symbolic.png" width="100%">  
</p>

## ⭐ Citation

If you use WHU-Road3D, please cite the following paper:

```bibtex
@article{mi2026whu,
  title={WHU-Road3D: A dataset and benchmark towards fine-grained road surface mapping},
  author={Mi, Xiaoxin and Cao, Zhen and Liu, Chong and Li, Yuhao and Dong, Zhen and Yang, Bisheng and Jia, Yang and Xiong, Shengwu},
  journal={arXiv preprint arXiv:2611.25873},
  year={2026}
}
```

## 🤝 Related Works
  - [A Benchmark Approach and Dataset for Large-scale Lane Mapping from MLS Point Clouds](https://github.com/WHU-USI3DV/LaneMapping.git):
  - [MapTR: Structured Modeling and Learning for Online Vectorized HD Map Construction](https://github.com/hustvl/MapTR.git)
  - [OBB Detection](https://github.com/jbwang1997/OBBDetection.git)
  - [WHU-Railway3D: A Diverse Dataset and Benchmark for Railway Point Cloud Semantic Segmentation](https://github.com/WHU-USI3DV/WHU-Railway3D.git)

