# Funen - Lab 1 - Vollsmose

### Region 5 - Lab 1 - Vollsmose: urban stormwater management

### Introduction and Objectives of the Climate Risk Assessment

#### Regional context

The [Vollsmose](https://en.wikipedia.org/wiki/Vollsmose) district, located in the city of [Odense](https://english.odense.dk/), Denmark, is a dense urban neighbourhood currently undergoing a major renewal programme. The area faces multiple water-related risks linked to changing rainfall patterns, shallow groundwater, and diffuse surface pollution.

High-intensity precipitation events frequently exceed the drainage system’s capacity, leading to pluvial flooding. Elevated groundwater levels reduce the effectiveness of sewers and increase flood susceptibility. Untreated runoff entering local water bodies contributes to water quality degradation, threatening aquatic habitats and urban liveability.

The combination of urban densification, climate change, and existing infrastructure limitations makes Vollsmose a priority site for testing integrated stormwater management approaches. In this context, Nature-Based Solutions (NbS) and Blue-Green Infrastructure (BGI) are central to the urban renewal strategy, aiming to retain, store, and treat stormwater locally, while also delivering co-benefits such as biodiversity enhancement, reduced carbon footprint, and improved urban quality of life.

![](../../.gitbook/assets/funen-lab1-vollsmose_image1.png)

Figure 1. Map of the Vollsmose case area.

![](../../.gitbook/assets/funen-lab1-vollsmose_image2.png)

Figure 2. Overview of the existing topography with waterways and local depressions.

![](../../.gitbook/assets/funen-lab1-vollsmose_image3.png)

Figure 3. Map showing areas exposed to flooding under rainfall events with return periods ranging from 5 to 100 years.

#### Scope of the tutorial

This tutorial describes a replicable Climate Risk Assessment (CRA) workflow for urban stormwater management in the Vollsmose district. The focus is on 2 of the 3 interrelated hazards present in the area: pluvial flooding and surface water quality degradation.

The workflow combines high-resolution terrain and land-use datasets, precipitation and hydrological records, and drainage network data with modelling tools for runoff, drainage, and pollutant transport. It shows how to evaluate the effectiveness of Nature-Based Solutions (NbS) and Blue-Green Infrastructure (BGI) in retaining stormwater, reducing peak discharges, and improving water quality.

The approach is designed for transferability: it integrates both open European datasets (e.g. Copernicus) and local proprietary data (e.g. sewer network, utility monitoring) to ensure that similar assessments can be replicated in other urban contexts.

**Disclaimer**

This tutorial is intended as a general workflow example and does not replace software-specific documentation (e.g. GIS, hydrological, or urban drainage modelling tools user/technical manuals). Users should already be familiar with relevant geospatial data formats, data pre-processing techniques, and modelling concepts for stormwater and water quality assessment, as well as with the specific input/output requirements and functionalities of the modelling software before attempting to replicate this workflow.

#### CRA objectives

The Vollsmose CRA aims to:

* **Manage stormwater flooding:** Identify zones where high-intensity rainfall exceeds drainage capacity and assess retention needs.
* **Improve water quality:** Quantify pollutant loads in stormwater and identify NbS that can retain and treat runoff before entering the wider system.
* **Integrate NbS into planning:** Support the design of sustainable drainage infrastructure, including rainwater basins, swales, and permeable surfaces, aligned with the urban renewal process.
* **Promote multiple co-benefits:** Link stormwater management to broader goals such as biodiversity support, low-carbon urban design, and improved urban liveability.
* **Enable scenario testing:** Provide a framework for comparing baseline and NbS-enhanced conditions under current and future climate scenarios. This comparison is based on a consistent set of indicators (e.g. flooded area, stormwater volume, peak discharge, and pollutant concentrations) extracted from model outputs under identical rainfall scenarios

#### Intended Users

This Climate Risk Assessment is intended for urban planners and water managers involved in the renewal of the Vollsmose district. It supports the technical departments of Odense Municipality and the local utility company VandCenter Syd in designing sustainable drainage infrastructure under changing rainfall conditions.

The workflow also assists environmental consultants and landscape architects in evaluating the performance of Nature-Based Solutions (NbS) for stormwater retention and water quality improvement. Public health authorities may use the outputs to identify areas where stormwater pollution intersects with vulnerable communities.

In this context, the CRA results guide the planning and placement of stormwater storage basins and local retention/treatment systems, as well as the creation of ecological corridors and water-linked habitats. These NbS reduce peak flows, improve water quality, and generate co-benefits for biodiversity and urban liveability.

### Flood Hazard – Pluvial stormwater mapping

#### Description and context

The first stage of the pluvial flooding assessment focuses on mapping surface runoff and identifying critical accumulation areas under intense rainfall events. High-resolution topographic data are combined with rainfall statistics to simulate overland flow pathways, depressions, and temporary storage zones.

Tools, such as those mentioned in Table 2, process LiDAR-derived Digital Elevation Models (DEM) to delineate flow paths, ponding areas, and stormwater storage potential. These outputs highlight where rainfall volumes concentrate during extreme events, providing a first screening of flood-prone zones within the urban fabric.

This mapping step does not simulate the hydraulic performance of the sewer network, but it delivers decision-ready layers for urban planners. The results support the siting and preliminary sizing of Nature-Based Solutions (NbS), such as stormwater retention basins or open drainage features, and establish the baseline conditions for more detailed drainage modelling.

|                              |                                                              |          |                                                                 |                                                                                                                 |
| ---------------------------- | ------------------------------------------------------------ | -------- | --------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Dimension**                | **Indicator(s)**                                             | **Unit** | **Purpose**                                                     | **Notes**                                                                                                       |
| Flood extent and water depth | Flooded area, maximum water depth (linked to rainfall event) | m², m    | Identify flood-prone zones and evaluate NbS retention potential | Flooded areas are derived from model outputs (e.g. water depth or flood extent maps) using GIS-based analysis.  |
| Stormwater volume            | Retained or delayed runoff in stormwater basins/NbS          | m³       | Quantify capacity to attenuate peak flows                       | Stormwater volume is calculated from accumulation grids or basin storage outputs within the modelling platform. |

Table 1. Key indicators tracked – pluvial stormwater mapping.

#### Data sources and tools

The runoff mapping workflow in Vollsmose relies on a combination of topographic, hydrological, and land-use datasets. High-resolution elevation models form the basis for identifying depressions, flow paths, and potential storage zones across the urban landscape. Rainfall observations provide the forcing conditions to simulate surface accumulation during intense events. Land cover and soil information are used to distinguish impermeable from permeable areas, while building footprints refine the representation of urban morphology and its influence on water routing.

For replication outside Denmark, open European datasets such as Copernicus DEM, CORINE Land Cover, and ERA5 precipitation data offer alternative inputs, albeit at coarser resolution. These allow the workflow to be applied beyond the local context, ensuring comparability and transferability across regions.

|                                                                                                                                                   |                                                                                                                                                 |                                                                                                                 |                                                                                                                                                                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Data type**                                                                                                                                     | **Source**                                                                                                                                      | **Role in workflow**                                                                                            | **Open/EU alternative**                                                                                                                                                                                                                    |
| [Digital Terrain Model (DTM)](https://data.arcadia-adaptation.eu/dataset/digital-terrain-model-dtm-vollsmose)                                     | [Dataforsyningen](https://dataforsyningen.dk/data/danmarks-hjdemodel--quick-dhm) (note you will need to create a user profile to download data) | Elevation base for flood modelling; identifies depressions and flow paths                                       | Copernicus DEM - Global and European Digital Elevation Model [(open – raster 30m, 10m for selected users)](https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/collections-description/COP-DEM) |
| [Rainfall Observations - Vollsmose](https://data.arcadia-adaptation.eu/dataset/rainfall-observations-vollsmose)                                   | [DMI Open Data](https://www.dmi.dk/friedata/dokumentation-paa-engelsk)                                                                          | Used as forcing input for both pluvial flood impact mapping and urban drainage modelling.                       | [ERA5-Land hourly data from 1950 to present](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-land?tab=download)                                                                                                                 |
| [Return Time Rainfall Height Statistics - Vollsmose](https://data.arcadia-adaptation.eu/dataset/return-time-rainfall-height-statistics-vollsmose) | /                                                                                                                                               | Models urban flood exposure under extreme rainfall events, input to flood models alternative to riverine floods | ERA5 [extreme precipitation indicators](https://cds.climate.copernicus.eu/datasets/sis-european-risk-extreme-precipitation-indicators?tab=overview)                                                                                        |
| [Land use](https://data.arcadia-adaptation.eu/dataset/land-use-vollsmose) / land cover                                                            | GeoDanmark                                                                                                                                      | Classification of flood-prone areas by land-use category for exposure and Damage assessment                     | Copernicus [Urban Atlas](https://land.copernicus.eu/en/products/urban-atlas) [CLCplus Backbone](https://land.copernicus.eu/en/products/clc-backbone)                                                                                       |
| Soil texture / permeability maps                                                                                                                  | /                                                                                                                                               | Supports estimation of infiltration and runoff coefficients                                                     | Soil texture classes (USDA system) for 6 soil depths (0, 10, 30, 60, 100 and 200 cm) at 250 m ([Version v02](https://zenodo.org/records/2525817))                                                                                          |
| [Building footprints](https://data.arcadia-adaptation.eu/dataset/building-footprints-vollsmose)                                                   | GeoDanmark                                                                                                                                      | Refine flow routing and adjust storage estimation                                                               | OpenStreetMap building layer ([vector, global)](https://osmbuildings.org/)                                                                                                                                                                 |

Table 2. Used data, an alternative dataset to replicate the assessment outside the study area, when available.

Surface runoff mapping in Vollsmose combines proprietary platforms and open-source GIS environments. Terrain-based tools process high-resolution LiDAR elevation data to identify runoff pathways, ponding areas, and potential stormwater storage volumes. These results provide rapid, visual outputs that help planners screen flood-prone areas and evaluate the effectiveness of preliminary Nature-Based Solutions (NbS).

Cloud-based services, frequently offered as proprietary solutions, allow quick interactive scenario testing under different rainfall events, while open-source GIS software coupled with desktop-based alternatives may support integration of hazard layers with land use and exposure datasets using open resources.

The combination ensures that outputs can be both locally precise and transferable to other contexts using alternative datasets and open tools:

|                                                                           |             |                                                                                                                             |
| ------------------------------------------------------------------------- | ----------- | --------------------------------------------------------------------------------------------------------------------------- |
| **Tool**                                                                  | **Type**    | **Role in workflow**                                                                                                        |
| [Scalgo Live](https://scalgo.com/)                                        | Proprietary | Terrain-based analysis of runoff pathways, depressions, and storage volumes                                                 |
| [SaferPlaces](https://saferplaces.co/)                                    | Proprietary | Terrain- hydrodynamic based analysis of runoff pathways, depressions, and storage volumes, include damage assessment option |
| [HEC -RAS](https://www.hec.usace.army.mil/software/hec-ras/download.aspx) | Open        | Direct simulation of rainfall over the surface domain; produces depth and velocity maps of pluvial flooding (Rain on Grid)  |
| [QGIS](https://qgis.org/)                                                 | Open        | GIS analysis, visualization, and overlay of hazard and exposure datasets                                                    |

Table 3. Used tools and role in the Stormwater Mapping Hazard workflow, when available a free similar alternative to proprietary solutions is provided.

Methodology

##### Step 1 - Data acquisition and preparation

The first step in the runoff mapping workflow is to collect and prepare the spatial and hydrological datasets. A high-resolution Digital Terrain Model (DTM), typically derived from LiDAR surveys, is required to represent depressions, flow paths, and storage zones across the urban landscape.

**Note on DEM resolution.**

When using very high-resolution LiDAR DEMs (e.g. 0.4 m), the data can become too heavy for hydraulic modelling. A practical solution is to downsample to 1–2 m resolution, which is still reasonable for flood modelling. This can be done through mosaicking and resampling in GIS software (e.g. QGIS) or by using command-line tools such as GDAL. For example:

gdalwarp --config GDAL\_NUM\_THREADS ALL\_CPUS -r bilinear -tr 1,2 1,2 -t\_srs EPSG:25832 -co COMPRESS=LZW -co BIGTIFF=YES -co PREDICTOR=2 c:/folder1/\*.tif c:/folder1/mosaic.tif

For further reference, see the GDAL [_gdalwarp documentation_](https://gdal.org/en/stable/programs/gdalwarp.html).

Building footprints could be overlaid on the terrain to include such obstacles, remove artificial depressions generated by LiDAR filtering algorithms and improve the accuracy of flow routing.

Rainfall time series are used to define storm events for the mapping simulations. These can be derived from national meteorological services (e.g. DMI) or from European datasets (e.g. ERA5-Land) when local data are not available. Land use and land cover data are harmonized to distinguish impervious from pervious areas, supporting runoff estimates and NbS siting.

All datasets are then converted into GIS-compatible formats and spatially aligned. Terrain and land cover layers are prepared for input into flood mapping tools.

![](../../.gitbook/assets/funen-lab1-vollsmose_image4.jpg)

Figure 4. High-resolution Digital Terrain Model (DTM) of Vollsmose, typically derived from LiDAR surveys, to represent depressions, flow paths, and storage zones across the urban landscape (Source SDFI-DHM/Terræn- \[0,4 m grid]-13-05-2026;GeoDanmark-Bygninger-17-06-2026)

##### Step 2 – Model setup and run

In the surface runoff workflow, the pre-processed terrain and rainfall datasets are imported into dedicated mapping platforms to simulate how stormwater accumulates and spreads across the urban area during intense precipitation events. The core representation is based on the LiDAR-derived terrain, which defines depressions and flow paths, while rainfall scenarios provide the input. The model produces estimates of ponding areas, water depths, and storage zones, plus preferential flow direction downstream, offering an initial picture of pluvial flood exposure.

Different levels of complexity can be applied depending on the platform. Some systems rely on simplified, zero-dimensional approaches where rainfall is converted into accumulated volumes within depressions without representing the dynamic propagation of flow. These methods are efficient for screening and for highlighting potential hot spots of flooding at the end of an event. More sophisticated approaches allow advanced dynamic modelling, where rainfall is applied continuously on the terrain, and surface routing is represented in time and space, capturing the dynamics of the rainfall flood event. This provides a more realistic simulation of flood wave propagation, flow velocities, and temporary storage, but requires greater computational effort and more detailed parameterisation.

![](../../.gitbook/assets/funen-lab1-vollsmose_image5.jpg)

![](../../.gitbook/assets/funen-lab1-vollsmose_image6.png)

Figure 5. The images above illustrate the difference for the case area of Vollsmose: the top image shows the expected surface water accumulation during a rainfall event of 90 mm (Kortinfo). Only flooded areas with a water depth of at least 10 cm and a minimum extent of 100 m² are displayed. The image below shows the maximum water depth during a 100-year rainfall event (T100) with a climate change factor of 1.7, displayed on an OpenStreetMap basemap in a two-dimensional dynamic model.

![](../../.gitbook/assets/funen-lab1-vollsmose_image7.jpg)

Figure 6. SCALGO-derived cloudburst flow path map showing surface runoff pathways with contributing catchment areas larger than 2,500 m², displayed on an OpenStreetMap basemap.

The choice between static and dynamic approaches depends on the objectives of the analysis and the capacities of the modelling tool. Both provide useful decision-ready layers for planning, ranging from rapid screening of vulnerable zones to detailed assessment of runoff dynamics under different rainfall scenarios.

The following inputs are typically required for the runoff mapping workflow:

* Digital Terrain Model (DTM)
* Rainfall data (observations or design events)
* Land use or land cover data

The specific format and structure of these inputs depend on the modelling tool used.

Simulations are performed using selected rainfall scenarios (e.g. design storms), and output generally includes:

* maps of water depth and flood extent
* identification of flow paths and accumulation areas
* estimates of temporary storage and runoff volumes

These outputs are then processed in a GIS environment to derive indicators such as flooded areas and stormwater volume.

**Note: role of land use/cover and soil properties**

_Depending on the modelling tool, soil properties and land cover can be included to represent infiltration processes and reduce the effective rainfall that generates runoff. Even basic information on soil texture classes allows approximate estimates of infiltration capacity. The way these data are introduced varies across modelling codes and should follow the specific tool’s requirements. As a precaution, extreme and short-duration rainfall events are often simulated assuming fully impervious surfaces, or by assigning conventional runoff fractions based on land cover type (e.g. 100% for sealed surfaces and lower values for permeable areas). This conservative assumption reflects the rapid saturation of soils and the limited capacity of urban drainage systems, providing a safety margin while remaining reasonably realistic._

**Replication example:**

1. Download a DTM, rainfall data and land-cover data from the sources listed in Table 2.
2. Prepare and spatially align the datasets in GIS.
3. Import the datasets into a runoff mapping tool and run a selected rainfall scenario.
4. Export water-depth and flood-extent maps.
5. Overlay the results with land-cover polygons and calculate flooded area and stormwater volume using GIS-based analysis and zonal statistics.
6. Repeat the analysis for NbS scenarios and compare the resulting indicators.

##### Step 3 – Analysis and interpretation

The outputs of the surface runoff simulations consist of water depth and flood extent maps that highlight low-lying areas and critical accumulation zones (Figure 2.). These layers are best interpreted in a GIS environment, where they can be overlaid with exposure datasets such as land cover, buildings, or redevelopment areas. This integration makes it possible to identify priority sites for stormwater retention and to evaluate the contribution of NbS to flood mitigation. For each simulation, indicators are derived from model outputs (e.g. flood maps and accumulation layers) and used to support comparison between scenarios.

In the example below, a flood depth map has been combined with a land cover layer. By applying simple zonal statistics, two key indicators can be derived: the fraction of each land use polygon affected by inundation, and the stormwater volume stored within each polygon. Such indicators provide direct evidence for ranking areas according to their vulnerability, and they support the placement of mitigation measures. This type of analysis aligns with the objectives of Lab 1, where stormwater management and NbS integration are central to the Vollsmose renewal strategy.

![](../../.gitbook/assets/funen-lab1-vollsmose_image8.png)

Figure 7. A grid-based zonal statistics map of the Vollsmose project area that conjoins an extreme rain event as well as the location of buildings. Note that the areas with the largest amounts of water are not the same as the areas with the highest risks of property damage. A zonal statics map is useful in the early planning stages, as a similar overlay could be made with planned buildings and infrastructure in order to manage risks.

In addition to basic overlays with land cover, more advanced analyses can be performed depending on the capabilities of the platform or the availability of additional toolboxes. For example, flood depth layers can be intersected with building footprint data and linked to water depth–damage curves (<sup>1</sup>). These curves are typically site-specific and differentiated by asset type (e.g. residential, commercial, industrial), providing an approximate estimation of potential economic losses.

While simplified, this approach illustrates how hazard maps can be translated into impact assessments, offering a proxy for the value of exposed assets and supporting the prioritization of protection and mitigation measures within the renewal project (Figure 4).

![](../../.gitbook/assets/funen-lab1-vollsmose_image6.png)

Figure 8. Flood depth map combined with buildings during a 100-year rainfall event (T100) with a climate change factor of 1.7, displayed on an OpenStreetMap basemap in a two-dimensional dynamic model.

##### Step 4 – NbS Testing and Performance Assessment

In the surface-runoff workflow, Nature-based Solutions (NbS) are tested by modifying the topographic or parametric representation of the urban surface and repeating the same rainfall scenarios used for the baseline. In Lab 1, the focus is on stormwater storage basins, constructed wetlands and local surface-retention features that delay and retain runoff before it reaches the wider system. Habitat and corridor elements can be represented insofar as they function as open surface waterways that guide flow along preferred pathways. This stage remains surface-based, while sewer hydraulics and water-quality processes are addressed in the corresponding drainage and water-quality workflows.

Practically, interventions are represented by editing the analysis terrain and related layers, including the insertion of depressions representing new storage basins or wetland areas, the addition of break lines or shallow channels to steer overland flow and connect storage cells, and the adjustment of surface roughness or infiltration parameters to represent retention performance where supported by the modelling platform. Each NbS scenario is simulated using the same rainfall event and assessment area as the baseline scenario to ensure direct comparability.

Model outputs are interpreted using the same GIS procedures applied in the baseline assessment. Water-depth and accumulation maps are combined with spatial planning layers to identify changes in flood extent, flow pathways and temporary storage capacity. Performance is evaluated using the indicators listed in Table 1. A reduction in flooded area or water depth, or an increase in retained stormwater volume, indicates improved NbS performance compared to the baseline scenario.

##### Demonstration Case: Green Heart Wetland System

To demonstrate the workflow, a comparative assessment is undertaken for the proposed constructed wetland system in the Green Heart area of Vollsmose. The intervention is based on the NbS concept developed in Co-Innovation Lab 1, where stormwater is retained and conveyed through a multifunctional wetland system designed to provide flood mitigation, water treatment and biodiversity benefits. The proposed intervention forms part of the integrated water-management strategy developed for Vollsmose.

![](../../.gitbook/assets/funen-lab1-vollsmose_image9.png)

Figure 9. The project area in Vollsmose with The Green Heart as a subarea as the primary intervention site for implementing NbS.

![](../../.gitbook/assets/funen-lab1-vollsmose_image10.png)

Figure 10. Baseline pluvial flood map for Vollsmose, illustrating areas susceptible to surface-water flooding during extreme rainfall events before implementation of NbS measures.

![](../../.gitbook/assets/funen-lab1-vollsmose_image11.png)

Figure 11. Proposed Green Heart wetland system developed through Co-Innovation Lab 1, combining stormwater retention, biodiversity enhancement and recreational functions.

The assessment compares baseline conditions and the NbS scenario using the same cloudburst event and assessment area. Flood maps generated before and after implementation of the intervention are compared using a common indicator framework.

|                                 |                                 |                                       |                                |
| ------------------------------- | ------------------------------- | ------------------------------------- | ------------------------------ |
| **Indicator**                   | **Baseline scenario**           | **NbS scenario**                      | **Expected change**            |
| Rainfall event                  | **90 mm cloudburst event**      | Same event                            | -                              |
| Assessment area                 | **Green Heart area, Vollsmose** | Same area                             | -                              |
| Flooded area (m²)               | **\~3,000-5,000 m²**            | **\~2,000-4,000 m²**                  | **Expected reduction: 10-30%** |
| Maximum water depth (m)         | **\~0.4-0.8 m**                 | **\~0.3-0.6 m**                       | **Expected reduction: 10-25%** |
| Retained stormwater volume (m³) | **0 m³ additional storage**     | **\~500-2,000 m³ additional storage** | **Expected increase**          |

Table 4. Example of baseline and NbS scenario comparison for the Green Heart area

The comparison demonstrates how the proposed wetland system can be assessed using consistent rainfall inputs, spatial boundaries and performance indicators. Flooded area is used as the primary indicator, as it provides a direct measure of the extent of pluvial flooding and allows straightforward comparison between scenarios. Additional indicators such as maximum water depth and retained stormwater volume may be included where supported by the underlying modelling platform.

The resulting flood maps provide visual evidence of the effect of the intervention and support decision-making regarding the location, sizing and expected performance of NbS measures within the Vollsmose climate adaptation strategy. The approach demonstrates how pluvial flood mapping can be used to evaluate and communicate the potential benefits of proposed NbS interventions at neighbourhood scale.

#### Bonus section: example dataset

The accompanying [ZIP data package](https://drive.google.com/file/d/1iJJOI5CtknTfpiFQIMT4My1PRa77qv9h/view?usp=sharing) provides a reproducible QGIS example supporting the Pluvial Stormwater Mapping assessment described above.

The package includes flood-depth raster data, building footprints, project boundaries, analysis grids, processed flood-exposure scores and a QGIS project.

The accompanying README\_ENG.txt provides a detailed description of the example workflow, explaining how to use the supplied datasets in QGIS to calculate a relative flood-exposure score and identify priority areas for climate adaptation.

### Flood Hazard – Urban drainage and water quality modelling.

#### Description and context

The second part of the workflow focuses on stormwater management through the simulation of the urban drainage system. While surface runoff mapping provides a first screening of accumulation zones based on topography, this step examines how rainfall is conveyed and stored within the sewer network and associated detention structures.

In Vollsmose, stormwater handling is a major concern for the renewal project. More frequent and intense rainfall events increase the load on the drainage system, while high groundwater levels reduce its effectiveness and contribute to local flooding. In parallel, untreated surface runoff often reaches receiving waters, carrying nutrients and sediments that degrade water quality. For this reason, retention and treatment of stormwater are central objectives alongside improved drainage capacity.

Urban drainage and water quality models provide a way to represent these processes explicitly. They describe the hydraulic behaviour of sewer pipes, basins, and outlets, simulate where surcharge or flooding may occur under extreme events, and estimate pollutant transport within the system. By assigning typical pollutant concentrations to inflows (e.g. nitrogen, phosphorus, suspended solids), it becomes possible to test how NbS and alternative management options affect both hydraulic performance and water quality before discharge.

This modelling complements surface-based analyses (Flood Hazard – Pluvial stormwater mapping) by showing how the drainage network functions under stress, and how interventions such as additional storage or treatment can reduce flood risk and improve water quality. It therefore provides further evidence needed to integrate NbS into the Vollsmose renewal strategy.

|                         |                                                                    |          |                                                                                                   |
| ----------------------- | ------------------------------------------------------------------ | -------- | ------------------------------------------------------------------------------------------------- |
| **Dimension**           | **Indicator(s)**                                                   | **Unit** | **Purpose**                                                                                       |
| Drainage network load   | Peak discharge flow rate at critical nodes of the drainage network | m³/s     | Identify where and when the drainage system is overloaded and may benefit from mitigation systems |
| Pollutant concentration | Nitrogen (N), Phosphorus (P), Suspended Solids (TSS) in stormwater | mg/L     | Assess impact of runoff on receiving waters and performance of treatment NbS                      |

Table 5. Key indicators tracked – urban drainage and water quality modelling.

#### Data sources and tools

Drainage and water quality modelling requires, in addition to terrain and rainfall data already used for runoff mapping, a set of operational and utility datasets that describe the structure and functioning of the sewer system. These include pipe layouts, detention basins, outlet structures, and flow monitoring where available. Such information allows the construction of schematic hydraulic models that simulate surcharge, storage, and pollutant transport under heavy rainfall events.

To address the water quality dimension, typical inflow concentrations of pollutants such as nitrogen, phosphorus, and suspended solids are required. These values may be obtained from local monitoring programs, utility databases, or national environmental data portals. Where direct measurements are not available, literature-based default values are often used as proxies for urban stormwater.

In addition to basic data listed in the previous workflow, further specific data are needed to perform this kind of assessment. Because of the highly site-specific nature of urban drainage and water quality modelling, the datasets required do not have generic European counterparts. **This workflow can therefore only be implemented where detailed local utility and monitoring data are available.**

**At this stage, no local datasets are provided to test or reproduce this second workflow. Nevertheless, the methodology presented remains a valuable reference for applying the assessment in other urban areas where the required local data are available.**

|                                                                                                                       |                                                                                                                         |                                                                                                               |
| --------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| **Data type**                                                                                                         | **Source**                                                                                                              | **Role in workflow**                                                                                          |
| [Drainage Network - Vollsmose](https://data.arcadia-adaptation.eu/dataset/drainage-network-vollsmose)                 | Local utility (VandCenter Syd) or municipal databases                                                                   | Core structural input for hydraulic modelling: network topology, pipe diameters/slopes, detention volumes     |
| [Inflow Allocation Catchment](https://data.arcadia-adaptation.eu/dataset/inflow-allocation-per-catchment)             | Derived from high-resolution DEM + land cover (morphological delineation of sub catchments to nodes)                    | Connects surface runoff volumes to specific nodes; ensures consistency between runoff mapping and sewer model |
| [Water Quality Parameters - Vollsmose](https://data.arcadia-adaptation.eu/dataset/water-quality-parameters-vollsmose) | Local monitoring programmes (if available); otherwise, literature/default values (e.g. US-EPA SWMM manual, EU research) | Define pollutant inputs to simulate stormwater quality; allows testing of NbS impacts on loads                |
| [Operational Flow Data - Vollsmose](https://data.arcadia-adaptation.eu/dataset/operational-flow-data-vollsmose)       | Utility SCADA or monitoring stations (flow meters, water level gauges)                                                  | Calibration/validation of hydraulic simulations; verify surcharge, storage, pollutant routing                 |

Table 6. Context specific, further used data in stormwater management drainage system related workflow. Some datasets are proprietary and cannot be publicly distributed.

**Note:**

_In absence of local water quality monitoring data, suitable ranges for pollutant input parameters can be sourced from standard modelling references. The_ [_**SWMM 5.2 User Manual**_](https://www.epa.gov/system/files/documents/2022-04/swmm-users-manual-version-5.2.pdf)_**,** for example, provides_ [_indications_](https://swmm5.org/2017/11/06/epa-swmm-5-water-quality/) _on default build-up and wash-off functions as well as typical values for pollutant concentrations (rain, dry weather, initial system) and decay coefficients, clarifying required input fields, including inflow pollutant concentrations and decay rates._

_For urban catchment contexts,_ [_examples_](https://swmm5.org/2017/10/12/example-5-runoff-water-quality-for-swmm5-and-infoswmm-from-the-epa-applications-manual/) _using EMCs or exponential wash-off functions illustrate common implementations._

_If regional (e.g. Danish or Nordic-specific) data are needed, literature shall be searched (e.g._ [_**de Wit et al. 2020**_](https://oulurepo.oulu.fi/bitstream/handle/10024/28855/nbnfi-fe202101212289.pdf?sequence=1\&isAllowed=y)_**)** reports typical nitrogen and phosphorus concentrations in headwater catchments across the Nordic region._

For the simulation of sewer hydraulics and stormwater quality, dedicated urban drainage modelling platforms are required. Unlike surface runoff mapping, these tools represent explicitly the hydraulic behaviour of the sewer network, including pipe surcharge, storage in detention basins, and pollutant routing.

In this workflow, we mention some reference models which allows the schematic representation of catchments, nodes, conduits, and outlets, together with the assignment of inflow hydrographs and pollutant concentrations. They support both hydraulic calculations (e.g. flow, surcharge, water levels) and water quality simulation (e.g. nitrogen, phosphorus, suspended solids) under rainfall forcing.

These tools rely on (usually) georeferenced base data and standard GIS tools already introduced in the runoff mapping workflow for catchment delineation and spatial integration with other thematic layers. Their added value is in the dynamic simulation of hydraulic and quality processes within the sewer network, providing evidence to assess vulnerabilities and test NbS interventions in the Vollsmose renewal project.

|                                                                                                                         |                                                                                                                     |                                                                                                                                                                                                                                                                                                    |
| ----------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Tool**                                                                                                                | **Function**                                                                                                        | **Role in workflow**                                                                                                                                                                                                                                                                               |
| [**SWMM**](https://www.epa.gov/water-research/storm-water-management-model-swmm) **(EPA Storm Water Management Model)** | Open-source model for rainfall–runoff transformation, hydraulic routing, pollutant build-up and wash-off simulation | Provide the core environment to represent sewer hydraulics and stormwater quality. Allow users to test network performance under extreme rainfall, identify surcharge and storage issues, and evaluate how NbS and other mitigation measures reduce flooding and pollutant loads before discharge. |
| [**MIKE URBAN**](https://www.dhigroup.com/upload/campaigns/mike-urban-plus/MIKE-URBAN-Plus-highlight-flyer.pdf)         | Commercial software for detailed sewer network modelling, calibration with monitoring data, scenario testing        |                                                                                                                                                                                                                                                                                                    |

Table 7. Used tools and role in the workflow, when available a free similar alternative to proprietary solutions is provided.

#### Methodology

##### Step 1 - Data acquisition and preparation

The first step in network-based stormwater modelling is to assemble the datasets that describe both the physical infrastructure and the boundary conditions driving its operation. Sewer system geometry is required to define the hydraulic layout: pipes, nodes, manholes, detention basins, and outlets form the skeleton of the model. These elements are complemented by attributes such as pipe diameters, slopes, invert levels, and basin storage capacities, typically obtained from utility records or municipal databases (Figure 5).

Inflow allocation is derived from delineating sub catchments and connecting them to specific nodes of the network. This step ensures consistency with the runoff mapping performed earlier: surface runoff volumes generated on terrain and land cover maps are routed to the correct entry points of the drainage system.

![](../../.gitbook/assets/funen-lab1-vollsmose_image12.jpg)

Figure 12. The hydraulic sewage model network of the project area and beyond. In Vandcenter Syd, the software Mike+ is used to calculate complex dynamic rain events in order to locate bottlenecks in the system, as well as calculation of overflow discharges. Hydraulic models are a great tool that can assist early in the development stage.

**Note:**

_The definition of sub catchments for sewer inflows can follow different levels of detail depending on data availability. Where high-resolution terrain data are available, sub catchments can be delineated morphologically using the same topographic approach already introduced for the zero-dimensional runoff workflow. Alternatively, simplified methods may be applied, such as Thiessen polygons or simple GIS-based inference areas around network inlets, using the sewer node locations as the source points. This ensures consistency between surface runoff mapping and network-based simulations while keeping the delineation procedure adaptable to the available data._

Rainfall time series provide the primary input for the hydraulic simulations. For design events, synthetic storms of predefined duration and depth can be applied to test network response under critical conditions. For long-term analyses, however, continuous time series over several months can be used to capture the cumulative effects of repeated storm events, seasonal variability, and groundwater interactions.

Given the relatively small scale of most urban drainage studies (single neighbourhoods or sub-catchments), it is generally sufficient to rely on one or a few nearby meteorological stations. For example in Denmark, the Danish Meteorological Institute (DMI) provides access to [**Meteorological Observation Data**](https://opendatadocs.dmi.govcloud.dk/en/Data/Meteorological_Observation_Data) and **Climate Data** that have undergone quality control.

![](../../.gitbook/assets/funen-lab1-vollsmose_image13.jpg)

Figure 13. Image of synop station from DMI Meteorological Observation Data system, source DMI Open Data.

Data may be downloaded and prepared as time series (typical standard format like .csv) of hourly/sub hourly time steps depending on station data recording capabilities.

For water quality assessment, pollutant input parameters shall be prepared. These include typical concentrations of nitrogen, phosphorus, and suspended solids in stormwater inflows. When local monitoring data are missing, literature-based default values or regulatory guidelines may serve as proxies. In either case, pollutant inflows are assigned to sub catchments or specific nodes, depending on model requirements, enabling the model to simulate pollutant routing and treatment performance under heavy rainfall scenarios.

As a reference, Denmark provides open access to environmental monitoring data through the [**Kemidata portal**](https://kemidata.miljoeportal.dk/), which compiles information on chemical and ecological status of surface waters. Such datasets can serve as benchmarks for calibrating or validating simulated pollutant concentrations and for assessing whether stormwater treatment measures help meet water quality objectives. The following figure illustrates an example of surface water monitoring data available from Kemidata, which can be integrated into the analysis as an external point of comparison.

![](../../.gitbook/assets/funen-lab1-vollsmose_image14.png)

Figure 14. Example of surface water monitoring data available from the Danish Kemidata portal.

This structured preparation allows the transition from a purely terrain-based representation of stormwater to a full network model, where hydraulic loads, surcharge risks, and pollutant transport can be quantified in detail.

##### Step 2 – Model setup and run.

In the drainage and water quality workflow, the schematic representation of the sewer system is built from local utility datasets. Pipes, manholes, detention basins, and outlets are represented as nodes and links, while sub catchments are connected to the network through inflow locations. Rainfall time series, either rainfall scenarios or continuous observations, are then assigned to each sub catchment to generate inflows.

Hydraulic routing is usually performed by solving the Saint-Venant equations or simplified kinematic/dynamic wave formulations, depending on the modelling tool. This allows the simulation of surcharge, pressurised flow, and storage in detention basins. At the same time, pollutant loads (e.g. nitrogen, phosphorus, suspended solids) are assigned to inflows through build-up and wash-off functions or typical event mean concentrations. These pollutants are then routed with the water flow, enabling an evaluation of how volumes and concentrations evolve across the network and at the outlets (Figure 7).

The model setup requires careful parameterization of catchment properties, conveyance elements, and boundary conditions. Calibration against observed flow or level data, where available, is strongly recommended to ensure reliability. Once established, the model can be run under multiple rainfall scenarios to test both hydraulic performance and water quality outcomes of the network.

The following figures illustrate the conceptual modelling of an urban drainage network, including sub catchments, hydraulic conduits (pipes), and key junctions. For selected nodes or links, both hydraulic inflows and water quality parameters (e.g. Total Suspended Solids – TSS) can be simulated under different design or land-use scenarios. These visualisations, adapted from the SWMM manual, show how network models can assess stormwater volumes and pollutant loads, supporting the comparison between conventional infrastructure and Nature-based Solutions (NbS) in reducing peak flows and improving water quality.

**Replication example**

1. Obtain drainage network geometry, rainfall time series and sub-catchment information from the sources described above.
2. Delineate sub-catchments and connect them to specific nodes in the drainage network.
3. Import the network geometry and assign rainfall inputs to each sub-catchment.
4. Assign pollutant input parameters (e.g. nitrogen, phosphorus and suspended solids) where required.
5. Run the hydraulic and water quality simulation.
6. Extract indicators such as peak discharge flow rates, water levels and pollutant concentrations at selected nodes and outlets.
7. Compare baseline and NbS scenarios using the same indicators.

##### Step 3 – Analysis and interpretation

The results of the drainage and water quality simulations provide quantitative information on how the system responds to rainfall events. Hydraulic outputs such as flow rates, water levels, and surcharge frequencies at critical nodes indicate where the sewer system is most vulnerable to overload. These metrics can be used to identify bottlenecks in the network and to prioritise locations where additional storage, increased pipe capacity, or NbS interventions may be most effective.

On the water quality side, pollutant concentrations and loads (e.g. nitrogen, phosphorus, suspended solids) at outlets or detention basins highlight the potential impact on receiving waters. By comparing results under different rainfall scenarios or land-use conditions, the model can show both the magnitude and timing of pollutant discharges, supporting the design of measures for stormwater treatment. A direct comparison between baseline and NbS scenarios is performed by extracting key indicators at selected nodes and outlets. For example, peak discharge reductions and changes in pollutant concentrations are calculated and used to assess the effectiveness of NbS measures in improving both hydraulic performance and water quality.

Interpretation should therefore focus on linking hydraulic stress points and pollutant loads to planning and management decisions. This may involve ranking vulnerable nodes, estimating exceedance probabilities, or assessing the reduction of pollutant export achieved by NbS. When combined with GIS-based overlays of land use or sensitive receptors, the results provide an integrated basis for decision-making on flood mitigation and water quality improvement in urban environments.

_For example, results may show that a critical junction in the sewer system experiences surcharging once every two years under a 20-year return period storm, or that installing a detention basin reduces peak flow at node x by 25%. Similarly, simulations may indicate that average TSS concentrations at the outlet decrease from 90 mg/L to 60 mg/L when green infrastructure is introduced in upstream sub catchments. Such indicators make it possible to quantify both hydraulic and ecological benefits of proposed interventions, supporting their prioritisation in the planning process._

**Note:**

_Model outputs such as node surcharge or overflow volumes can be directly exported and visualised in a GIS environment. By mapping critical nodes with associated overflow volumes, it is possible to highlight areas of recurrent flooding risk and identify priorities for intervention. This type of representation supports decision-making by linking hydraulic model results to spatial planning, for example by locating where NbS measures (e.g. local retention, infiltration areas, or disconnection of impervious surfaces) could be most effective in mitigating surcharges._

_The figure below illustrates such an application: sewer nodes are coloured according to the maximum overflow volume computed during the simulation, providing a spatially explicit overview of critical locations in the drainage system._

![](../../.gitbook/assets/funen-lab1-vollsmose_image15.png)

Figure 15. Level of Service of the sewer system, displayed in the WebGIS platform.

**Level of Service 2025 Data**\
🔵 T < 5 years: Surface flooding (separate stormwater system)\
🔴 T < 2 years: Water level less than 1.5 m below ground level (combined sewer system)\
🟠 T < 10 years: Surface flooding (combined sewer system)\
**Level of Service 2022 Data**\
🔵 T < 5 years: Surface flooding (separate stormwater system)\
🔴 T < 2 years: Water level less than 1.5 m below ground level (combined sewer system)\
🟠 T < 10 years: Surface flooding (combined sewer system)

**Example: Observed Phosphorus Concentrations in the Vollsmose Water System**

To support the selection of water-quality indicators, phosphorus concentrations were measured at multiple locations within the Vollsmose lake, wetland and detention-basin system. Monitoring points included detention basins, interconnected lakes and the wetland area, thereby covering a range of hydrological conditions within the study area. These measurements provide an example of the type of field data that can be used to support water-quality assessments of NbS.

![](../../.gitbook/assets/funen-lab1-vollsmose_image16.png)

Figure 16. Monitoring locations used for water-quality assessment within the Vollsmose lake, wetland and detention basin system.

The monitoring results showed considerable spatial variation in phosphorus concentrations across the system, indicating differences in nutrient retention, residence times and local environmental conditions. Some locations exhibited elevated phosphorus concentrations, while lower concentrations were observed at other monitoring points, illustrating the importance of local hydrological processes and retention mechanisms for water quality.

The observed phosphorus concentrations demonstrate the relevance of nutrient-related indicators when assessing the water-quality performance of NbS interventions. In future applications of the workflow, phosphorus concentrations or loads at selected outlets can be compared between baseline and NbS scenarios using the same rainfall event and model setup. A reduction in phosphorus concentration would indicate enhanced nutrient retention and improved water-quality performance of the proposed intervention.

|                       |      |                                                                     |
| --------------------- | ---- | ------------------------------------------------------------------- |
| Indicator             | Unit | Application in NbS assessment                                       |
| Total phosphorus (TP) | mg/L | Assessment of nutrient retention and eutrophication potential       |
| Phosphate (PO₄-P)     | mg/L | Assessment of bioavailable phosphorus in the receiving water system |

Table 8. Example of water-quality indicators supported by field observations

![](../../.gitbook/assets/funen-lab1-vollsmose_image17.png)

Figure 17. Observed phosphorus concentrations at monitoring locations across the Vollsmose water system.

##### Step 4 – Testing of measures.

In this final step, the drainage and water quality model are used to evaluate the performance of Nature-Based Solutions (NbS) that have been identified for the Vollsmose renewal project. The focus is on solutions that both mitigate flooding and improve water quality, while also contributing to ecological and urban liveability goals.

Stormwater retention and storage structures, such as detention basins or green areas, can be introduced into the network schematics to absorb peak inflows and delay discharges. By re-running the hydraulic simulations with these features activated, differences in surcharge volumes at critical nodes and reductions in peak flow rates can be quantified.

In parallel, treatment-oriented NbS, such as vegetated retention areas or biofiltration units, can be represented as additional storage nodes with pollutant removal functions. This allows the model to simulate reductions in nitrogen, phosphorus, and suspended solids at the outlets, providing insight into the contribution of NbS to water quality improvements.

Where shallow groundwater is a concern, measures that enhance infiltration or relieve pressure on the drainage system can also be tested, though their representation depends on available data and tool capabilities.

The effectiveness of these measures can be assessed by comparing key indicators from baseline and intervention scenarios, including:

* peak discharge flow rate at critical nodes,
* pollutant concentrations (N, P, TSS) at selected outlets,
* and overall stormwater retention volumes.

By systematically applying Steps 2 and 3 to both baseline and NbS-enhanced scenarios, the workflow provides evidence of how NbS can reduce flood risk, lower pollutant loads, and generate co-benefits for habitat creation and urban resilience.
