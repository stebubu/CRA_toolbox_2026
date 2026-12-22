# Funen - Lab 2 - Vejrup

### Region5 - Innovation Lab 2- Vejrup river catchment: NbS for coastal flood mitigation

### Introduction and Objectives of the Climate Risk Assessment

#### Regional context.

Denmark is a low-lying and relatively flat country, with a total land area of approximately 43,000 km² and a highest natural elevation of only about 171 m above sea level. The country comprises more than 400 islands and has an exceptionally long coastline of approximately 7,300 km relative to its land area. Consequently, no location in Denmark is more than about 50 km from the sea (Danmarks Statistic)

These geographical characteristics make Denmark particularly exposed to coastal flooding and erosion. Climate change is expected to result in rising sea levels and more severe storm-surge events, increasing the risk of flooding and erosion in low-lying coastal areas. Coastal flooding and protection are therefore major components of Danish climate-adaptation planning ([National climate adaptation plan](https://klimatilpasning.dk/kommuner-og-forsyning/national-klimatilpasning/nationale-planer-og-strategier))

The Danish Meteorological Institute projects a mean sea-level rise of approximately 0.1–0.6 m by the end of the century under a low-emission scenario (RCP2.6), and 0.3–0.9 m under a high-emission scenario (RCP8.5).

Parallel, the habitat directive and water framework directives at national level are setting ambitious goals for the country such as redirect at least 30% of the Danish territory to natural habitats, and improve the water quality to a GES towards 2030.

It is therefore that a new Danish ministry ([**Ministry for the green transition**](https://mgtp.dk/groent-danmark/english-a-greener-denmark)) was created. This ministry should align the three political agendas, and its goals and measures to achieve all three purposes within the given time and budget.

In this regard, a recent study by Canal-Vergés et al. 2025, highlights that 76 out of 98 municipalities in the country would be affected by permanent marine flooding by 2070 (\~18000 ha) and 2120 (\~73000 ha). The study also shows that the single most affected land use are coastal wetlands with \~ 14 and 45 % losses compared to current status due both permanent flooding and coastal squeeze. Furthermore, this study also highlights that at present, \~14% of the current coastal wetlands are already placed behind coastal protection structures such as dikes and pumping stations. Hence coastal meadows was suggested as a potential NBS to palliate climate related coastal flooding. However, there are only a few studies that have measured the effect of coastal meadows as a climate adaptation tool. The coastal meadow mechanism to help climate adaptation is coastal vertical raise. Some Danish studies from the western Danish coast have shown that at best coastal meadows can accumulate soil at a rate of 0,4 compared to 1 for sea level rise. This vertical accumulation rates expected to be smaller for the inner Danish waters, Ex. Odense fjord, in Funen, where our pilot site, Vejrup river catchment is located.

The [Vejrup river catchment](https://www.sdu.dk/en/forskning/arcadia/about-arcadia/arcadia-in-funen/lab2), located in eastern Funen within [Odense](https://english.odense.dk/) and Municipality (with smaller parts in [Kerteminde](https://en.wikipedia.org/wiki/Kerteminde_Municipality) and [Faaborg-Midtfyn](https://www.fmk.dk/)), is mainly exposed **to coastal flooding from Odense Fjord**.

The area north of Kerteminde road is undergoing major land-use transitions: agricultural land is being converted into industrial areas, while low-lying coastal zones are designated for extensive agriculture, wetland and salt marsh restoration. In a historical context, large areas of Odense fjord, including some of the territory of Vejrup river catchment, were marine territory drained and digged in during the 1800s. Hence, some of the territory at the end of Vejrup river catchment is old seabed, that have been used for agricultural purposes ever since it was drained.

Municipal climate adaptation strategies, as set out in the [**Odense Climate Adaptation Plan**](https://www.odense.dk/byens-udvikling/klima/klimatilpasning/klimatilpasningsplan) (Figure 1), evaluated the possibility of the withdrawal of coastal protection up to the Kerteminde road. This retreat strategy is promoted within the framework of the [**Ministry for the green transition**](https://mgtp.dk/groent-danmark/english-a-greener-denmark) and is intended to create space for restored wetlands and salt marshes. These measures are expected to mitigate coastal flooding, reduce nutrient runoff to the fjord, and support biodiversity.

![](../../.gitbook/assets/funen-lab2-vejrup_image1.png)

Figure 1 - Climate risk assessment map from Odense Municipality climate adaptation plan 2024.

This approach reflects a broader institutional shift toward adaptive land-use planning, where flood risk management, ecosystem restoration, and urban development are coordinated to reduce **coastal squeeze**, improve biodiversity and cut CO₂ emissions, while providing multiple benefits for local communities and ecosystems. Meanwhile, we evaluate the possibility to retrieve back to the marine territory areas increasing that way the shallow marine habitats.

#### Scope of the tutorial.

This tutorial describes a replicable Climate Risk Assessment (CRA) workflow for the coastal distribution of Vejrup river catchment, addressing coastal flood hazards caused by sea level rise and storm surges. The workflow uses high-resolution elevation data, storm surge scenarios, coastal flood simulations, and land-use information to map current and future inundation zones.

The approach supports local adaptation planning by testing both nature-based and traditional solutions identified in the catchment, such as wetland restoration, salt marsh creation, and coastal protection structures. These interventions are assessed for their capacity to reduce inundation extent and depth while enabling sustainable land-use transitions. Designed for transferability, the tutorial combines national datasets with open European sources, allowing replication in other coastal lowlands facing similar risks.

**Disclaimer**

This tutorial is intended as a general workflow example and does not replace software-specific documentation (e.g., GIS, hydrological, or coastal modelling tools user/technical manuals). Users should already be familiar with the relevant geospatial data formats, data pre-processing techniques, and modelling concepts applicable to flood hazard assessment, as well as with the specific input/output requirements and run functionalities of the modelling software before attempting to replicate this workflow.

#### CRA objectives.

The CRA for the Vejrup river catchment aims to:

* Identify areas exposed to **coastal flooding** from sea level rise and storm surges under different return periods and climate projections.
* Map inundation zones using high-resolution topography and coastal flood simulations to assess the extent and depth of flooding.
* Highlights were **coastal reclamation**, **wetland restoration** and **salt marsh creation**, together with coastal protection structures, can reduce flood risk.
* Support **municipal planning** by linking flood hazard maps with land-use strategies and by indicating zones suitable for business development or nature restoration.
* Provide a spatial basis for assessments of **economic damage** as well as **ecosystem services**, moving from hazard mapping toward damage-based evaluation. _In this tutorial, this component is addressed only at a qualitative level through overlay of land-use with flood maps._

#### Intended users.

The CRA results are primarily addressed to **municipal planners and officers** in Odense, Kerteminde, and Faaborg-Midtfyn, who are responsible for integrating flood risk into land-use and climate adaptation strategies. They are also relevant for regional decision-makers engaged in frameworks such as _the_, where spatial strategies for adaptation are evaluated.

Stakeholders involved in the ongoing **land-use transition**—such as the conversion of agricultural land into wetlands, salt marshes, or commercial districts—can use the outputs to guide interventions and assess their feasibility. In addition, **civil protection services** and **infrastructure managers** benefit from **hazard maps** that identify vulnerable assets and support the prioritisation of protective measures.

### Flood Hazard – coastal.

#### Description and context

The Vejrup river catchment is mainly exposed to coastal flooding from Odense Fjord, driven by sea level rise and storm surges. Large low-lying areas south of Kerteminde road are particularly vulnerable and have been designated for restoration into wetlands and salt marshes under the **Odense Climate Adaptation Plan**.

Coastal flood events threaten agricultural land, planned commercial districts, and critical infrastructure, with risks expected to increase under projected climate scenarios (IPCC RCP 8.5).

To address these challenges, local strategies promoted through [**The ministry of the green transition**](https://mgtp.dk/groent-danmark/english-a-greener-denmark) envisage the withdrawal of coastal protection to Kerteminde road and the use of nature-based solutions—such as wetland and salt marsh creation—combined with structural defences where necessary ([Odense fjord coastal council 2024](https://odensefjordsamarbejdet.dk/wp-content/uploads/2024/09/Analyser-og-anbefalinger-Kystvandraadet-for-Odense-Fjord.pdf), Figure 2). The overall aim for the entire catchment area leading to Odense fjord, is to “make room for nature facing the fjord,” substituting or moving backwards current coastal protection structures (dikes) to supporting coastal wetlands which are at climate risk due to sea level rising and coastal squeeze. These habitat will only partly compensate the sea level rise, hence will not result as cost effective as the current coastal protection (grey infrastructure, dikes), however while adding some coastal protection compare to other human uses such as agricultural land etc, these habitat will also contribute to an increase in biodiversity, nutrient retention, and CO₂ reduction.

In a previous project, a large consortium “Odense fjord sammerbejder”**(Odense Fjord Cooperation, OFS)**, evaluate potential solutions to include NBS to solve the eutrophication problems affecting Odense fjord (Figure 2), addressed by the WFD in Funen (Kystvanråd 2023, Miljøstyrelsen 2024).

**OFS** is a local, cross-sector partnership established to improve the ecological condition of Odense Fjord. The cooperation brings together **18 partners** representing municipalities, research institutions, agricultural organisations, environmental NGOs, utilities and private companies. This broad composition is intended to integrate scientific knowledge, local experience and stakeholder interests in the development and implementation of measures for the fjord and its catchment.

The partnership follows an **evidence-based and locally anchored approach**, working both within the fjord and throughout its catchment. Its activities include identifying and reducing nutrient pressures, catchment and land-use planning, developing and evaluating mitigation measures, and implementing marine and coastal restoration projects. The cooperation also provides an organisational platform for research and demonstration projects, including **ARCADIA**, and is closely involved in the local Coastal Water Councils (_Kystvandråd_) for Odense Fjord.

A central principle of Odense Fjord Samarbejdet is that solutions to the fjord's environmental challenges should be developed using **local data and knowledge**, while supporting the objectives of national water management and the EU Water Framework Directive. This enables measures to be considered across the land–sea continuum rather than addressing the fjord and its catchment as separate systems.

The Odense Fjord Coastal Water Council developed different scenarios to identify alternative pathways for achieving the ecological targets for the fjord (Figure 2). The scenarios were based on **catchment-scale GIS analyses combined with nutrient-load calculations and modelling**, allowing measures to be spatially targeted and their expected reductions in nitrogen (N) and phosphorus (P) loads to be estimated.

**Scenario 1** focused on reducing diffuse nutrient losses from agriculture through land-use change and nature-based measures, identifying approximately **6,700 ha of potential new wetlands** strategically located to intercept nutrient transport from the catchment to the fjord. **Scenario 2** targeted point-source inputs by improving **wastewater treatment**, particularly during the ecologically critical spring–summer period (April–September), with proposed effluent targets of approximately **3.0 mg TN/L and 0.20 mg TP/L**. Together, the analyses illustrate how spatially targeted catchment measures and improved point-source treatment can complement each other in reducing nutrient pressure on Odense Fjord (Kystvandrådet for Odense Fjord, 2023; Miljøstyrelsen, 2024).

These scenarios introduce **wetland restoration as a Nature-Based Solution (NbS)** for addressing environmental pressures in the Odense Fjord catchment. In the present assessment of **Vejrup Å**, however, the analysis is narrowed to the **coastal part of the catchment** and specifically to **coastal wetlands**, rather than considering all wetland types. While the primary objective of the Kystvandråd analysis was to identify measures for **reducing nutrient loads to Odense Fjord**, the present study applies a similar spatially based methodology with a different primary focus: **adaptation to sea-level rise and increasing coastal flooding**. The analysis therefore explores where coastal wetlands could be restored or allowed to migrate inland as an NbS, while considering their potential to provide multiple co-benefits, including nutrient retention, biodiversity enhancement, carbon storage, and coastal flood mitigation.

![](../../.gitbook/assets/funen-lab2-vejrup_image2.png)

Figure 2 - Wetland restoration maps for wetland scenario 1\* and 2\*\*. Note that the two layers are overlapping, and wetland scenario 2 is slightly smaller than wetland scenario 1.

\*Scenario 1: Conversion of all croplands to extensive grassland (6.700 ha new wetlands)

\*\*Scenario 2. Conversion of all land uses except for urban land within the floodplain delineated by QSWAT+ to wetlands.

This tutorial therefore focuses on the workflow for assessing coastal flooding, mapping hazard zones, and exploring suitability and cost effectiveness of introducing coastal wetlands instead of grey infrastructure (dikes) in reducing inundation extent and depth in Vejrup river catchment.

| **Dimension**                                                                                                                  | **Indicator(s)**                                                                                                                                                                                                                                                                           | **Unit**                                         | **Purpose**                                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| Flood extent & water depth                                                                                                     | Flooded area and maximum water depth under a dike removal scenario compared to the current baseline under current climate conditions. Water depth also provides the basis for typical damage assessment, which in this tutorial is only mentioned qualitatively and not developed further. | Ha, m                                            | Identify flood-prone zones, quantify severity, and classify exposure levels                                            |
| Flood damage (qualitative)                                                                                                     | Exposure of different land-use categories to flooding; potential damage estimated either as flooded area by land-use class.                                                                                                                                                                | Ha by land-use type, or qualitative damage class | Provide a first approximation of potential damages and support integration with external economic models               |
| Extension of coastal and marine habitats (losses created by coastal squeeze, or coastal protection structures), (quantitative) | Area of coastal and marine habitats.                                                                                                                                                                                                                                                       | Ha                                               | Provide a first approximation of potential areas viable to restore or allowed horizontal migration of coastal habitats |
| Status of coastal and marine habitats (Semi-quantitative)                                                                      | Ecosystem services (biotic, abiotic and cultural) \*                                                                                                                                                                                                                                       | \*                                               | Provide with non economic incentives associated to the performance of the implemented habitat                          |

Table 1 – key indicators tracked-Flood Hazard. \* A full list of the specific indicators used to evaluate ecosystem services is provided in the Appendix 1.

#### Data sources and tools

Flood risk and Natural capital assessment in the Vejrup river catchment is based on high-resolution topography, hydrological forcing, and land-use datasets provided by national authorities. The same method can be used with complementary data sets, to run climate scenarios, such as storm surge scenarios, or increase sea level rises in a given time period. These datasets allow the simulation of coastal and inland flooding under current and projected conditions. Where local datasets are not available, equivalent open European sources can be used to ensure transferability of the workflow to other regions.

| **Data type**                                                                                                                                               | **Source (national)**                                                                                                                           | **Role in workflow**                                                                                                                               | **Open/EU alternative**                                                                                                                                                                                                                                                                                                                                                                                                                           |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Digital Terrain Model (DTM)](https://data.arcadia-adaptation.eu/dataset/digital-terrain-model-dtm-vollsmose)                                               | [Dataforsyningen](https://dataforsyningen.dk/data/danmarks-hjdemodel--quick-dhm) (note you will need to create a user profile to download data) | Elevation base for flood modelling; identifies depressions and flow paths                                                                          | Copernicus DEM - Global and European Digital Elevation Model [(open – raster 30m, 10m for selected users)](https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/collections-description/COP-DEM)                                                                                                                                                                                                        |
| Local DEM model                                                                                                                                             | Local monitored data                                                                                                                            | Drone based DEM model used to calibrate the National DTM model at local scale                                                                      |                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| [Storm Surge and Sea Level Rise - Vejrup Å Catchment](https://data.arcadia-adaptation.eu/dataset/storm-surge-and-sea-level-rise-vejrup-a-catchment)         | Local/national studies, IPCC RCP scenarios (variable return periods 5, 10, 20, 50, 100 and climate projections)                                 | Defines marine flooding scenarios under current and climate change                                                                                 | Copernicus Climate Dat store [Climate indicators for Europe from 1940 to 2100 derived from reanalysis and climate projections](https://cds.climate.copernicus.eu/datasets/sis-ecde-climate-indicators?tab=overview) [Global sea level change indicators from 1950 to 2050 derived from reanalysis and high resolution CMIP6 climate projections](https://cds.climate.copernicus.eu/datasets/sis-water-level-change-indicators-cmip6?tab=overview) |
| [Hydrological Adaptation Structures - Vejrup Å Catchment](https://data.arcadia-adaptation.eu/dataset/hydrological-adaptation-structures-vejrup-a-catchment) | [ArealDataDanmark](https://arealdata.miljoeportal.dk/datasets/urn:dmp:ds:kystbeskyttelsesanlaeg)                                                | Representation of dikes, pumping stations, and barriers in models                                                                                  | None (site-specific)                                                                                                                                                                                                                                                                                                                                                                                                                              |
| [Building footprints](https://data.arcadia-adaptation.eu/dataset/building-footprints-vollsmose)                                                             | GeoDanmark                                                                                                                                      | Exposure analysis; identification of at-risk assets                                                                                                | OpenStreetMap building layer ([vector, global)](https://osmbuildings.org/)                                                                                                                                                                                                                                                                                                                                                                        |
| Land [use](https://data.arcadia-adaptation.eu/dataset/land-use-vollsmose) / land cover                                                                      | GeoDanmark                                                                                                                                      | Classification of flood-prone areas by land-use category for exposure and Damage assessment                                                        | Copernicus [Urban Atlas](https://land.copernicus.eu/en/products/urban-atlas) [CLCplus Backbone](https://land.copernicus.eu/en/products/clc-backbone)                                                                                                                                                                                                                                                                                              |
| Vegetation maps                                                                                                                                             | Local monitored data                                                                                                                            | Vegetation diversity mapping through combined drone flights (100 m) and monitoring of individual transects (for callibration/validaton of the map) |                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Flooded area (summer & spring)                                                                                                                              | [Klimadatastyrelsen](https://datavejviser.dk/katalog/klimadatastyrelsen/18c8474d-0bef-4807-95d6-b9911a324503)                                   | Orthophoto images series of spring and summer from 1999 to now                                                                                     |                                                                                                                                                                                                                                                                                                                                                                                                                                                   |

Table 2 – used data, an alternative dataset to replicate the assessment outside the study area, when available

**Storm surge and Climate change effects**

_To use this method in different climate change scenarios, storm surge scenarios can be selected following the IPCC 8.5 climate forecast for a return period of 5, 10, 20, 50 and 100 years in 2022 and 2100. The sea level rise (in cm) is estimated for each scenario in the following table:_

![](../../.gitbook/assets/funen-lab2-vejrup_image3.png)

Table 3 - Overview of storm surge data applied for risk assessment.

**The flood hazard and Natural capital workflow** for the Vejrup river catchment relies on a combination **of GIS platforms and flood modelling tools** (Table 4). GIS software provides the core environment for integrating elevation, land-use, and exposure datasets, producing flood maps and supporting spatial analysis.

For the simulation of coastal flooding from storm surge and sea level rise, both proprietary and open-source tools can be used.

One of the consequences of the flooding risk, combining with the

The choice of tool depends on data availability, licensing, and the level of detail required, but in all cases the outputs include flood extent and depth maps that support municipal adaptation planning and evaluation of mitigation measures.

| **Tool**                                                             | **Type**                                  | **Role**                                                                                                                                                                                                                                                |
| -------------------------------------------------------------------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [QGIS](https://qgis.org/)                                            | Open                                      | Core environment for GIS analysis, map production, overlay of hazard and exposure layers                                                                                                                                                                |
| [KAMP](https://kamp.klimatilpasning.dk/)                             | Open (only available in Danish territory) | Assess climate-related risks, particularly flooding, and identify potentially affected b uildings, infrastructure and land uses. It supports climate adaptation planning by providing information on exposed assets and their estimated economic value. |
| [Scalgo Live](https://scalgo.com/)                                   | Proprietary                               | Simulate surface water dynamics and map flood-prone areas across the catchment                                                                                                                                                                          |
| [Maptionnaier](https://www.maptionnaire.com/industry/ppgis-research) | Propietary                                | Program designed to create and share surveys. Assess cultural services.                                                                                                                                                                                 |
| [SaferPlaces](https://saferplaces.co/)                               | Proprietary                               | Simulate surface water dynamics and map flood-prone areas across the catchment, include damage model                                                                                                                                                    |
| [ANUGA](https://anuga.anu.edu.au/)                                   | Open                                      | Open-source hydrodynamic model for simulating coastal inundation (storm surge, tsunami, wave run-up).                                                                                                                                                   |

Table 4 – used tools and role in the Coastal Flood Hazard workflow, when available a free similar alternative to proprietary solutions is provided.

In the living lab 2, for Funen, Denmark the three tools used were:

Scalgo live, Kamp and QGIS

A brief description the tools and their capabilities is provided in Annex 1

#### Methodology

##### Step 1 - Data acquisition and preparation

High-resolution LiDAR-based DEM (0.4 m, Figure 3) from national geoportal forms the base for flood simulations. Coastal protection features (dikes, pumping stations) and building footprints from the same source may be added to refine topography and catch actual status.

**Note on DEM resolution.**

When using very high-resolution LiDAR DEMs (e.g. 0.4 m), the data can become too heavy for hydraulic modelling. A practical solution is to down sample to 1–2 m resolution, which is still reasonable for flood modelling. This can be done through mosaicking and resampling in GIS software (e.g. QGIS) or by using command-line tools such as GDAL. For example:

```
gdalwarp --config GDAL_NUM_THREADS ALL_CPUS -r bilinear -tr 1,2 1,2 -t_srs EPSG:25832 -co COMPRESS=LZW -co BIGTIFF=YES -co PREDICTOR=2 c:/folder1/*.tif c:/folder1/mosaic.tif
```

For further reference, see the GDAL [_gdalwarp documentation_](https://gdal.org/en/stable/programs/gdalwarp.html).

![](../../.gitbook/assets/funen-lab2-vejrup_image4.png)

![](../../.gitbook/assets/funen-lab2-vejrup_image5.png)

![](../../.gitbook/assets/funen-lab2-vejrup_image6.jpg)

Figure 3– example of Lidar DTM along the coast of Vejrup river from GeoDanmark geoportal (full resolution A, B) compared to satellite map (C), without (A) and with (B) filtering obstacles such as buildings and trees. Underwater topography is not represented.

High-resolution LiDAR-based DEM (0.4 m) from SDFI provides the elevation base for coastal flood simulations. In Odense Fjord, large areas are protected by coastal defence structures, particularly dikes. Many of these areas correspond to former marine environments that have been drained and reclaimed for other land uses, despite remaining at elevations below present-day sea level. To remove anthropogenic barriers, **dikes can be modified or removed** from the terrain model in SCALGO, thereby restoring the former hydrological connection between the reclaimed areas and the sea. **SCALGO** can then be **re-run** using the **modified terrain model under present-day sea level** or alternative future sea-level and storm-surge scenarios. For each scenario, the model identifies low-lying areas hydrologically connected to the sea, providing an estimate of the potential extent and depth of coastal flooding. As the standard SCALGO **sea-level analysis** is static and does not account for the duration or dynamics of water movement, the resulting maps represent **potential inundation rather than a fully hydrodynamic simulation**. Hydrological forcing is defined by **storm surge and sea level rise scenarios** following IPCC RCP 8.5 for 2022–2100, with return periods of 5, 10, 20, 50, and 100 years (Table 3). These scenarios set the boundary conditions for marine inundation.

**Land-use layers** (agriculture, urban, restoration areas), together with building footprints, municipal planning data, and locally monitored data are added in GIS to represent ongoing conversions into business districts or nature restoration (wetlands and salt marshes) and actual “ante operam” status.

**Coastal protection structures** such as dikes and levees, along with critical infrastructure, must also be included in the model.

Where no ready-to-use geospatial layers exist, these features can be digitized manually in GIS or in SCALGO live, to ensure that protective capacity is correctly represented in the flood simulations.

Depending on the platform, they may also be overlaid directly onto the DEM, with the exact format adapted to the input requirements and capabilities of the chosen flood simulation tool.

##### Step 2 – Model setup and run.

The coastal flood model is configured using the prepared DEM, storm surge levels, and sea level rise increments. Using the flood modelling tool of choice (Table 4), storm surge return periods (e.g. 5, 10, 20, 50, 100 years) ,eventually worsened to consider sea level rise projections in climate change conditions (Table 3),are combined to delineate areas below the water thresholds (Figure 4)

Building footprints, land-use layers, and coastal protection structures are integrated in the simulation to ensure that exposure and defences are correctly represented. However we are running a present scenario, with a modified terrain, as explained above.

Model outputs typically include raster-vector classified flood maps by depth range (e.g. <25 cm, 25–50 cm, 50–100 cm, >100 cm) and by return period (Figure 4, Figure 5) showing inundation extent and water depth:

These maps allow a first evaluation of coastal flood hazard, and flooded area and they form the basis for the subsequent overlay with land use and planning data in step 3.

![](../../.gitbook/assets/funen-lab2-vejrup_image7.png)

Figure 4 – example of large, flooded area with 10 cm marine water by a 100-year storm surge in 2100 within the broader Odense Fjord area considered in the No-Dike scenario (Step 4).

![](../../.gitbook/assets/funen-lab2-vejrup_image8.jpg)

![](../../.gitbook/assets/funen-lab2-vejrup_image9.jpg)

Figure 5 – example of detailed coastal flood inundation model at Vejrup river with the present coastal barriers, for actual (T100, 1,72 m a.s.l. ) and projected (T100 2100, 2,52 m a.s.l. ) surge conditions. The Vejrup coastal area is also the focus of the detailed ecosystem services assessment (Appendix 1).

![](../../.gitbook/assets/funen-lab2-vejrup_image10.png)

Figure 6 - Workflow to obtain flood risk map using one of the flood models listed in Table 2

##### Step 3 – Analysis and interpretation

Flood extent and depth maps generated in Step 2 are imported into GIS for post-processing and interpretation. The results are overlaid with land-use layers, municipal planning zones, and building footprints combined with local monitored data to identify which categories of land and infrastructure are most affected under different storm surge scenarios.

The classification of flood depth ranges (e.g. <10 cm) supports the identification of vulnerability hotspots. By intersecting hazard outputs with agriculture, commercial areas, residential zones, and planned restoration sites, it is possible to estimate which surfaces and assets are exposed and also generate simple spatial statistics as the key indicators mentioned in Table 1.

Alternatively, in Denmark, the state created the public tool Kamp (Figure 7), which facilitates the automatic estimate of affected infrastructure, natural protected areas etc. Using all the data described above.

![](../../.gitbook/assets/funen-lab2-vejrup_image11.png)

![](../../.gitbook/assets/funen-lab2-vejrup_image12.jpg)

Figure 7– example of impact evaluation of human infrastructure using KAMP. A shows the overall flooding impact at projected (T100 2100, 2,52 m a.s.l. ) surge conditions in Vejrup river end catchment. B shows a close up of the area shown in pink in A, where it is specified that 3,8 km of road, 6 buildings with basement and 449 buildings without basement would be affected in the described scenario. From the predicted 455 affected buildings, 152 are registered housing.

In this tutorial, using GIS tools, a full damage model is not implemented. However, the analysis provides a **qualitative assessment of potential flood damage**, based on the overlap between flood maps and land-use categories equivalent to that shown with Kamp. This forms the basis for future extensions where depth–damage curves could translate hazard into economic loss estimates in other countries.

The ecosystem service assessment was conducted using QGIS. The inundation areas obtained from SCALGO for both current conditions and the dike-removal scenario were exported to QGIS and integrated with land-use layers and available monitoring data. These datasets were used to assess relevant biotic and abiotic ecosystem services. In the dike-removal scenario, areas currently used as agricultural land that become hydrologically connected to the sea and potentially suitable for the development of coastal wetlands were identified. The ecosystem services potentially provided by future coastal meadows were then compared with those associated with the current agricultural land use. Potential areas for coastal meadow development were identified along the entire Odense Fjord coastline. In contrast, the detailed baseline assessment of current land uses and their associated ecosystem services was restricted to the Vejrup Å study area.

**Note: damage assessment.**

_Note all modelling suites can be complemented with damage estimation modules. These typically require intersecting flood hazard outputs (e.g. water depth rasters) with asset value layers and applying water depth–damage curves. This can be performed, when not embedded in the flood assessment tool, separately within the GIS environment or via external models._

_For a more advanced implementation of this methodology, including regionalized vulnerability functions, see for example:_

**Cost-benefit analysis of coastal flood defence measures in the North Adriatic Sea**

Amadio, M., Essenfelder, A.H., Bagli, S., …Mysiak, J., Roberts, S.\
_&#x4E;atural Hazards and Earth System Sciences_, 2022, 22(1), pp. 265–286, [https://doi.org/10.5194/nhess-22-265-2022](https://doi.org/10.5194/nhess-22-265-2022)

The nature-based **solution considered here is the potential restoration of coastal meadows** through the removal of coastal protection structures and the re-establishment of marine connectivity.

The following **No-Dike scenario (Step 4) provides a before/after comparison** of flooded areas across the entire Odense Fjord, identifying areas potentially suitable for wetland restoration, rather than quantifying actual restored habitats or their flood attenuation effects.

This fjord-wide assessment should be distinguished from the preceding flood-hazard analysis, which also considers future storm-surge conditions in Vejrup, and from the more detailed **ecosystem services assessment,** conducted specifically in the Vejrup coastal area and presented in **Appendix 1**.

##### Step 4 – NbS Assessment (No-Dike scenario)

This scenario builds **on the removal of all coastal protection structures around Odense fjord** (both dikes and pumping stations), under current sea level conditions. The scenario estimates the **fate of the coastal territory after the removal of dikes and implementation of a natural hydrology**, both permanent flooding and tidal flooding. This scenario also evaluated the potential effect of this new hydrology to the existing **coastal meadows around Odense fjord**. For this specific exercise, both SCALGO live, KAMP and QGIS were used. The Original DEM model, 0,4 cm, was simplified to a 1m grid to improve computational time. Although some accuracy was lost due to this simplification, it was estimated that the lack of dynamic hydrodynamic modelling in the fjord areas brings higher degree of accuracy. Hence, this analysis can only be taken as a rough **screening of the potential effects of dike removal in Odense fjord.** When planning local actions, a dynamic model to accurately predict local hydrology under current climate conditions, as well as sediment dynamics on the area are recommended.

After the removal of all dikes around Odense fjord, \~300 ha would become permanently flooded marine territory, whereas up to 999 ha would be subjected to tidal flooding under current sea level conditions (Figure 8, table 5). From the inundated area about 65% of it is currently agricultural land, whereas only \~4 % belong to build up areas (such as housing, industrial areas etc), 6 % belong to dry nature including forestry (only 0.7 % dry low nature)and 13 % wetlands (both freshwater and coastal) (Table 5). This supports the statement that Odense fjord was primarily diked in for agricultural exploitation, hence the removal of dikes will have a major impact to these areas compared to the relative impact to natural areas.

![](../../.gitbook/assets/funen-lab2-vejrup_image13.png)

Figure 8: Terrain/bathymetry distribution in the coastal areas of Odense fjord after the removal of coastal protection structures (dikes and pumping stations).

Table 5: Landscapes impacted by marine flooding on a dike removal scenario in Odense fjord, under current sealevel conditions.

|                                   |               |       |                          |       |
| --------------------------------- | ------------- | ----- | ------------------------ | ----- |
| **Nature type**                   | **Flooding**  |       | **Tidal water (+0.3 m)** |       |
|                                   | **Area (ha)** | **%** | **Area (ha)**            | **%** |
| Other built-up areas              | —             | —     | 0.1                      | 0.0   |
| Built-up area <80%                | 2.0           | 0.7   | 16.6                     | 1.7   |
| Industry/business/technical areas | 7.9           | 2.9   | 26.7                     | 2.7   |
| Coast                             | —             | —     | 2.5                      | 0.3   |
| Extensive agriculture             | 7.4           | 2.7   | 85.0                     | 8.5   |
| Intensive agriculture             | 182.5         | 66.8  | 516.5                    | 51.7  |
| Unclassified agriculture          | 5.1           | 1.9   | 54.4                     | 5.4   |
| Parks and recreational areas      | —             | —     | 2.4                      | 0.2   |
| Forest                            | 13.0          | 4.8   | 51.3                     | 5.1   |
| Path                              | —             | —     | 1.4                      | 0.1   |
| Lake                              | 5.8           | 2.1   | 18.0                     | 1.8   |
| Dry nature types                  | 11.0          | 4.0   | 6.6                      | 0.7   |
| Unknown areas                     | 5.7           | 2.1   | 44.2                     | 4.4   |
| Watercourses                      | 11.2          | 4.1   | 40.0                     | 4.0   |
| Wet/periodically wet areas        | 21.8          | 8.0   | 133.6                    | 13.4  |
| **Total**                         | **273.3**     |       | **999.2**                |       |

In a National study performed by Canal-Vergés et al. 2024, it was found that coastal meadows in the Danish inner waters oscillated primarily on terrain heights of -1 to 1,5 m, but some areas raised up to 3m as maximum distribution.

Hence **we analysed the new DEM model (without dikes**, extracted from SCALGO) and added it to QGIS for further analysis. The current terrain in territory that historically had been wetlands is shown in Figure 9. The areas that had connection to the sea and laid between terrain elevation between 0-3 were considered areas with potential for coastal meadows restoration (Figure 9).

The area with potential coastal meadows, was then **overimposed to the national uses of space**. The data shows that up to \~54 % of the area is currently occupied by intensive agriculture, whereas only 12% of the territory is currently occupied by wetlands (Table 6).

![](../../.gitbook/assets/funen-lab2-vejrup_image14.png)

Figure 9: Terrain/bathymetry distribution in the coastal areas of Odense fjord after the removal of coastal protection structures (dikes and pumping stations).

Table 6: Current land uses under areas with potential for coastal meadows in a dike removal scenario at current level sea in Odense fjord, Denmark.

![](../../.gitbook/assets/funen-lab2-vejrup_image15.png)

**Note on the NO-Dike Scenario**

The No-Dike scenario provides a before/after comparison of flooded areas across the entire Odense Fjord, identifying areas potentially suitable for coastal wetland restoration. However, the reported inundated areas (273.3 ha permanently flooded and 999.2 ha tidally flooded) should not be interpreted directly as net new wetlands.

The more detailed ecosystem services assessment , presented in Appendix 1, focuses on the smaller Vejrup coastal area and compares existing wetlands with agricultural land. It provides complementary evidence of wetland benefits, rather than a direct before/after assessment of the No-Dike intervention.

#### Bonus section: example dataset

In this [ZIP archive](https://drive.google.com/file/d/1YJHlMj1mrNXJbwHjTigVK0gUufglqJ7d/view?usp=sharing), users can find the GIS datasets provided for the Vejrup Å coastal wetland case study in Denmark.

The package includes the following data:

Terrain and hydrology: Digital Elevation Model (DEM), elevation contours, soil types, groundwater levels, rivers and catchment boundaries.

Coastal flooding and protection: Bathymetry, coastline, existing coastal protection structures, and estimated marine flooding extents for 2020 and 2120.

Land use and wetlands: Agricultural land use, crop types, fertilisation quotas, protected natural areas, low-lying areas and historical coastal wetland distribution.

Field monitoring: Georeferenced sampling transects and monitoring areas within the coastal wetland.

The datasets are provided as Shapefiles and GeoTIFF rasters. The accompanying README (Readme\_lab2.txt, also available as Read\_me\_lab2.xlsx) lists the individual files, describes their contents and identifies their formats.

Users can explore these layers in a GIS environment and use the relevant datasets to follow the spatial analyses described in the tutorial, including the assessment of coastal flooding and potential wetland restoration areas, before applying the methodology to other locations.



### Appendix 1 – Additional Assessment: Ecosystem Services of Coastal Wetlands

This optional extension retains the original Vejrup assessment of abiotic, biotic and cultural ecosystem services. Some indicators are quantitative or semi-quantitative, thus they are not presented herte as a spatially explicit delta calculated over the potential new coastal meadow areas from Step 4.

#### Ecosystem services of coastal wetlands vs. agricultural land in Vejrup coastal area.

##### Abiotic

The full analysis of the services can be found at (Gray, M., 2011) For this guideline purpose we exemplify the followed method with the evaluation of the indicators used to evaluate the service “food provisioning”

The list of selected indicators can be seen in the following table

Table 7: List of abiotic indicators to evaluate the ecosystem service “food provisioning”. \* a full list of the abiotic indicators used in the analysis of Vejrup river catchment can be found in (Gray, M., 2011).

|                              |                                                                         |                                                                                                                                                          |
| ---------------------------- | ----------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Indicators**               | **Proxy Used / Data Source**                                            | **Interpretation**                                                                                                                                       |
| **Soil Fertility**           | Soil texture composition (sand, sand–clay, clay)                        | Clay-rich / clay–sand soils → high nutrient retention and higher fertility; sand-dominated soils → lower inherent fertility                              |
| **Mineralogical Properties** | Soil texture / mineralogical composition                                | Clay-rich / clay–sand soils → retain moisture and nutrients; sandy soils → fast infiltration, better drainage, higher drought and nutrient leaching risk |
| **Permeability**             | Soil texture composition                                                | Clay-rich / clay–sand soils → high water-holding capacity; sand-dominated soils → higher drainage and permeability                                       |
| **Presence of Freshwater**   | Number and extent of freshwater bodies (lakes, ponds, groundwater)      | Freshwater bodies enhance water availability and regulation, supporting food provisioning directly (irrigation) and indirectly (hydrological stability)  |
| **Temperature / Climate**    | Climatic variability and exposure (temperature, precipitation patterns) | Higher variability and exposure → stronger influence on water and energy cycles, affecting crop productivity and food provisioning stability             |

When analysing the composition of soil from the areas currently designated as coastal wetlands and the agricultural land, it was found that coastal wetlands were more complex, including for instance less clay and more humus-rich soil (Figure 10).

![](../../.gitbook/assets/funen-lab2-vejrup_image16.png)

Figure 10: Surficial soil composition of coastal wetlands and agricultural land in Vejrup river ends catchment area.

The results (table 7a), indicated a high nutrient-retention capacity associated with soil composition. However, conditions in coastal wetlands were negatively influenced by salinity and waterlogging. The mineralogical properties of the soils indicated higher permeability in agricultural fields, while the lower permeability of coastal wetland soils resulted in longer water retention times. Freshwater inputs were indirect in coastal wetlands, whereas agricultural fields received direct freshwater inputs through crop irrigation. Consequently, coastal meadows showed a greater capacity for water regulation due to their lower permeability and longer water retention times. Finally, salinity limited soil productivity in coastal wetlands but contributed to conditions supporting greater long-term landscape resilience. In contrast, agricultural soils supported intensive crop production and high yields.

Table7a: Evaluation of abiotic indicators used to predict food provisioning in coastal wetlands and agricultural land in Vejrup river catchment.

|                              |                                                                                                                                           |                                                                                                                                                  |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Indicators**               | **Coastal Wetlands**                                                                                                                      | **Agricultural Land**                                                                                                                            |
| **Soil fertility**           | Dominated by clay–sand mixed soils (\~72%). High nutrient content but low effective fertility for crops due to salinity and waterlogging  | Dominated by fine sand–mixed clay (52.4%) and coarse clay–mixed sand (26.2%). Good nutrient retention and soil workability                       |
| **Mineralogical properties** | Clay–sand mixed soils dominate (>70%) Coarse sandy soils <20%Heavy, moisture-retaining soils typical of wetlands with periodic inundation | Higher proportion of sand-dominated soils Sand mixed with clay \~40% Well-drained soils suitable for intensive agriculture                       |
| **Permeability**             | Predominantly low permeability (>70% clay–sand mixed soils). High water storage and nutrient retention Strong regulating service          | High permeability soils dominate (>60%)Sand mixed with clay (\~40%) and coarse sand (\~21%). Favourable for crop growth but higher leaching risk |
| **Presence of fresh water**  | Indirect: stores and regulates water, supports nutrient cycling, buffers salinity, sustains aquatic species                               | Direct: supply water for crop production                                                                                                         |
| **Water regulation**         | High: wetlands naturally retain water                                                                                                     | Moderate, depends on soil permeability and irrigation infrastructures                                                                            |
| **Impact on productivity**   | Limited direct crop production due to salinity, but enhances long-term landscape resilience                                               | Support intensive crop production and yield farming                                                                                              |

Overall, while wetlands are essential for long-term ecosystem regulation and resilience,

agricultural land is the landscape that directly maximizes food provisioning services. A summary of the overall results can be seen in table 8.

Table 8: Abiotic ecosystem services provided by coastal wetlands and agricultural fields at the end of the catchment area of Vejrup river.

|                               |                                           |                                                    |
| ----------------------------- | ----------------------------------------- | -------------------------------------------------- |
| **Abiotic ecosystem service** | **Agricultural Land**                     | **Coastal Wetlands**                               |
| **Food provisioning role**    | High direct food provisioning             | Indirect food provisioning                         |
| **Dominant soil type**        | Fine sand–mixed clay soils                | Clay–mixed sand soils                              |
| **Soil permeability**         | High permeability, good drainage          | Low permeability, high water storage               |
| **Nutrient availability**     | Sufficient nutrients for high-yield crops | High nutrient retention but limited crop usability |
| **Main constraints**          | Risk of nutrient leaching                 | Waterlogging and salinity                          |
| **Primary ecosystem service** | Crop production                           | Water and nutrient regulation                      |
| **Overall function**          | Optimized for intensive cultivation       | Supports food systems through regulating services  |

##### Biotic

To evaluate the biotic ecosystem services, we selected habitat types, structural diversity, species diversity and erosion/deposition of coastal sediments as indicators.

To create a biological map of the area we combined drone imagery, existing mapping of land uses and monitoring activities following transect in the researched area.

The drone image which was recorded at 100 m, combined with at the mentioned data provided a habitat map, and a botanical species index (Figure 11)

![](../../.gitbook/assets/funen-lab2-vejrup_image17.jpg)

Figure 11: Conceptual diagram for the creation of a vegetation map at the end of the catchment area of Vejrup river catchment.

Overall, the results highlight clear trade-offs between agricultural land and coastal wetlands in the provision of ecosystem services. While agricultural land directly maximizes **food provision**, coastal wetlands provide stronger **regulating and supporting services**. In particular, coastal wetlands showed a greater capacity for **flood regulation and habitat provision**, while also supporting **higher plant diversity**. These functions make coastal wetlands particularly important for long-term ecosystem resilience.

##### Cultural

Cultural services were evaluated via a citizen survey. The cultural ecosystem services selected for the investigation were:

* Perceiver quality of life
* Identity & Personal Experience
* Capability & Identity
* Experience
* Motivation

Respondents evaluated both landscape types using identical indicators. Scores were treated as ordinal and aggregated by dimension. Perceptions of coastal wetlands and agricultural land were measured with a structured survey using a 5‑point Likert scale (0 = strongly disagree/not suitable; 4 = strongly agree/extremely suitable)

This survey was distributed to people over 18 in the following arrangements: Naturmødet, Klimafolkemødet, Fjord Dag and an online magazine (Vand og Jord).

Each ecosystem service was then divided in several indicators as show for perceived quality of life in Figure 12

![](../../.gitbook/assets/funen-lab2-vejrup_image18.png)

Figure 12: Evaluation of key indicators to measure the cultural ecosystem service “Quality of life”, included on lab 2 survey on cultural ecosystem services provided by coastal meadows and agricultural land.

All Key indicators for each ecosystem service were then summarised semi quantitatively to indicate a majority of strong benefit, moderated benefit or low benefit for each service in coastal wetlands and agricultural land (Figure 13).

The results demonstrate that coastal wetlands provide multiple high-value ecosystem services beyond food production, including strong flood mitigation, enhanced biodiversity, and significant cultural and recreational benefits. These functions allow coastal wetland restoration to contribute to preventive infrastructure, risk mitigation, and multifunctional land-use planning. However, many of these benefits remain poorly monetized, despite their potential to reduce societal costs associated with flooding, biodiversity loss, declining well-being, and climate adaptation.

In the dike-removal scenario, our results also indicate that coastal meadows can reduce the impacts of coastal flooding compared with neighbouring agricultural land. Nevertheless, **dikes and pumping systems are considerably more land-efficient measures for protecting existing land uses against sea-level rise**. Maintaining such hard protection under future climate scenarios, however, may lead to the progressive loss or complete disappearance of coastal wetlands through coastal squeeze. Coastal wetland restoration can therefore be considered a **less land-efficient, but potentially less costly and more multifunctional climate-adaptation measure than hard coastal protection**. Unlike conventional infrastructure, it simultaneously delivers a broad range of ecosystem services while contributing to **improved water quality objectives under the Water Framework Directive (WFD)** and to the **restoration and expansion of key coastal habitats relevant to the Habitats Directive**.

![](../../.gitbook/assets/funen-lab2-vejrup_image19.png)

Figure 13: Semi-quantitative analysis results of ecosystem services provided by coastal meadows and agricultural land areas.

### Appendix 2 – Supplementary software and tool descriptions

**1. SCALGO Live**

[SCALGO Live](https://scalgo.com/) is a web-based GIS and hydrological analysis platform designed for analysing how water interacts with terrain. It combines high-resolution digital elevation models (DEMs) with hydrological algorithms and spatial datasets, allowing users to rapidly investigate **surface-water flow, depressions, catchments, drainage pathways and potential flooding** without first constructing a conventional hydrodynamic model. [scalgo.com](https://scalgo.com/en-US/scalgo-live-documentation)

A major strength of SCALGO Live is that hydrological relationships have been computationally preprocessed for very large elevation datasets. This allows the user to interactively explore high-resolution terrain and immediately evaluate questions such as _Where will water flow? Where will it accumulate? What area contributes water to this point? What happens if the terrain is modified?_ This makes it particularly useful for the **screening and early planning stages** of climate-adaptation, landscape-restoration and water-management projects.

**Computational approach and limitations**

Unlike conventional hydrodynamic models, SCALGO Live can efficiently analyse large, high-resolution DEMs using terrain-based algorithms. Its standard flood-screening analyses rely on topographic connectivity, flow pathways and terrain depressions rather than solving the full hydrodynamic equations. This allows rapid assessment of extensive flooding scenarios, including sea-level rise and modifications to coastal defences, without necessarily requiring DEM downsampling.

However, these standard analyses follow a static, terrain-based approach (often described as a _glass-plate model_) and do not explicitly simulate flood dynamics or flow velocities. Their results should therefore be interpreted as flood-screening estimates rather than detailed hydrodynamic predictions.

**Main capabilities**

SCALGO Live can be used to investigate:

* **Terrain and elevation** – detailed inspection of the DEM, slopes, terrain structures and topographical barriers.
* **Flow paths** – identification of the routes that surface water is expected to follow based on terrain.
* **Catchments/watersheds** – delineation of the topographical area contributing water to a selected point.
* **Flow accumulation** – identification of areas receiving runoff from large upstream areas.
* **Depressions and bluespots** – identification of terrain depressions where water may accumulate.
* **Pluvial flooding** – screening of areas potentially inundated under different rainfall volumes.
* **Streams and river flooding** – in Denmark, additional functionality can be used to screen flooding associated with streams and flow paths. [scalgo.com](https://scalgo.com/en-US/scalgo-live-documentation/streams-and-flow/introduction?__geom=%E2%9C%AA)
* **Sea-level and coastal flooding analyses** – terrain can be evaluated in relation to water levels and coastal exposure.
* **Terrain modification and scenario testing** – users can modify terrain within workspaces and immediately investigate the consequences for water movement.
* **Hydrodynamic modelling** – SCALGO also provides DynamicFlood functionality for more dynamic simulations of water moving across terrain. The company's introductory material distinguishes this from the standard terrain-based analyses. [scalgo.com](https://scalgo.com/da/kom-i-gang?__geom=%E2%9C%AA)

**Terrain modification and climate-adaptation design**

One particularly useful feature is the possibility of creating a **workspace** in which the terrain or land cover can be modified.

For example, a user can conceptually:

remove or lower a dike → modify the DEM → recalculate the hydrological connectivity → investigate which areas become connected to the sea or neighbouring water bodies.

This makes SCALGO Live useful not only for identifying existing problems but also for **testing possible Nature-based Solutions (NbS) and climate-adaptation interventions** before moving to detailed modelling or engineering design.

**Official user documentation:**

[SCALGO Live – Official Documentation / User Guide](https://scalgo.com/en-US/scalgo-live-documentation)

There is also a useful collection of introductory tutorials covering analyses, tools, workspaces and DynamicFlood:

[SCALGO Live – Getting Started Videos](https://scalgo.com/da/kom-i-gang?__geom=%E2%9C%AA)

**2. KAMP – Klimatilpasnings- og Arealanvendelsesværktøj**

[KAMP](https://kamp.klimatilpasning.dk/) is a Danish national **climate-adaptation and land-use screening tool**. In contrast to SCALGO Live, its main purpose is not to manipulate terrain or build hydrological scenarios. Instead, KAMP brings together **national climate-hazard datasets and information about land use, infrastructure, buildings, planning and environmental interests** in a common map interface. [kamp.klimatilpasning.dk](https://kamp.klimatilpasning.dk/)

It was developed primarily to support **municipal environmental and planning staff**, although the tool is publicly accessible and can also be used by consultants, researchers and citizens. [Climate Change Adaptation](https://eng.klimatilpasning.dk/tools)

Conceptually, KAMP addresses a different question from SCALGO:

**SCALGO:** _Where will the water go, and how does changing the terrain change that?_

**KAMP:** _What climate hazards occur here, and what land uses, buildings, infrastructure or environmental assets could potentially be affected?_

**Climate hazards**

KAMP includes national information concerning four major types of water-related climate impacts:

**Extreme precipitation / pluvial flooding** – areas where water may accumulate following heavy rainfall.

**River and stream flooding** – potential flooding associated with watercourses.

**High groundwater** – areas potentially affected by high or rising groundwater levels.

**Sea-level/coastal flooding** – areas potentially affected by increased seawater levels. [Climate Change Adaptation](https://eng.klimatilpasning.dk/tools)

These hazard layers can be combined with information describing what is located within the potentially affected area.

**Land-use and spatial data**

KAMP contains a wide range of national spatial datasets covering themes such as **hydrology, nature, protected areas, soils, planning areas, buildings, other land-use information** and more. Individual layers can be activated and combined with the climate-impact layers, and metadata are provided so that users can investigate the origin and limitations of the underlying datasets. [The metadata can be as well download for further analises with other GIS program ex. QGIS.](https://support.miljoeportal.dk/hc/da/articles/360016177677-KAMP-Visning-af-arealdatalag)

[support.miljoeportal.dk](https://support.miljoeportal.dk/hc/da/articles/360016177677-KAMP-Visning-af-arealdatalag)

This means that KAMP can move from simply asking:

_Where could flooding occur?_

towards:

_What could be affected if flooding occurs here?_

That distinction is important for climate-risk assessment.

**Exposure and economic consequences**

A particularly useful feature is KAMP's ability to quantify potential exposure. For selected areas, the tool can provide information such as the **number of potentially affected buildings, kilometres of potentially affected roads and estimated building value exposed to flooding**. [Klimatilpasning](https://klimatilpasning.dk/kommuner-og-forsyning/vaerktoejer/kamp)

This makes KAMP especially useful for **strategic prioritisation**. Two areas may have similar flood hazards but very different consequences because one contains valuable infrastructure or dense urban development while another consists primarily of agricultural or natural land.

KAMP therefore helps connect the concepts:

**Climate hazard → exposure → potential consequence**

rather than simply displaying flood extent.

**Reporting and GIS integration**

KAMP also provides a reporting function. A user can define an area using the current map extent, a manually selected area, an existing polygon or an uploaded shapefile and generate a report containing relevant maps and information. [support.miljoeportal.dk](https://support.miljoeportal.dk/hc/da/articles/360016170557-KAMP-Dan-rapport-for-omr%C3%A5de)

Importantly for GIS workflows, KAMP can also provide material for use in **QGIS**, allowing users to continue working with relevant datasets and map extents outside the web interface. [Klimatilpasning](https://klimatilpasning.dk/kommuner-og-forsyning/vaerktoejer/kamp)

**Major limitation of KAMP**

KAMP is explicitly intended as a **screening tool**, not as a detailed local flood model or final risk assessment.

The national datasets do not necessarily account for detailed local conditions such as sewer capacity, infiltration, drainage systems, pumps, local flood defences or planned adaptation measures. The Danish Environmental Protection Agency therefore recommends that risks identified in KAMP be investigated further before decisions are made. [Klimatilpasning](https://klimatilpasning.dk/kommuner-og-forsyning/vaerktoejer/kamp)

Thus, a building appearing within a potential flood area in KAMP does **not** necessarily mean that it will flood during a specific event.

KAMP is best understood as a tool for identifying:

**Where might there be a problem? → What might be affected? → Where should we investigate further?**

rather than:

**Exactly how deep will the water be at this building during a particular storm?**

**Official KAMP user guide**

Danmarks Miljøportal maintains a particularly useful help centre containing several step-by-step guides rather than one single large manual:

[KAMP – Official User Guides, Danmarks Miljøportal](https://support.miljoeportal.dk/hc/da/sections/360004590378-KAMP-Klimatilpasning)

It includes guides for **searching, displaying land-use layers, generating reports and transferring/displaying KAMP information in QGIS**. [support.miljoeportal.dk](https://support.miljoeportal.dk/hc/da/articles/360016360397-KAMP-S%C3%B8gning)

The official description of the tool, including its purpose, datasets and limitations, is here:

[KAMP – Official tool description,](https://klimatilpasning.dk/kommuner-og-forsyning/vaerktoejer/kamp) [Klimatilpasning.dk](http://klimatilpasning.dk)

**3. QGIS – (in lab 2 context)**

[QGIS](https://qgis.org/) is an open-source Geographic Information System (GIS). In this workflow, QGIS has a different role from SCALGO Live and KAMP: rather than primarily predicting **where flooding may occur**, QGIS is used to determine **what the flooding means for the landscape**. It can as well be used to evaluate and or create DEM as SCALGO life does, however the computational power is much more restrained, so National analysis can not be done at the same level of detail and speed.

If an area would have the possibility to use SCALGO live to estimate flooding area. This GIS shape layer can be exported and work further in QGIS (giving that area does not have access to KPAM or similar)

As example, after modelling the removal of a coastal dike in SCALGO Live, the resulting inundation area can be brought into QGIS and combined with elevation, soils, existing land use, nature types, infrastructure, protected areas and other spatial datasets. QGIS can then quantify impacts and assess whether the new hydrological conditions are compatible with particular habitats, such as **coastal meadow**.

A useful way of distinguishing the three tools is:

**SCALGO Live → Where can the water go if conditions or terrain change?**

**KAMP → What is potentially at risk?**

**QGIS → What is affected, by how much, and what could potentially develop there?**

**Calculating the impact of flooding on existing land uses**

A flood extent or inundation-depth raster generated in SCALGO Live can be intersected in QGIS with land-use datasets. This allows the flooded area to be divided according to current use—for example:

**agriculture → forest → urban areas → roads → existing nature → protected habitats**

Rather than simply reporting that _120 ha will be flooded_, QGIS can calculate, for example, that the scenario affects **75 ha agricultural land, 25 ha existing wetland, 12 ha forest and 8 ha other land uses**.

This is particularly useful when comparing restoration scenarios because the environmental benefit can be evaluated alongside the loss or transformation of existing land uses.

Typical QGIS operations include **Intersection, Clip, Zonal Statistics, Raster Calculator, Reclassify by Table, Join Attributes by Location** and area calculations.

**Assessing the potential development of coastal meadow after dike removal**

QGIS becomes especially powerful when the objective is not simply to identify flooding but to estimate **where a particular ecosystem could develop following restoration**.

For example, removing a coastal dike may reconnect former agricultural land with the sea. SCALGO Live can identify the areas that become hydrologically connected or inundated, but flooding alone does not mean that the entire area will become coastal meadow.

Potential coastal-meadow development can instead be treated as a **multi-criteria spatial suitability analysis**.

The first important variable is **elevation relative to sea level**. Using a high-resolution DEM, QGIS can identify land occurring within an elevation range compatible with periodic marine inundation. Very low areas may remain permanently submerged or develop into tidal flats/open water, whereas higher areas may rarely experience saltwater inundation and consequently remain terrestrial vegetation.

The DEM can therefore be transformed from simple elevation into an ecological variable such as:

**elevation → expected inundation regime → potential habitat**

For example, conceptually:

permanently/very frequently inundated → open water or tidal flat\
frequently inundated → pioneer salt-marsh vegetation\
periodically inundated → coastal meadow/salt marsh\
rarely inundated → upper coastal meadow/terrestrial vegetation

The exact thresholds should be derived from local tidal levels, water-level statistics and ecological reference data rather than applying universal elevation limits.

Examples of GIS analyses in lab to:

1. Combining DEM with soil properties

Elevation alone is insufficient. QGIS allows the potential inundation area to be intersected with **soil maps**.

Soil characteristics such as texture, organic content, drainage properties, peat occurrence and permeability influence whether vegetation characteristic of coastal meadows can establish. Former marine sediments or hydromorphic soils may indicate areas particularly suitable for restoration, whereas strongly modified or well-drained soils may respond differently after rewetting.

A simple analysis could therefore combine:

**DEM + marine connectivity + soil type**

to identify areas where both hydrological and edaphic conditions are compatible with coastal-meadow development.

Historical maps can provide an additional powerful layer. If an area behind the present dike was historically mapped as _strandeng_, wetland or shallow coastal water before drainage and agricultural conversion, this provides evidence that restoration may recreate environmental conditions that previously supported those habitats.

2. Comparing restoration benefits and land-use impacts

This makes QGIS particularly valuable for **Nature-based Solutions and restoration planning**, because the same scenario can be analysed from both an ecological and socioeconomic perspective.

For a proposed dike removal, QGIS could calculate:

**Area hydrologically reconnected:** 180 ha\
**Agricultural land affected:** 125 ha\
**Existing nature affected:** 35 ha\
**Potential new coastal meadow:** 105 ha\
**Potential permanent/open water:** 18 ha\
**Roads affected:** 1.4 km\
**Buildings within inundation area:** 3

Different dike-removal or sea-level scenarios can subsequently be compared using exactly the same criteria.

This moves the analysis beyond a simple flood map and allows questions such as:

**How much existing agricultural land would be lost?**\
**How much potentially valuable coastal habitat could be created?**\
**Which parts of the flooded area are actually suitable for coastal meadow?**\
**Which restoration scenario provides the largest ecological benefit for the smallest land-use conflict?**

**Role of QGIS in the complete workflow**

The three tools therefore form a useful analytical chain:

\*\*KAMP\
\*\*Climate hazard + exposed assets\
↓↑\
\*\*SCALGO Live\
\*\*Terrain + hydrological connectivity + flooding + dike-removal scenarios\
↓↑\
\*\*QGIS\
\*\*Spatial overlay + land-use impacts + soil/elevation analysis + habitat suitability + quantitative comparison

In this context, **QGIS acts as the analytical integration platform**. SCALGO Live provides much of the hydrological information, KAMP provides national-scale climate-risk context, while QGIS allows those outputs to be combined with ecological, geological, agricultural and socioeconomic datasets to evaluate the **consequences and ecological opportunities associated with a restoration or climate-adaptation scenario**.

The official QGIS documentation includes detailed sections on vector overlay, raster analysis, terrain analysis, zonal statistics and the Processing Toolbox:

[QGIS User Guide – official documentation](https://docs.qgis.org/latest/en/docs/user_manual/)

For the type of analysis described here, the most relevant section is:

[QGIS Processing Guide](https://docs.qgis.org/latest/en/docs/user_manual/processing/)

**4. Maptionnaire – Mapping Cultural Ecosystem Services**

[Maptionnaire](https://www.maptionnaire.com/) is a web-based **Public Participation GIS (PPGIS)** platform used to collect geographically explicit information about how people **use, perceive and value landscapes**.

In this study, Maptionnaire can be used to assess **Cultural Ecosystem Services (CES)** by asking participants to identify locations associated with recreation, aesthetic value, nature experiences, tranquillity, social activities, cultural heritage or sense of place.

Participants can mark **points, routes or areas directly on an interactive map** and provide additional information through ratings, multiple-choice questions or comments. The resulting spatial data can be exported to **QGIS**, where it can be compared with flooding scenarios, land use and potential coastal-meadow restoration areas.

In the overall workflow:

**KAMP → economic climate risks screening**\
**SCALGO Live → flooding and hydrological scenarios**\
**QGIS → impacts and ecological potential**\
**Maptionnaire → cultural ecosystem services and public perception**

**User guide:** [Maptionnaire Support & User Guides](https://support.maptionnaire.com/)

### Appendix 3 - Detailed ecosystem service indicators

In Table A1, can be found the list of Key indicators used to evaluate ecosystem services provided by coastal wetlands in Vejrup å. The full report and a further description of the methods, results etc, can be found at (Gray, M., 2011).

Table A1: Semi quantitative Key indicator used in the analysis of ecosystem services.

![](../../.gitbook/assets/funen-lab2-vejrup_image20.png)

### References

Canal-Vergés, P., Frederiksen, L., Egemose, S., Ebbensgaard, T., Laustsen, K. & Flindt, M. R. (2025). Impacts of Sea Level Rise on Danish Coastal Wetlands – a GIS-based Analysis. Environmental Management, 75, 1039–1054. DOI: 10.1007/s00267-024-02096-9.

Chen, W., Hynes, S., & Burger, R. (2022). Nature-based solutions for coastal flood risk reduction: A systematic review of effectiveness, costs and co-benefits. (Referenced in DCE review).

Cobacho, S. (2019). The role of oyster reefs in coastal protection and ecosystem restoration. (Referenced in DCE review).

Gracia, V., Morris, E. P., & co-authors. (2018). Nature-based solutions for coastal protection and climate adaptation. (Referenced in DCE review).

Gray, M. (2011). Other nature: Geodiversity and geosystem services. Environmental Conservation, 38(3), 271–274. [https://doi.org/10.1017/S0376892911000117](https://doi.org/10.1017/S0376892911000117), see also Deliverable 5.3 of ARCADIA Project.

Hynes, S., Burger, R., Tudella, J., Norton, D., & Chen, W. (2022). Estimating the costs and benefits of protecting a coastal amenity from climate change-related hazards: Nature-based solutions via oyster reef restoration versus grey infrastructure. Ecological Economics, 194, 107349.

Hynes, S., Norton, D., Chen, W., & Burger, R. (2021). Nature-based solutions for coastal protection: Economic valuation and effectiveness. (Referenced in DCE review).

Kystvandrådet for Odense Fjord. (2023). Analyser og anbefalinger til alternative veje til målopfyldelse for Odense Fjord: Kystvandrådet for Odense Fjords bidrag til projekt om lokalt funderede analyser. Odense Kommune.

Lorenzoni, F., et al. (2024). Beach nourishment as a nature-based solution for coastal adaptation. (Referenced in DCE review).

Massenberg J.R. & Panduro T.E. 2024. Nature-Based Solutions for Flood Risk Reduction: A Review and Guidance for Coastal Protection. Aarhus University, DCE – Danish Centre for Environment and Energy, 48 pp. Scientific Report No. 623.

Miljøstyrelsen. (2024). Lokalt funderede analyser – Afrapportering. Miljøstyrelsen, Miljøministeriet. ISBN 978-87-7038-621-0.

Morris, R. L., Konlechner, T. M., Ghisalberti, M., & Swearer, S. E. (2018). From grey to green: Efficacy of nature-based coastal defence solutions. (Referenced in DCE review).

Pais-Barbosa, J., et al. (2023). Integrated nature-based solutions for coastal erosion and flooding mitigation on the Emilia–Romagna coastline. Science of the Total Environment, 867, 161357.

Renaud, F., Sudmeier-Rieux, K., & Estrella, M. (2013). The Role of Ecosystems in Disaster Risk Reduction. United Nations University Press.

Rendón, O. R., Sandorf, E. D., & Beaumont, N. J. (2022). Heterogeneity of values for coastal flood risk management with nature-based solutions. Journal of Environmental Management, 304, 114212.

Sierra, J., et al. (2023). Wave attenuation by restored seagrass meadows. (Referenced in DCE review).

Tyllianakis, E., et al. (2020). Economic assessment of coastal nature-based solutions for flood risk reduction. (Referenced in DCE review).

Unguendoli, S., et al. (2023). Nature-based solutions for coastal erosion and flooding: Modelling the effectiveness of dunes and seagrass meadows. (Referenced in DCE review).

Vieira, F., et al. (2024). Hybrid barrier island restoration for coastal resilience. (Referenced in DCE review).

Vuik, V., Borsje, B. W., Willemsen, P. W. J. M., & Jonkman, S. N. (2019). Salt marshes for flood risk reduction: Quantifying long-term effectiveness and life-cycle costs. Ocean & Coastal Management, 171, 96–110.
