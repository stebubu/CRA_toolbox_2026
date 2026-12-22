# Podravje - City Ptuj

### Region 10 - Innovation Lab City Ptuj: Flood Mitigation

### Introduction and Objectives of the Climate Risk Assessment

#### Regional context.

The [Podravje Region](https://en.wikipedia.org/wiki/Podravje_Statistical_Region), located in northeastern Slovenia, covers a diverse mix of urban, rural, and riverine landscapes, with key urban centres such as [Maribor](https://en.wikipedia.org/wiki/Maribor) (the country’s second largest city) and Ptuj (one of Slovenia’s oldest towns). The region is dominated by the [Drava River](https://en.wikipedia.org/wiki/Drava) basin and its tributaries, with fertile agricultural lowlands and a dense network of settlements. This geographic setting, coupled with changing climatic patterns, exposes the area to multiple climate-related hazards. Riverine and pluvial flooding and urban heatwaves are identified as priority risks in this tutorial. Drought and biodiversity loss also affect the region but are not addressed in detail in this first release.

![](../../.gitbook/assets/podravje-city-ptuj_image1.png)

Figure 1: Slovenia - Podravje Region (Atlas voda – DRSV; GURS; GEOZS; SAZU; ARSO, 2025)

#### Scope of the tutorial.

This tutorial describes a replicable Climate Risk Assessment (CRA) workflow for the two main hazards — floods (both fluvial and pluvial) and urban heatwaves — in the Podravje Innovation Lab. The approach does not require coding and relies on a combination of national datasets, proprietary and open-source tools, and publicly available European datasets to ensure transferability to other regions. The workflow supports integration of Nature-Based Solutions (NbS) and Blue-Green Infrastructure (BGI) into local and regional adaptation strategies, enabling assessment under current and projected climate scenarios.

**Disclaimer**

This tutorial is intended as a general workflow example and does not replace software-specific documentation (e.g., GIS, hydrological, hydraulic, or urban climate modelling tools user/technical manuals). Users should already be familiar with the relevant geospatial data formats, data pre-processing techniques, and modelling concepts applicable to their hazard of interest (e.g., floods, UHIs, droughts, etc.), as well as with the specific input/output requirements and run functionalities of the modelling software before attempting to replicate this workflow

#### CRA objectives.

The Podravje CRA aims to:

**Understand vulnerabilities** — Identify communities, ecosystems, and infrastructure most exposed to floods and heatwaves.

**Characterize hazards** — Analyze current and future climate conditions using observed data, climate projections, and socio-economic scenarios.

**Assess impacts** — Quantify exposure and potential consequences across key sectors such as agriculture, infrastructure, water resources, health, and biodiversity.

**Prioritize adaptation measures** — Identify where NbS and BGI can deliver the highest resilience gains and co-benefits.

**Support planning and policy** — Provide evidence for land-use planning, emergency preparedness, and regional development strategies.

**Enable monitoring** — Define baseline indicators and monitoring frameworks to track hazard trends and adaptation effectiveness over time.

#### Intended users.

For both hazards, the Climate Risk Assessment is intended for **regional and municipal authorities** who need to integrate hazard and exposure data into spatial and emergency planning, civil protection **agencies** responsible for preparedness and response to extreme events, and **environmental NGOs and research institutions** engaged in monitoring, restoration, and public outreach. **Policy-makers** and **land managers** also use the results to design adaptive regulations and direct investments where resilience measures can provide the greatest benefits.

In the Podravje context, this means that flood hazard outputs support zoning, infrastructure planning, and the identification of priority areas for floodplain restoration, while heatwave assessments guide urban greening strategies, cooling infrastructure placement, and health risk reduction measures in vulnerable districts.

### Flood Hazard – Podravje Region

#### Description and context

The Podravje Region is exposed to two main types of flooding: **fluvial flooding** from the Drava River and its tributaries, and **pluvial flooding** resulting from intense rainfall events. Both hazards affect urban areas such as Maribor and Ptuj, as well as surrounding agricultural lowlands. Historic events have caused significant damage to farmland, settlements, transport infrastructure, and cultural heritage.

Climate projections indicate an increased frequency of extreme precipitation, which will likely amplify both flood extent and depth in the future. The regional adaptation strategy promotes **Nature-Based Solutions (NbS)** and **Blue-Green Infrastructure (BGI)**, for example Restoration of wetlands and riparian zones along the Drava River to reduce flood risk and enhance biodiversity.

| **Dimension**         | **Indicator(s)**                                                           | **Unit**        | **Purpose**                                                          |
| --------------------- | -------------------------------------------------------------------------- | --------------- | -------------------------------------------------------------------- |
| Flood extent & depth  | Flooded area and maximum water depth by return period (10, 100, 200 years) | km², m          | Identify hazard zones, quantify severity, and guide design standards |
| Frequency & intensity | Return period statistics and climate-adjusted scenarios                    | Years, % change | Evaluate changing hazard probability under climate change            |

Table 1 – Key indicators tracked – flood hazard

![](../../.gitbook/assets/podravje-city-ptuj_image2.png)

Figure 2 – Example of flood risk map for Flood map Slovenia – river Drava in its downstream in Slovenia.

![](../../.gitbook/assets/podravje-city-ptuj_image3.jpg)

Figure 3 – Example of flood risk map for Flood map Slovenia – river Drava in its downstream in Slovenia (Atlas voda – DRSV; GURS; GEOZS; SAZU; ARSO, 2025). Data sources and tools

#### Data sources and tools

Flood risk assessment in Podravje relies on an integrated set of **hydrological**, **topographic**, and **land use** datasets.

Hydrological data form the backbone of the workflow. The Slovenian Environment Agency (ARSO) provides estimation of a peak discharge at selected stations for specific return periods (e.g. 10, 100, 500 years) to be used directly in hydraulic models.

Historical flood event records may also be consulted to validate hazard maps and identify vulnerable locations.

High-resolution **LiDAR-based Digital Terrain Models (1 m and 0,5m)** provide the topographic base for hydraulic simulations and floodplain delineation, while land use and cover maps from the Slovenski INSPIRE system define runoff characteristics and support exposure analysis.

For regional transferability or gap-filling, **Copernicus DEM** (10–30 m), **Copernicus Climate Data Store** hydrology-related impact indicators, and harmonized land cover datasets (CLCplus Backbone, Urban Atlas) may be explored.

| **Data type**                                    | **Source**                                                                                                               | **Role in workflow**                                                                       | **Open/EU alternative**                                                                                                                                                                                                                                                                                                     |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Annual max river discharge values                | [ARSO gauging stations](https://vode.arso.gov.si/hidarhiv/pov_arhiv_tab.php)                                             | Input to flood frequency analysis (if official extreme flood statistics are not available) | None (site-specific)                                                                                                                                                                                                                                                                                                        |
| Historical flood event data and flood statistics | [ARSO publications](https://www.arso.gov.si/vode/podatki/)                                                               | Input for flood hazard maps                                                                | Copernicus [Hydrology-related climate impact indicators from 1970 to 2100 derived from bias adjusted European climate projections](https://cds.climate.copernicus.eu/datasets/sis-hydrology-variables-derived-projections?tab=overview) (daily values only)                                                                 |
| Digital Terrain Model (1 m LiDAR)                | [ARSO Geoportal](https://gis.arso.gov.si/evode/profile.aspx?id=atlas_voda_Lidar@Arso)                                    | Hydraulic model topography; floodplain delineation                                         | [Copernicus DEM](https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/collections-description/COP-DEM) (10–30 m)                                                                                                                                                                  |
| Digital Terrain Model (05 m LiDAR)               | [https://clss.si/](https://clss.si/)                                                                                     | Hydraulic model topography; floodplain delineation                                         | [Copernicus DEM](https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/collections-description/COP-DEM) (10–30 m)                                                                                                                                                                  |
| Land use / land cover                            | [Slovenski INSPIRE,](https://eprostor.gov.si/imps/srv/eng/catalog.search#/metadata/49c8dd3a-e5db-4ed1-8bf1-e1b7def60dd0) | Exposed assets overlay                                                                     | Copernicus [Urban Atlas](https://land.copernicus.eu/en/products/urban-atlas) [CLCplus Backbone](https://land.copernicus.eu/en/products/clc-backbone)                                                                                                                                                                        |
| Building Footprints                              | [Slovenski INSPIRE](https://eprostor.gov.si/imps/srv/eng/catalog.search#/metadata/9a8fd241-9162-407c-94e7-c98e05766881)  | Exposed assets overlay, DTM correction to consider building presence                       | OpenStreetMap building layer ([vector, global)](https://osmbuildings.org/) Copernicus [Urban Atlas](https://land.copernicus.eu/en/products/urban-atlas) (harmonised land use and land cover maps as well as information on [building block heights](https://land.copernicus.eu/en/products/urban-atlas?tab=building_height) |

Table 2 – Used data, an alternative dataset to replicate the assessment outside the study area, when available

##### Climate change effects on hydrological extremes

_Although the current workflow does not incorporate official climate projections, a first approximation of future flood hazards, if not available from local studies, may be derived using open datasets from the Copernicus Climate Data Store. These include bias-adjusted impact indicators such as daily river discharge extremes under different climate scenarios (e.g. RCP 8.5)._

_A practical example of this approach has been implemented_ [_here_](https://www.euspa.europa.eu/newsroom-events/success-stories/copernicus-hydropower-flood-assessments) _for a hydropower site in Switzerland, where Copernicus climate projections, coupled with limited gauging station statistics for basic downscaling, were used to estimate future 100-year flood discharges and run simplified hydraulic simulations to assess potential downstream impacts. The methodology explores how to use Copernicus datasets to create a preliminary “climate-adjusted” flood map._

**The following tools**, both proprietary and open-source, can be used in the Podravje flood hazard workflow to acquire, process, and model hydrological and spatial data, to generate decision-ready outputs and replicate the assessment in other regions:

| **Tool**                                                                                                                     | **Type**    | **Role**                                                                                                          |
| ---------------------------------------------------------------------------------------------------------------------------- | ----------- | ----------------------------------------------------------------------------------------------------------------- |
| [HEC-RAS](https://www.hec.usace.army.mil/software/hec-ras/download.aspx)                                                     | Open        | Hydraulic modelling of riverine and pluvial floods                                                                |
| [HEC-HMS](https://www.hec.usace.army.mil/software/hec-hms/)                                                                  | Open        | HEC-HMS is used to simulate rainfall–runoff processes and generate design hydrographs for hydrological modelling. |
| [ArcGIS Pro Flood Simulation](https://pro.arcgis.com/en/pro-app/latest/help/mapping/simulation/simulation-in-arcgis-pro.htm) | Proprietary | GIS based flood modeling tool                                                                                     |
| [SaferPlaces](https://saferplaces.co/)                                                                                       | Proprietary | Cloud-based hazard modelling for fluvial, pluvial and coastal flooding scenarios                                  |
| [QGIS](https://qgis.org/)                                                                                                    | Open        | Spatial analysis, mapping, and hazard–exposure overlay                                                            |
| [ArcGIS Pro](https://www.esri.com/en-us/arcgis/products/arcgis-pro/overview)                                                 | Proprietary | Spatial analysis, mapping, and hazard–exposure overlay                                                            |

Table 3 – Used tools and role in the Flood Hazard workflow, when available a free similar alternative to proprietary solutions is provided.

#### Methodology

##### Study Area Overview – Ptuj, Ljudski Vrt Park

The modelling example focuses on the Ljudski Vrt urban park in Ptuj, where a small catchment of approximately 0.40 km² drains into an artificial pond fed by a steep, forested hillside stream.

![](../../.gitbook/assets/podravje-city-ptuj_image4.jpg)

Figure 4 - Study area (source: VGP Drava, d.o.o.; GURS DOF)

Due to high runoff velocities and limited downstream conveyance capacity (1.12–1.26 m³/s), intense rainfall events frequently caused rapid water-level rise and overflow toward the Ljudski Vrt Primary School and Župančičeva Street. Historical flooding, combined with reduced pond storage caused by sediment accumulation, made the area a representative case for demonstrating flood-mitigation modelling. The implemented solution—a dry retention basin with controlled overflow and drainage—serves as the baseline scenario for illustrating the flood-hazard assessment workflow.

![](../../.gitbook/assets/podravje-city-ptuj_image5.png)

Figure 5 - Flooding at the outflow of the Ljudski Vrt pond toward Župančičeva Street (Right – intersection with 5. Prekomorska Street; Left – Župančičeva Street toward Potrčeva Road). (source: Neven Vednik, 4 April 2018)

##### Step 1 - Data acquisition and preparation

Download local hydrological time series of maximum peak flood or directly official floods statistics for target stations. These will be used for local flood model input (“design events”)

**Hydrological Data – Summary for Step 1**

For the Ljudski Vrt case study, hydrological inputs were derived from a combination of local measurements, national datasets, and catchment-based modelling. The contributing catchment (≈0.40 km²) was delineated using LiDAR-based terrain data, while land-use information was used to determine runoff characteristics (CN values).

![](../../.gitbook/assets/podravje-city-ptuj_image6.jpg)

Figure 6 - 2D and 3D view of contributing catchment of the Ljudski Vrt torrent (Source: ARSO LIDAR, hydrological model).

Extreme rainfall data were obtained from the nearest ARSO meteorological station (Mestni Vrh), providing intensity–duration–frequency information for events with 10-, 100-, and 500-year return periods.

![](../../.gitbook/assets/podravje-city-ptuj_image7.png)

Figure 7 - Extreme rainfall intensities for the Mestni Vrh rain gauge near Ptuj (Source: [ARSO](https://meteo.arso.gov.si/uploads/probase/www/climate/table/sl/by_variable/return-periods/Mestni%20Vrh%20pri%20Ptuju.pdf)).

Surface runoff was simulated using the HEC-HMS model with the SCS methodology, producing design hydrographs for each return period. These hydrographs serve as upper boundary conditions for the hydraulic model and represent the primary input for flood-hazard simulations.

![](../../.gitbook/assets/podravje-city-ptuj_image8.png)

Figure 8 - Surface Runoff Simulation results – HEC-HMS

**Terrain and Land-Cover Inputs (LiDAR, Land Use, Roughness) – Summary for Step 1**

Using GIS tools prepare terrain from high resolution LiDAR DTM (e.g. mosaic tiles in the area of interest, enforce structures such as buildings). Please note that Lidar datasets have no information on underwater topography (Figure 9), this may be derived from local bathymetric surveys or, in the worst case, estimated.

![](../../.gitbook/assets/podravje-city-ptuj_image9.png)

Figure 9 – Example of Lidar DTM from ARSO geoportal compared to raw point cloud map, obstacles such as buildings and trees are filtered from the terrain surface. Underwater topography is not represented (source [CLSS](https://clss.si/)).

Harmonize land use/cover for roughness and exposure in GIS. Depending on the flood modeling tool you are using, this layer may serve as a basemap to assign surface roughness values as well

In Ljudski Vrt case study Manning roughness coefficients were assigned using publicly available land-cover datasets (Corine Land Cover – CLC) and high-resolution orthophotos (GURS, 2022).

For the channel, values between n = 0.035–0.038 were applied, while land-cover-specific roughness values for the 2D hydraulic model were defined as follows: trees and shrubs 0.08, open water 0.035–0.038, forest 0.08, built-up and paved surfaces 0.06, buildings 0.99, and grassland 0.04.

![](../../.gitbook/assets/podravje-city-ptuj_image10.jpg)

Figure 10 - Land-use map (Source: Ministry of Agriculture, Forestry and Food – Register of Actual Use of Agricultural and Forest Land)

Gather boundary conditions for upstream inflows (peak flow for assigned return time of interest), tributaries if present and downstream conditions (e.g. energy slope)

##### Step 2 - Model setup and run

Define the hydraulic domain and scheme (1D/2D/coupled) with a stable mesh; assign Manning’s n from land-use classes. Configure steady or unsteady simulations depending on the hydrological input available and your time computation resources constraint. Depending on the model complexity and data volume, this may involve use of local hardware, for smaller-scale or less complex simulation or Cloud-Based Platform, for large-scale, data-intensive simulations requiring significant computational power.

Import topography (DTM) and modify it to consider underwater topography, presence of structures such as levees of relevant hydraulic structures (such as weirs or bridges) m please refer to the flood modeling tool manual for details.

![](../../.gitbook/assets/podravje-city-ptuj_image11.png)

Figure 11 – Representation of the 2D hydraulic model domain (existing and proposed conditions) in Ljudski vrt.

If you have reference maps (e.g. Figure 2) or observed stages corresponding to observed flows you may first calibrate your model to reproduce such event, then run design events (e.g., 10, 100, 500-year) to produce maximum water surface, depth, and velocity raster.

**Note: river modeling**

**Where no detailed modeling of the river is possible** nor of interest (e.g. for lack of river cross sections or presence of stable embankments) an alternative approach is estimating **flood volume outside of the river** (e.g. a fraction of the expected event volume in the river) and simulating a flood domain outside of the river, as in the example of Figure 7

![](../../.gitbook/assets/podravje-city-ptuj_image12.png)

Figure 12 – Example of flood maps for a generic lowland area, derived by 2d Modeling of estimated flood volumes outside of the river, courtesy of [SaferPlaces](https://saferplaces.co/rimini-and-climate-change-the-added-value-of-the-sea-park-parco-del-mare/) platform.

Optionally, derive **climate-adjusted variants** by scaling design flows with CDS indicators consistent with local gauges (see note in the Data sources and tools section)

##### Step 3 - Analysis and interpretation

Post-process water depth raster maps, eventually velocity maps may be loaded into GIS environment to plot extent and to classify hazard (e.g. water depth ranges)

Overlay hazard with buildings, infrastructure, land use or other relevant exposure layers (e.g. population) to quantifying potential losses and social impacts, including affected populations and critical infrastructure.

In the Ljudski Vrt case study, the hydraulic outputs from the 2D HEC-RAS model were analysed to evaluate flood propagation under the 10-, 100-, and 500-year design hydrographs derived from the HEC-HMS hydrological model. Water-depth rasters were classified into standard hazard categories (<0.5 m, 0.5–1.5 m, >1.5 m) to identify areas where overflowing from the pond threatens the Ljudski Vrt Primary School and adjacent residential zones. The simulations confirmed that, under pre-project conditions, floodwaters exceed the pond banks on the southern and eastern sides and propagate toward Župančičeva Street and the school complex. Model validity was checked using observed historical flooding extents (e.g., events of 2018) and local testimonies, showing high consistency between the simulated and observed flood patterns. These analytical layers form the basis for evaluating exposure, potential damage, and for comparing baseline versus mitigation scenarios.

![](../../.gitbook/assets/podravje-city-ptuj_image13.jpg)

Figure 13 - Flood extent under pre-project conditions for the 100-year discharge scenario.

![](../../.gitbook/assets/podravje-city-ptuj_image14.jpg)

Figure 14 - Flood extent under post-project conditions for the 100-year discharge scenario, including residual flooding areas for the 500-year event (black outline).

##### Step 4 - NbS testing for fluvial mitigation

Screen reaches for floodplain reconnection, riparian and wetland restoration, levee flood protection areas

Implement simple what-if runs or scenario including presence of NbS modification in the flood model (step 2,) to compare baseline vs NbS options

Eventually, use GIS to derive performance indicators and statistics such as peak stage reduction, flooded area change, and number of exposed assets.

Nature-Based Solution (NbS) testing focused on evaluating the performance of the newly implemented dry retention basin integrated into the existing park area and its associated landscape modifications in reducing peak water levels and downstream flood impacts. The NbS intervention consists of a reshaped terrain forming a temporary storage volume, a low retention embankment, a controlled outlet structure regulating discharge, and an emergency overflow crest designed to safely convey excess water during extreme events. Under normal hydrological conditions, the area functions as a public green space, while during intense rainfall events it temporarily stores runoff and releases it in a controlled manner, combining flood risk reduction with ecological and recreational functions.

The 2D model was re-run with the updated terrain (retention embankment, overflow crest, drainage platform, and controlled outlet structure). Results show that, during the 100-year event, the storage volume within the retention zone limits the water level to the design elevation (236.0 m a.s.l.), preventing overflow toward the school and built-up areas. Only during the 500-year scenario does the emergency spillway activate, directing excess water in a controlled manner along the roadway without affecting critical assets. The comparison demonstrates a substantial reduction in flood extent and hazard classes, confirming that the NbS-oriented retention intervention effectively attenuates peak flows and mitigates fluvial flood risk while maintaining the ecological and landscape function of the park.

##### Bonus section – Flood Mitigation Assessment

The accompanying [dedicated dataset.](https://drive.google.com/file/d/1o-XOpTNsou-EgrWioIEuq_-OwW4gmA62/view?usp=sharing) provides example datasets supporting the four-step flood assessment workflow for the Ljudski Vrt study area in Ptuj, Slovenia.

The package includes:

* **Terrain and survey data:** LiDAR-based elevation grids representing the existing (1 m resolution) and post-intervention (0.5 m resolution) conditions, together with source terrain data, a drone survey point cloud and a georeferenced orthophoto.
* **Hydrological inputs:** A calculation workbook (boundary conditions.xlsx) containing catchment characteristics, rainfall analysis and design hydrograph information for the 10-, 100- and 500-year return periods.
* **Land-use data:** Vector and raster land-classification datasets supporting the interpretation of runoff conditions and the assignment of surface roughness in hydraulic modelling.

These datasets support **Step 1** (data preparation) and **Step 2** (hydrological and hydraulic model setup). The existing terrain grid provides the baseline geometry for **Step 3**, while the post-intervention terrain grid represents the implemented dry retention basin for **Step 4**.

Users can use these inputs to configure and run their own hydraulic simulations, comparing flood extent and water depth before and after the intervention under equivalent design conditions.

**Please note:** The archive contains supporting input data, not a complete executable HEC-RAS project or pre-calculated flood hazard maps. Users must configure and run the hydraulic model independently, following the tutorial and the relevant software documentation. Coordinate reference systems and vertical datums should be verified before combining the datasets.

The package relates exclusively to the **flood mitigation workflow**. The urban heat-island assessment for Q-Center Ptuj is not included.

For a detailed description of the files and their use, please refer to the accompanying **README\_ARCADIA\_Podravje.txt**.
