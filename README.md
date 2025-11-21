# Overview of 3D Point Cloud Data for Prefectures Across Japan

## Summary

This is 3D point cloud data created through airborne laser surveys for each prefecture across Japan.  
As of 2025, the dataset includes data for the following prefectures:

- **Tokyo**
- **Yamanashi**
- **Yamagata**
- **Saitama**

## License

[Creative Commons Attribution 4.0 International  (CC-BY 4.0)](https://creativecommons.org/licenses/by/4.0/)

## Data

### About

This dataset consists of 3D point cloud data obtained through airborne laser surveying conducted for each prefecture across Japan.  
The characteristics of the data for each prefecture are as follows:

- **Tokyo**  
  This is high-density 3D point cloud data with a density of 16 points per square meter or higher, acquired through:

  - airborne laser surveying over land areas, and  
  - airborne laser bathymetry and narrow multibeam sonar along the coastal areas of the island regions,

  and then integrated into a single dataset.

- **Yamanashi**  
  This dataset consists of point cloud data acquired via airborne laser surveying conducted by:

  - Yamanashi Prefecture,  
  - the Ministry of Land, Infrastructure, Transport and Tourism (MLIT) Kanto Regional Development Bureau Fujikawa Sabo Office, and  
  - the Tokyo Metropolitan Government,

  as well as point cloud data collected through a mobile mapping system (MMS) by Yamanashi Prefecture.

- **Yamagata**  
  This dataset comprises integrated 3D point cloud data obtained through unmanned laser scanning (ULS) and a mobile mapping system (MMS), enabling unified use of the combined data.

- **Saitama**  
  3D point cloud data was acquired using:

  - airborne laser surveying,  
  - a vehicle-mounted mobile mapping system (MMS),  
  - UAV drone surveying, and  
  - narrow multibeam sonar.

  These datasets were integrated to construct a detailed 3D terrain model of the target area.

  - Airborne laser surveying was conducted in FY2024.  
  - MMS surveying was conducted in FY2021-FY2023.  
  - UAV drone surveying and narrow multibeam sonar surveying were conducted in FY2022-FY2023.

### Coordinate System

| Prefecture | Plane Rectangular CS Zone                 | EPSG Code                         |
|------------|-------------------------------------------|-----------------------------------|
| Tokyo      | JGD2011 / Japan Plane Rectangular CS IX   | [EPSG:6677](https://epsg.io/6677) |
| Yamanashi  | JGD2011 / Japan Plane Rectangular CS VIII | [EPSG:6676](https://epsg.io/6676) |
| Yamagata   | JGD2011 / Japan Plane Rectangular CS X    | [EPSG:6678](https://epsg.io/6678) |
| Saitama    | JGD2011 / Japan Plane Rectangular CS IX   | [EPSG:6677](https://epsg.io/6677) |

The Japanese Geodetic System Rectangular Plane Coordinate System is essential for local and regional mapping and surveying in Japan. Its division into zones, combined with the use of the Gauss-Krüger projection, ensures high accuracy in representing geographic positions.

Japan is divided into 19 zones, each with its own local coordinate system. Each zone has a different origin (reference point) from which positions are measured.

In this system, coordinates are expressed as an east-west (x-coordinate) and north-south (y-coordinate) distance from the origin of each zone. This allows for precise identification of locations on a map.

#### References

* [わかりやすい平面直角座標系（国土交通省国土地理院）](https://www.gsi.go.jp/sokuchikijun/jpc.html)
* [State Plane Coordinate System (National Geodetic Survey)](https://geodesy.noaa.gov/SPCS/)

---

### Grid System

The National Basic Map Grid system is used to divide and identify sections of Japan's National Basic Maps. It's based on the Japan Plane Rectangular Coordinate System, using distances (in meters) from the origin point to define grid sections. It differs from the standard regional mesh system, which uses latitude and longitude for division.

The grid system has five levels of map information: 50000, 5000, 2500, 1000, and 500. Each level has a specific naming convention for its grid sections. The grid code for each map section provides information about its location within the coordinate system.

#### References

- [国土基本図図郭とは｜図郭コードの読み方](https://club.informatix.co.jp/?p=1293)
- [United States National Grid (Federal Geographic Data Committee)](https://www.fgdc.gov/usng/)
- [Using the National Grid (Ordnance Survey)](https://www.ordnancesurvey.co.uk/documents/resources/guide-to-nationalgrid.pdf)

### Format

[LAS](https://www.ogc.org/standard/las/) is a standard file format for point cloud data. The distributed files are compressed in zip or 7z format.

#### References

- [LAS Specification 1.4 - R15 (ASPRS)](https://www.asprs.org/wp-content/uploads/2019/07/LAS_1_4_r15.pdf)

### Data acquisition area

The acquisition of point cloud data was conducted over multiple years, with each year targeting different areas.

| Prefecture | FY          | Area                                    |
| ---------- | ----------- | --------------------------------------- |
| Tokyo      | 2023        | Tama Region and Island Areas            |
|            | 2024        | Tokyo's 23 Wards                        |
| Yamanash   | 2024        | the entire prefecture                   |
| Yamagata   | 2022 - 2024 | the entire prefecture                   |
| Saitama    | 2021 - 2023 | road areas within the prefecture        |
|            | 2022 - 2023 | river areas within the prefecture       |
|            | 2024        | mountainous areas within the prefecture |

### Data Types

| Type                 | Format     | Description                                                        |
| -------------------- | ---------- | ------------------------------------------------------------------ |
| Original / Ground    | LAS        | Point cloud data obtained by lasar profiling                       |
| Grid                 | TXT / TIFF | Elevation data at regular intervals created based on ground data   |
| Contour              | DXF        | Contour data automatically generated from grid data                |
| Ortho / ShadedRelief / RedRelief | TIFF      | Orthophoto, Shaded-relief-image and Red-relief-image data derived from aerial photographs and converted into orthographic projection |
| Road                 | LAS        | Point cloud data obtained by mobile mapping systems (MMS).         |
| River                | LAS        | Point cloud data obtained by UAV drones and narrow multibeam sonar |
| Sabo                 | LAS        | Point cloud data obtained by laser profiling                       |


### Files

The point cloud data is divided into a large number of files correspondings to each grid of the National Basic Map Grid system, at the level of map information 500. The name of each file contains the grid code. However, data such as roads, rivers and mountainous may be divided using their own specialized grid systems.

The datasets are available at `s3://japan-pointcloud` bucket.

#### Case 1. Grid Code

The object key consists of prefecture, year (with sequence number), acquisition method, data type, data format, zone number and grid codes.

| Key          | Description |
|--------------|-------------|
| PREF         | Prefecture in Japan |
| YEAR         | Year of data acquisition |
| SEQUENCE     | Sequence number within the same acquisition year |
| METHOD       | LP / MMS / ULS |
| TYPE         | Ground / Grid / Ortho / Contour |
| FORMAT       | LAS / DXF / TIFF |
| ZONE         | '08' : Yamanashi Prefecture<br> '09' : Tokyo Metropolis and Saitama Prefecture<br>'10' : Yamagata Prefecture |
| GRID_CODE_50000 | Grid code of Map Information Level 50000 |
| GRID_CODE_5000  | Grid code of Map Information Level 5000 |

s3://japan-pointcloud/**PREF**/**YEAR**/**SEQUENCE**/**METHOD**/**TYPE**/**FORMAT**/**ZONE**/**GRID_CODE_50000**/**GRID_CODE_5000**/**FILENAME**

#### Case 2. Road Areas

The object key consists of prefecture, year (with sequence number), acquisition method, data type, data format and route id.

| Key          | Description                                      |
|--------------|--------------------------------------------------|
| PREF         | Prefecture in Japan                              |
| YEAR         | Year of data acquisition                         |
| SEQUENCE     | Sequence number within the same acquisition year |
| METHOD       | MMS                                              |
| TYPE         | Road                                             |
| FORMAT       | LAS                                              |
| ROOT         | Route ID (e.g., r001, r002, ...)                 |

s3://japan-pointcloud/**PREF**/**YEAR**/**SEQUENCE**/**METHOD**/**TYPE**/**FORMAT**/**ROUTE**/**FILENAME**

#### Case 3. River Areas

The object key consists of prefecture, year (with sequence number), acquisition method, data type, data format and river name.

| Key          | Description |
|--------------|-------------|
| PREF         | Prefecture in Japan |
| YEAR         | Year of data acquisition |
| SEQUENCE     | Sequence number within the same acquisition year |
| METHOD       | UAV |
| TYPE         | River |
| FORMAT       | LAS |
| RIVERNAME    | River name (e.g., akiyamagawa, tatsuigawa, ...) |

s3://japan-pointcloud/**PREF**/**YEAR**/**SEQUENCE**/**METHOD**/**TYPE**/**FORMAT**/**RIVERNAME**/**FILENAME**

#### Case 4. Mountainous Area

The object key consists of prefecture, year (with sequence number), acquisition method, data type, data format and area name.

| Key          | Description |
|--------------|-------------|
| PREF         | Prefecture in Japan |
| YEAR         | Year of data acquisition |
| SEQUENCE     | Sequence number within the same acquisition year |
| METHOD       | LP |
| TYPE         | Sabo |
| FORMAT       | LAS |
| AREANAME     | area name (e.g., chichibu, kumagaya, ...) |

s3://japan-pointcloud/**PREF**/**YEAR**/**SEQUENCE**/**METHOD**/**TYPE**/**FORMAT**/**AREANAME**/**FILENAME**

***

