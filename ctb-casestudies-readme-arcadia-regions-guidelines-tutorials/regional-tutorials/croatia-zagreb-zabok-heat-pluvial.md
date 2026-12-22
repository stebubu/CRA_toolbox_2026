# Croatia - Zagreb and Zabok

### Region 3 - Innovation Labs Park Novi Zagreb and Zabok: Heat & pluvial flooding

### Introduction and Objectives of the Climate Risk Assessment (CRA)

#### Regional context

Region 3 comprises two model regions: the City of Zagreb and Krapina-Zagorje County. Each model region includes one dedicated Living Lab, resulting in a total of two Living Labs within Region 3. The Living Lab in the City of Zagreb is located in Park Novi Zagreb, while the Living Lab in Krapina-Zagorje County is located in Zabok. Together, these two areas represent complementary urban contexts within the wider regional framework and provide the spatial basis for testing and applying climate-resilience approaches. Their location in relation to the two model regions is shown on the map below.

![](../../.gitbook/assets/croatia-zagreb-zabok-heat-pluvial_image1.jpg)

Figure 1 - Position of Krapina-Zagorje County, the City of Zagreb and their Living Labs in the Republic of Croatia

Zagreb is Croatia’s largest urban centre and a major administrative, economic and cultural hub, with a diverse urban structure extending across both sides of the Sava River. Its southern districts, including Novi Zagreb, are characterised by large modernist residential areas, extensive open spaces and growing climate pressures related to heat and surface runoff. Zabok is a smaller urban centre in [Krapina-Zagorje County](https://en.wikipedia.org/wiki/Krapina-Zagorje_County), with a compact and strongly transport-oriented spatial structure shaped by ongoing densification and development. The city also functions as an important regional commercial and industrial node, where improving green infrastructure and climate resilience is increasingly relevant.

#### City of Zagreb – Innovation Lab Park Novi Zagreb

Park Novi Zagreb is located within the large modernist residential fabric south of the Sava River and forms part of the historically planned but only partially realised Blue Horseshoe green system. Covering approximately 507 ha, the area consists today of a fragmented mosaic of meadows, community gardens, sports grounds and other open spaces embedded between dense residential neighbourhoods. Its scale and strategic position make it particularly relevant for reconnecting green infrastructure and testing multifunctional Nature-based Solutions (NbS). From a climate-risk perspective, the area combines substantial green space with locally high levels of sealed surfaces, roads, parking areas and dense residential development. These conditions contribute to urban heat accumulation, while impermeable surfaces reduce infiltration and increase runoff during intense rainfall, creating susceptibility to pluvial flooding. The Climate Risk Assessment therefore aims to spatially identify heat and pluvial-flood hotspots and relate them to land cover, built-up intensity, vegetation, population exposure and adaptive capacity, providing a basis for locating and evaluating NbS such as increased tree canopy, permeable surfaces, rain gardens and retention areas.

![](../../.gitbook/assets/croatia-zagreb-zabok-heat-pluvial_image2.jpg)

Figure 2 - Location of the Park Novi Zagreb living lab

![](../../.gitbook/assets/croatia-zagreb-zabok-heat-pluvial_image3.jpg)

Figure 3 – Park Novi Zagreb view

#### Zabok – Innovation Lab

Zabok, and particularly its industrial/economic zone, represents a smaller and more compact urban context shaped strongly by transport infrastructure, ongoing development and densification. At the city scale, the spatial structure is relatively linear, with limited opportunities for expansion of open space and fragmented green infrastructure; improving microclimatic conditions and integrating greenery into intensively used urban areas are therefore identified as important priorities. The report identifies increasing heat accumulation, fragmentation of green infrastructure and development pressure as key challenges for Zabok. In this context, the heat and pluvial-flood assessment has a transfer and adaptation role: methods initially tested in Park Novi Zagreb for UHI and flood risk are intended to be adapted to smaller urban environments such as Zabok. For the industrial zone, this provides a framework for identifying where extensive built and paved surfaces, limited vegetation and drainage conditions may concentrate heat and stormwater runoff, and for testing how NbS/GBI interventions could reduce these risks while supporting the wider regeneration of the area.

![](../../.gitbook/assets/croatia-zagreb-zabok-heat-pluvial_image4.jpg)

Figure 4 – Location of the Zabok living lab

![](../../.gitbook/assets/croatia-zagreb-zabok-heat-pluvial_image5.jpg)

Figure 5 – Zabok Industrial zone visual (Source: xx)

Park Novi Zagreb and Zabok represent two complementary contexts that are highly relevant for conducting a Climate Risk Assessment (CRA) focused on Heat and Pluvial Flooding, as well as for testing the application of NbS/BGI measures. Park Novi Zagreb currently benefits from comparatively favourable environmental conditions due to its relatively high share of green and permeable surfaces. However, continued urbanisation could increase exposure to heat stress and pluvial flooding, making it important to preserve the existing conditions and further improve them through additional BGI/NbS elements in order to prevent, and ideally reduce, future climate risk.

In contrast, although the City of Zabok as a whole has a relatively high share of green areas, its industrial-business zone is characterised by a high proportion of impermeable and heat-absorbing surfaces, together with a lack of larger green areas and integrated BGI/NbS solutions. This spatial structure increases the zone’s exposure to both overheating and pluvial flooding, making it particularly relevant for the planning, testing and implementation of BGI/NbS measures aimed at reducing these risks.

#### Scope of the tutorial

This tutorial presents a replicable Climate Risk Assessment (CRA) workflow for Heat and Pluvial Flooding in the selected innovation-lab areas. The methodology is based on the [IVAVIA methodology](https://climate-adapt.eea.europa.eu/en/metadata/guidances/impact-and-vulnerability-analysis-of-vital-infrastructures-and-built-up-areas), developed within the European [RESIN](https://climate-adapt.eea.europa.eu/en/metadata/projects/climate-resilient-cities-and-infrastructure) project – Climate Resilient Cities and Infrastructure. The analytical implementation follows an indicator-based spatial workflow, combining harmonised indicators of hazard, exposure, sensitivity and adaptive capacity to develop a structured spatial representation of climate risk for both heat and pluvial flooding and to compare current conditions with an NbS-enhanced scenario. Within this framework, Nature-based Solutions (NbS) are not treated as a separate component of the CRA, but as a sub-component of Adaptive Capacity. NbS-related indicators are therefore integrated into the adaptive-capacity assessment to reflect the extent to which existing or planned green and blue-green infrastructure can strengthen local capacity to cope with, reduce and manage heat and pluvial-flood risks. The tutorial consequently evaluates how NbS implementation can contribute to lowering overall climate risk through improved adaptive capacity, rather than assessing NbS as an independent fifth pillar of the IVAVIA framework.

**Disclaimer**

This tutorial is intended as a general workflow example and does not replace the official documentation of the modelling tools or GIS software used. Users should already be familiar with geospatial data formats, pre-processing techniques, and the specific input/output requirements and functionalities of the software before attempting to replicate the workflow.

In this CRA, Heat refers primarily to a climatologically defined heat hazard, while the overall level of risk is determined by combining the hazard with spatial and functional indicators representing Exposure, Sensitivity, and Adaptive Capacity. The assessment therefore identifies relative spatial patterns of heat risk rather than providing a detailed simulation of local microclimatic conditions, indoor overheating, or individual physiological heat stress.

Pluvial Flooding refers specifically to flooding caused by intense precipitation and surface runoff, particularly where infiltration and/or drainage capacity is insufficient. It should be distinguished from fluvial flooding caused by river overflow, as well as from other flooding mechanisms such as groundwater flooding, sewer backflow, or infrastructure failure, unless these processes are explicitly represented by the selected indicators or datasets.

The CRA is implemented as an indicator-based spatial assessment and is primarily intended for screening, comparison, and spatial prioritisation of areas with elevated climate risk. It should therefore not be interpreted as a substitute for detailed microclimate modelling, hydraulic or hydrodynamic modelling of drainage systems, or site-specific engineering assessments.

Within the CRA framework, Nature-based Solutions (NbS) are integrated as a sub-component of Adaptive Capacity, rather than assessed as a separate risk component. Consequently, differences between the current and NbS-enhanced scenarios represent changes in estimated adaptive capacity and overall relative climate risk; they should not be interpreted as direct quantitative estimates of temperature reduction, flood depth reduction, runoff volume reduction, or other physical effects unless these impacts are assessed through dedicated modelling.

#### CRA objectives

The Climate Risk Assessment for Heat and Pluvial Flooding in the Park Novi Zagreb and Zabok innovation-lab areas aims to:

* Characterize current spatial risk patterns related to Heat and Pluvial Flooding using a transparent IVAVIA-based structure, combining climate-related hazards with relevant indicators of Exposure, Sensitivity and Adaptive Capacity.
* Separate the main risk dimensions - Hazard, Exposure, Sensitivity and Adaptive Capacity - so that the contribution of each component can be interpreted individually and clearly communicated to planners and decision-makers.
* Assess Heat as a primarily climatologically defined hazard, while accounting for spatial and functional conditions through Exposure, Sensitivity and Adaptive Capacity indicators that influence the overall level and distribution of heat-related risk.
* Assess Pluvial Flooding as a hazard driven by intense precipitation and surface runoff, particularly where infiltration and drainage capacity are limited, while distinguishing it from fluvial flooding and other flood-generating processes not explicitly represented in the assessment.
* Integrate NbS as a sub-component of Adaptive Capacity and compare current conditions with an NbS-enhanced scenario to assess how additional green and blue-green infrastructure can strengthen local adaptive capacity and contribute to reducing overall relative climate risk.
* Provide a technically replicable indicator-based spatial workflow that can be implemented using QGIS/ArcGIS and spreadsheet software and subsequently refined with more detailed local datasets, monitoring information, microclimatic analyses or hydraulic/hydrodynamic modelling.
* Support the spatial prioritization of adaptation measures and NbS/BGI interventions, helping identify areas where existing favourable conditions should be preserved and enhanced, as in Park Novi Zagreb, as well as areas where more intensive intervention is needed due to high shares of impermeable and heat-absorbing surfaces, such as the industrial-business zone of Zabok.
* Provide an evidence base for planning, investment and monitoring discussions, supporting the integration of Heat and Pluvial Flooding risk reduction into future urban development and climate-adaptation processes in both Living Labs.

#### Intended users

The tutorial is intended for municipal and city planning authorities, civil-protection actors, environmental and spatial-planning institutions, utilities, infrastructure managers, and technical teams working on climate adaptation, urban development and public-space management. It is also relevant for consultants and researchers who need a transparent and documented approach for translating climate, land-use, demographic and infrastructure datasets into a spatially explicit CRA for Heat and Pluvial Flooding.

For decision-making, the outputs are especially useful in three settings: first, in spatial and urban planning, where heat- and flood-risk overlays can help identify vulnerable areas and guide land-use, regeneration and public-space interventions; second, in investment planning, where neighbourhoods, infrastructure, public facilities or industrial areas can be prioritised according to combined risk; and third, in adaptation planning, where NbS/BGI measures can be assessed as interventions that strengthen Adaptive Capacity and contribute to reducing overall climate risk. This usage logic is aligned with the IVAVIA objective of identifying risk hotspots, clarifying the contribution of different risk components, and locating practical entry points for targeted adaptation action.

### Heat & Pluvial Flooding

#### Description and context

##### Heat

Heat is one of the principal climate-sensitive hazards affecting urban areas in the Zagreb and Krapina-Zagorje model region. In this tutorial, Heat is treated primarily as a climatologically defined hazard, represented through indicators describing the intensity, frequency and persistence of high-temperature conditions. The hazard component therefore describes the climatic conditions under which heat stress may occur, while the spatial differentiation of overall risk is determined through the interaction of Heat with Exposure, Sensitivity and Adaptive Capacity.

This distinction is important because the assessment does not attempt to reproduce detailed urban microclimatic processes. Instead, climatological heat indicators provide the common hazard signal, while spatial and functional characteristics—such as the distribution of population and assets, the characteristics of the built environment, the presence of sensitive population groups, and the availability of vegetation, shade and other adaptation measures—are represented through the remaining CRA components. In this way, areas exposed to the same broader climatic conditions may still show substantially different levels of Heat risk.

The two Living Labs illustrate this contrast particularly well. Park Novi Zagreb currently contains a relatively high proportion of green and open spaces, providing favourable conditions that should be preserved and further strengthened as urbanisation continues. Zabok’s industrial-business zone, by contrast, contains extensive built and paved surfaces and comparatively limited green infrastructure, creating conditions in which the consequences of high-temperature events may be amplified. The purpose of the CRA is therefore not only to identify where climatological Heat hazard is relevant, but to determine how local spatial conditions influence the resulting risk and where NbS/BGI measures can strengthen Adaptive Capacity.

|                   |                                                                               |             |                                                                                         |
| ----------------- | ----------------------------------------------------------------------------- | ----------- | --------------------------------------------------------------------------------------- |
| **Dimension**     | **Indicator(s)**                                                              | **Unit**    | **Purpose**                                                                             |
| Heat intensity    | Annual or seasonal maximum daily maximum temperature (TXx)                    | °C          | Characterising the magnitude of extreme high-temperature conditions                     |
| Hot-day frequency | Number of days above a selected high-temperature threshold, e.g. Tmax ≥ 30 °C | days/year   | Quantifying how frequently potentially hazardous daytime heat conditions occur          |
| Night-time heat   | Number of tropical nights, e.g. Tmin ≥ 20 °C                                  | nights/year | Identifying periods with limited nocturnal cooling and prolonged thermal stress         |
| Heat persistence  | Warm Spell Duration Index (WSDI) or equivalent heatwave-duration indicator    | days/year   | Characterising the persistence of unusually warm conditions and prolonged heat episodes |

Table 1 – Heat: key indicators tracked

##### Pluvial Flooding

Pluvial Flooding is a climate-sensitive hazard generated when intense precipitation produces surface runoff that cannot be sufficiently infiltrated, retained or conveyed by the local urban system. Unlike fluvial flooding, which is associated primarily with rivers exceeding their channel capacity, pluvial flooding may occur independently of river overflow and can affect highly urbanised areas where rainfall is rapidly transformed into surface runoff.

Within this CRA, the climatic component of Pluvial Flooding is represented primarily through indicators describing the intensity and frequency of heavy and extreme precipitation. These indicators define the meteorological conditions capable of generating pluvial-flood events. The resulting level of risk, however, also depends on the spatial and functional characteristics of the affected area. Impervious surfaces, limited infiltration opportunities, exposed buildings and infrastructure, sensitive land uses, drainage conditions and the availability of green-blue infrastructure influence how strongly an area is affected once an intense precipitation event occurs. These characteristics are therefore addressed through Exposure, Sensitivity and Adaptive Capacity rather than being treated solely as climatic hazard indicators.

The distinction is particularly relevant for the two Living Labs. Park Novi Zagreb contains substantial permeable and vegetated areas, but continued development and surface sealing may increase runoff generation if these conditions are not preserved. In the Zabok industrial-business zone, the high proportion of impermeable surfaces and limited presence of larger green and blue-green elements create a stronger need for measures that support retention, infiltration and controlled stormwater management.

|                                   |                                                                                                       |           |                                                                                                                            |
| --------------------------------- | ----------------------------------------------------------------------------------------------------- | --------- | -------------------------------------------------------------------------------------------------------------------------- |
| **Dimension**                     | **Indicator(s)**                                                                                      | **Unit**  | **Purpose**                                                                                                                |
| Extreme precipitation intensity   | Maximum 1-day precipitation amount (Rx1day)                                                           | mm/day    | Characterising the magnitude of extreme precipitation events capable of generating substantial surface runoff              |
| Heavy-precipitation frequency     | Number of days exceeding a defined heavy-precipitation threshold, e.g. ≥20 mm/day                     | days/year | Quantifying the recurrence of precipitation events with potential to generate pluvial flooding                             |
| Very wet-day frequency            | Frequency of precipitation days exceeding the local 95th percentile                                   | days/year | Capturing unusually intense precipitation relative to the local climatological baseline                                    |
| Short-duration rainfall intensity | Maximum hourly or other selected sub-daily precipitation intensity, where suitable data are available | mm/hour   | Representing short-duration rainfall extremes particularly relevant for rapid urban surface runoff and drainage exceedance |

Table 2 – Pluvial Flooding: key indicators tracked

##### Joint CRA context

For both hazards, the analytical principle is therefore similar: climate indicators define the magnitude and frequency of the hazard, while Exposure, Sensitivity and Adaptive Capacity determine how those climatic conditions translate into spatially differentiated risk. This separation is consistent with the IVAVIA-based structure used throughout the tutorial and allows the contribution of individual risk components to remain transparent. NbS/BGI are consequently assessed within Adaptive Capacity, where their existing or potential contribution to shading, cooling, infiltration, retention and broader risk-management capacity can be evaluated through the comparison of baseline and NbS-enhanced scenarios.

#### Data sources and tools

The CRA combines meteorological and climate information with spatial, demographic, infrastructure and institutional datasets in order to calculate the selected indicators for Heat and Pluvial Flooding. In practice, the workflow is designed so that most spatial processing can be carried out in a GIS environment, while climate-index calculation, tabular scoring, normalisation and aggregation can be performed using spreadsheet software and, where required, Python or R.

For replicability, the tutorial distinguishes between preferred Croatian or locally maintained datasets and open European or global alternatives. Croatian and local datasets should be used whenever available because they are generally better aligned with local planning practice, administrative boundaries, infrastructure systems and the spatial scale of the Park Novi Zagreb and Zabok Living Labs. European and global datasets are primarily intended as gap-fillers or as transferable alternatives when the methodology is replicated in other regions.

| **Data type**                                                            | **Source / repository**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | **Role in workflow**                                                                                                                                                                                | **Open/EU alternative**                                                                                                                                       |
| ------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Meteorological series - observed temperature and precipitation data      | DHMZ - [Request for meteorological data and information](https://meteo.hr/proizvodi_e.php?section=proizvodi_usluge\&param=services) ([Meteorological](https://meteo.hr/infrastruktura_e.php?section=mreze_postaja\&param=pmm\&el=glavne), [climatological](https://meteo.hr/infrastruktura_e.php?section=mreze_postaja\&param=pmm\&el=klimatoloske) and [precipitation](https://meteo.hr/infrastruktura_e.php?section=mreze_postaja\&param=pmm\&el=kisomjerne) stations)                                                                                                                                                                | Calculation of Heat hazard indicators (hot days, tropical nights, number and duration of heatwaves) and Pluvial Flooding hazard indicators (Rx1day, heavy-rainfall days and consecutive rainy days) | [ERA5-Land](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-land?tab=overview) or [Climdex Indices](https://www.climdex.org/learn/indices/)        |
| Future climate scenario data                                             | [RegCM4 outputs](https://repozitorij.meteo.hr/en/object/meteo:3) on HPC VELEbit, 12.5 km, [Eight National Communication under UNFCCC](https://klima.hr/razno/publikacije/8NIKP_DHMZ_en.pdf)                                                                                                                                                                                                                                                                                                                                                                                                                                             | Assessment of projected changes in temperature extremes, heatwaves and extreme-precipitation indicators                                                                                             | [EURO-CORDEX](https://www.euro-cordex.net/) if local RegCM4 outputs are not available                                                                         |
| DEM / terrain derivatives                                                | [DGU](https://dgu.gov.hr/proizvodi-i-usluge/podnesite-zahtjev-91/91) (LIDAR 1m resolution – [request](https://dgu.gov.hr/UserDocsImages/dokumenti/Pristup%20informacijama/Podnesi%20zahtjev/PODACI%20ZA%20PONOVNU%20UPORABU/ZAHTJEV%20-%20LIDAR%20PODACI.pdf?vel=189120)) / county terrain data (EPSG: 3765)                                                                                                                                                                                                                                                                                                                            | Identification of concave-relief areas and terrain conditions that may favour surface-water accumulation                                                                                            | [Copernicus DEM](https://documentation.dataspace.copernicus.eu/Data/Others/CCM.html#copernicus-dem)                                                           |
| Land use, sealed surfaces, building and green infrastructure             | [DGU](https://geoportal.nipp.hr/geonetwork/srv/hrv/catalog.search#/metadata/c1e2150d-1131-4da5-b349-7fe565c46656), GeoHub Zagreb ([Vegetation and Land type](https://geohub-zagreb.hub.arcgis.com/maps/bb0a80fa9d9248ec88d11276e97ca345), [True Land use](https://geohub-zagreb.hub.arcgis.com/maps/01320ea579b5425380b26a19c348afa4), [3D buildings](https://geohub-zagreb.hub.arcgis.com/maps/2ef387b28ebf415690189f4b5f2bb44f)), [ISPU](https://ispu.mgipu.hr/#/) (Green Infrastructure Registry), [Corine](https://geoportal.nipp.hr/geonetwork/srv/hrv/catalog.search#/metadata/b5753807-9756-4029-9535-3057f1ddd564) (EPSG: 3765) | Percentage of sealed area, building characteristics, accessibility to parks/green infrastructure and share of urban BGI                                                                             | [Corine / CLCplus Backbone](https://land.copernicus.eu/en/products/clc-backbone?tab=datasets)                                                                 |
| Vegetation and tree-canopy data                                          | [ENVI](http://servisi.azo.hr/tlo/wfs?request=getCapabilities), [Copernicus HRL](https://land.copernicus.eu/en/products/high-resolution-layer-forests-and-tree-cover)                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Tree-canopy density and supporting information for urban BGI-related Adaptive Capacity                                                                                                              | [Copernicus HRL Tree Cover](https://land.copernicus.eu/en/products/high-resolution-layer-forests-and-tree-cover)                                              |
| Population, demographic and socioeconomic data                           | [DZS census](https://podaci.dzs.hr/media/td3jvrbu/popis_2021-stanovnistvo_po_gradovima_opcinama.xlsx) and municipal statistics ([Zagreb](https://zagreb.hr/stanovnistvo/1041), [KZZ](https://kzz.hr/dokumenti/registri-i-baze-podataka-asset-lista/))                                                                                                                                                                                                                                                                                                                                                                                   | Sensitivity indicators for CRA analysis                                                                                                                                                             | [WorldPop](https://www.worldpop.org/) or [Eurostat grids](https://ec.europa.eu/eurostat/web/gisco/geodata/population-distribution/population-grids) if needed |
| Public drinking-water points                                             | GeoHub Zagreb ([Public drinking points](https://geohub-zagreb.hub.arcgis.com/maps/c25467a879ed4203b9c6152a66a21bee))                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Number/density of publicly accessible drinking fountains for the Heat Adaptive Capacity indicator                                                                                                   | OpenStreetMap (GeoFabrik)                                                                                                                                     |
| Infrastructure, public utilities and technical-system data               | [DGU Geoportal](https://dgu.gov.hr/proizvodi-i-usluge/podaci-topografske-izmjere/temeljna-topografska-baza/183), [GeoHub Zagreb](https://geohub-zagreb.hub.arcgis.com/) / local layers (EPSG: 3765)                                                                                                                                                                                                                                                                                                                                                                                                                                     | Exposure indicators for CRA analysis                                                                                                                                                                | OpenStreetMap (GeoFabrik) for screening use                                                                                                                   |
| Historical event, monitoring, warning and emergency-response information | DHMZ ([Warning system](https://meteo.hr/naslovnica-upozorenja-zupanije.php?tab=upozorenja)), [SRUUK](https://civilna-zastita.gov.hr/sruuk-sustav-za-rano-upozoravanje-i-upravljanje-krizama/7097) (Early Warning and Crisis Management System), Local civil-protection authorities                                                                                                                                                                                                                                                                                                                                                      | Historical occurrence of pluvial flooding, heat-warning arrangements, flood monitoring and early-warning capability, and operational preparedness                                                   | [METEOALARM](https://meteoalarm.org/en/live/) (EUMETNET) / national or European alert platforms                                                               |
| Planning and budget documents                                            | Spatial plans ([Zagreb](https://zagreb.hr/vazeci-prostorni-planovi/60656), [Zabok](https://www.zabok.hr/prostorni-i-drugi-planovi-vazeci-plan/)), Strategic and Development Plans ([Zagreb](https://zagreb.hr/strategijski-planovi-i-programi/47768), [Zabok](https://www.zabok.hr/stratesko-planiranje/))                                                                                                                                                                                                                                                                                                                              | Adaptation capacity indicators for CRA analysis                                                                                                                                                     | No direct substitute; use local documentation                                                                                                                 |

Table 3 – used data, an alternative dataset to replicate the assessment outside the study area, when available.

* Climate change effects

_A specific point for future scenario analysis is the use of RegCM4 climate-modelling outputs produced on the HPC VELEbit system at 12.5 km resolution. The Croatian meteorological repository explicitly links RegCM4 simulations to the 12.5 km VELEbit integration set, and these outputs are appropriate for deriving scenario deltas for the temperature and precipitation indicators used in this CRA._

The following tools can be used in the IVAVIA-based Climate Risk Assessment for the indicator value calculation and aggregation, weighting, overall risk calculation, including spatial and statistical presentation of the CRA results. GIS platforms (such as QGIS or ArcGIS Pro) serve as the technical processing environment for harmonizing spatial datasets, managing vector and raster layers, performing reclassification and class-based weighting, executing overlay and raster-calculator operations, extracting zonal and proximity statistics, aggregating results to the chosen reporting units, and producing the final analytical and cartographic outputs required for CRA. Spreadsheet software (such as Excel) serves as the tabular computation and transparency environment for organizing indicator tables, applying normalization rules, assigning weights, calculating composite indices through arithmetic aggregation, checking consistency of formulas and class scores, and documenting the intermediate and final values used in the CRA. Python or R serves as the scripting and analytical environment for automating climate indicators calculation, preprocessing large climate datasets, running statistical and time-series analyses, applying normalization and weighting routines reproducibly, and generating consistent analytical outputs that can be transferred to spreadsheet-based stages of the CRA.

| **Tool**                                                                     | **Type**                  | **Role**                                                                                                                                                                                                                                                                                      |
| ---------------------------------------------------------------------------- | ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [QGIS](https://qgis.org/)                                                    | Open-source GIS platform  | Harmonisation of spatial datasets, clipping, intersection and overlay analysis, proximity analysis, zonal statistics, derivation of sealed-area and green-area shares, analysis of access to parks, DEM-based identification of concave terrain, spatial aggregation and final map production |
| [ArcGIS Pro](https://www.esri.com/en-us/arcgis/products/arcgis-pro/overview) | Proprietary GIS platform  | Harmonisation of spatial datasets, clipping, intersection and overlay analysis, proximity analysis, zonal statistics, derivation of sealed-area and green-area shares, analysis of access to parks, DEM-based identification of concave terrain, spatial aggregation and final map production |
| Excel workbook / equivalent spreadsheet                                      | Aggregation and reporting | Organisation of indicator values, class definition, normalisation, threshold values/boundaries, weighting, calculation of component scores and final CRA aggregation                                                                                                                          |
| Python or R (optional)                                                       | Climate-index processing  | Automated calculation of temperature and precipitation indices, including hot days, tropical nights, heatwave statistics, Rx1day, heavy-rainfall days and consecutive rainy days; processing of longer time series and reproducible normalisation/aggregation routines                        |

Table 4 – used tools and role in the workflow, when available a free similar alternative to proprietary solution is provided

#### Methodology

In the IVAVIA-based Climate Risk Assessment, **Heat and Pluvial Flooding are analysed as two separate climate hazards** through the same risk framework. The assessment distinguishes four principal components: **Hazard (H)**, **Exposure (EX)**, **Sensitivity (SE)** and **Adaptive Capacity (AC)**. Hazard describes the intensity, frequency or persistence of the relevant climatic conditions; Exposure describes the presence of people, assets and spatial elements that may be affected; Sensitivity describes characteristics that increase the potential severity of impacts; and Adaptive Capacity describes the ability of the system to anticipate, reduce, cope with and recover from those impacts.

![](../../.gitbook/assets/croatia-zagreb-zabok-heat-pluvial_image6.png)

Figure 6 - IVAVIA based Climate Risk Assessment framework

For **Heat**, the hazard component is determined primarily from climatological temperature indicators: hot days, tropical nights, the number of heatwaves and the duration of heatwaves. Urban form and land-cover characteristics are not incorporated into the Heat hazard itself. Instead, conditions such as population density, sealed surfaces, building height, sensitive population groups, access to green infrastructure, tree canopy, drinking-water availability and warning systems are represented through Exposure, Sensitivity and Adaptive Capacity. This separation allows the CRA to distinguish the regional climatic heat signal from the local spatial and functional conditions that determine how strongly that hazard translates into risk.

![](../../.gitbook/assets/croatia-zagreb-zabok-heat-pluvial_image7.jpg)

Figure 7 – Impact chain workflow for Heat

For **Pluvial Flooding**, the hazard component is represented by precipitation indicators describing the magnitude and persistence of rainfall conditions capable of generating rapid surface runoff: maximum 1-day precipitation (Rx1d), the number of days with heavy rainfall above 50 mm, and the number of consecutive rainy days with precipitation above 1 mm. The local conditions that influence the consequences of such events are represented in the remaining CRA components, including population density, sealed surfaces, critical infrastructure, vulnerable population, previous occurrence of pluvial flooding, concave relief, urban BGI, drainage-system functionality, operational preparedness and flood monitoring or early-warning capability. The assessment therefore provides an indicator-based representation of pluvial-flood risk rather than a substitute for detailed hydraulic or hydrodynamic modelling.

![](../../.gitbook/assets/croatia-zagreb-zabok-heat-pluvial_image8.jpg)

Figure 8 - Impact chain workflow for Pluvial Flooding

In both hazard assessments, Vulnerability (V) is derived from the interaction between Sensitivity and Adaptive Capacity. Sensitivity expresses how strongly the exposed system may be affected, while Adaptive Capacity expresses the ability to prevent or reduce impacts, prepare for hazardous conditions, respond effectively and recover. Hazard, Exposure and Vulnerability are subsequently aggregated to derive the overall climate-risk score. The same conceptual structure is used for Heat and Pluvial Flooding, while each hazard retains its own set of indicators and produces a separate risk assessment for the selected spatial reporting units.

Indicators are the operational variables that translate the conceptual CRA components into measurable values. They are selected to represent each component in a transparent, data-based and scale-appropriate way and are subsequently normalised, weighted and aggregated into composite component scores. Several indicators are shared by the two assessments - for example population density, percentage of sealed area, vulnerable population and the share of urban BGI - but their analytical role is interpreted in relation to the specific hazard and its impact pathway.

Within this methodology, **Nature-based Solutions (NbS) and Blue-Green Infrastructure (BGI) are incorporated within Adaptive Capacity**, rather than treated as a separate fifth CRA component. Existing NbS/BGI conditions are represented through the relevant Adaptive Capacity indicators, while an NbS-enhanced scenario can be constructed by modifying only those indicators that are directly affected by planned or implemented measures. This allows the baseline and NbS-enhanced scenarios to be compared without implying that NbS directly change the climatological hazard indicators unless such physical effects are assessed through dedicated modelling.

|                       |                           |                                                                                        |
| --------------------- | ------------------------- | -------------------------------------------------------------------------------------- |
|                       | **Subcomponent**          | **Indicator**                                                                          |
| **Hazard**            | Temperature extremes      | Hot days (Tmax >= 30 °C)                                                               |
|                       |                           | Tropical nights (Tmin > 20 °C)                                                         |
|                       | Heatwave characteristics  | Number of heatwaves                                                                    |
|                       |                           | Duration of heatwaves                                                                  |
| **Exposure**          | Population exposure       | Average population density (number of inhabitants / km²)                               |
|                       | Built environment         | Percentage of sealed area (%)                                                          |
|                       |                           | Average height of buildings in the area (%, m/ha)                                      |
| **Sensitivity**       | Demographic sensitivity   | Share of population in sensitive groups (%) (<15, >65)                                 |
|                       | Social sensitivity        | Share of vulnerable population (%)                                                     |
|                       | Green-space accessibility | Share of population outside of 300 m distance to nearest park/green infrastructure (%) |
| **Adaptive capacity** | NbS adaptive capacity     | Share of urban BGI in the urban area of the city (%)                                   |
|                       |                           | Tree canopy density in area (%)                                                        |
|                       | General adaptive capacity | Availability of public drinking fountains inside the 500 m radius in the area          |
|                       |                           | System for warning residents about the occurrence of heatwaves                         |

Table 5 - Heat / Urban Heat Island - Climate hazard indices, exposure factors, sensitivity parameters, and adaptive capacity indicators relevant to the observed hazard of Heat in Labs Park Novi Zagreb and Zabok

|                       |                             |                                                           |
| --------------------- | --------------------------- | --------------------------------------------------------- |
|                       | **Subcomponent**            | **Indicator**                                             |
| **Hazard**            | Extreme precipitation       | Maximum 1-day precipitation (Rx1d)                        |
|                       |                             | Number of days with heavy rainfall (> 20 mm)              |
|                       | Rainfall persistence        | Number of consecutive rainy days (precipitation > 1 mm)   |
| **Exposure**          | Population exposure         | Average population density (number of inhabitants / km²)  |
|                       | Surface sealing             | Percentage of sealed area (%)                             |
|                       | Critical infrastructure     | Share of critical infrastructure in flood-prone areas (%) |
| **Sensitivity**       | Social sensitivity          | Share of vulnerable population (%)                        |
|                       | Historical flood occurrence | Occurrence of pluvial floods in the area of Novi Zagreb   |
|                       | Topographic sensitivity     | Percentage of areas in concave relief                     |
| **Adaptive capacity** | NbS adaptive capacity       | Share of urban BGI in the urban area of the city (%)      |
|                       | General adaptive capacity   | Functionality of the public drainage system               |
|                       |                             | Readiness of operational forces for flood protection      |
|                       |                             | Flood monitoring and early-warning capability             |

Table 6 - Pluvial flooding - Climate hazard indices, exposure factors, sensitivity parameters, and adaptive capacity indicators relevant to the observed hazard of Pluvial flooding in Labs Park Novi Zagreb and Zabok

##### Step 1 - Data acquisition and preparation

**Preparing meteorological, spatial and statistical data**

The first step is to assemble the meteorological, spatial, statistical and institutional datasets required for the selected Heat and Pluvial Flooding indicators and prepare them in a consistent format for the later CRA calculations. All spatial datasets should be transformed to a common coordinate reference system, checked for geometry and attribute consistency, and clipped to the respective Living Lab boundaries. Raster datasets should also be aligned to a common extent and suitable resolution, while vector datasets should retain the attributes needed for later calculation of areas, shares, counts, densities or distances.

Observed temperature and precipitation time series should be prepared for a common climatological baseline period, preferably 1991–2020 or the latest sufficiently complete 30-year period. Temperature data should support later calculation of hot days, tropical nights, heatwave frequency and heatwave duration, while precipitation data should support calculation of Rx1d, heavy-rainfall days and consecutive rainy days. The preparation stage should focus on data completeness, consistency and spatial representativeness rather than on indicator calculation itself.

Spatial datasets should cover the main characteristics relevant to both hazards, including population distribution, sealed surfaces, buildings, green and blue-green infrastructure, tree canopy, terrain and critical infrastructure. Shared datasets, such as sealed surfaces and urban BGI, should preferably be prepared once and then applied consistently in both CRA workflows.

Statistical and demographic data should be organised in a format that allows them to be linked to the selected spatial reporting units. Institutional and operational information - such as heat-warning systems, drainage functionality, flood-response readiness and monitoring capacity - should be compiled from relevant authorities and technical documentation, with the source, date and spatial applicability clearly recorded. Historical pluvial-flood information should also be georeferenced or assigned to analysis units where reliable records are available. In the table below is shown the recommended preparation structure of meteorological, spatial, and statistical data.

|                                               |                                                                                                                   |                                                                            |
| --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| **Data group**                                | **Main preparation**                                                                                              | **Prepared output for CRA**                                                |
| **Temperature series**                        | Quality and completeness check; selection of common baseline period; association with relevant station/grid cells | Time series suitable for calculation of Heat hazard indicators             |
| **Precipitation series**                      | Quality and completeness check; common baseline period; preparation of daily precipitation totals                 | Time series suitable for calculation of Pluvial Flooding hazard indicators |
| **Population and demographic data**           | Harmonisation of statistical units; linkage to analysis/reporting units                                           | Population density and sensitivity variables                               |
| **Buildings and sealed surfaces**             | CRS harmonisation, clipping and geometry/attribute check                                                          | Spatial layers suitable for area, density and building-form calculations   |
| **Green/BGI and tree-canopy data**            | Harmonisation and clipping; preparation for area, coverage and proximity analysis                                 | Layers for green-space accessibility and Adaptive Capacity indicators      |
| **Terrain data**                              | CRS and resolution harmonisation; clipping to Living Lab areas                                                    | DEM suitable for later identification of concave terrain                   |
| **Critical infrastructure and public assets** | Geometry check, classification and clipping                                                                       | Spatial features suitable for exposure and accessibility analysis          |
| **Historical-event information**              | Compilation, validation and georeferencing where possible                                                         | Spatial or tabular record of previous pluvial-flood occurrence             |
| **Institutional and operational information** | Review of plans, warning systems, drainage information and preparedness documentation                             | Documented evidence for later class-based Adaptive Capacity scoring        |

Table 7 – Main data preparation steps for Heat and Pluvial Flooding CRA

##### Step 2 - Model setup and run

Critical determinants of vulnerability analysis based on risk determination depend on the hazards' type and intensity and the likelihood of their future occurrence. The risk is defined as a combination of the probability of hazard occurrence and the estimated adverse impact and consequences they may cause to vulnerable and exposed objects and people within the analysis area. In other words, indicators will be class-based, normalised, and combined with weighted means to produce composite H/EX/V and a RISK=f (H, EX, V) index for baseline vs. NbS scenarios.&#x20;

In the IVAVIA methodology, normalisation and aggregation are key steps in constructing composite indicators for climate risk and vulnerability assessment. IVAVIA distinguishes between two types of normalisation: &#x20;

1. &#x20;Min-max normalisation (for metric scales) - Indicator values are transformed into a range between 0 and 1 using:&#x20;

![](../../.gitbook/assets/croatia-zagreb-zabok-heat-pluvial_image9.png)

This method ensures compatibility among indicators with different units or scales. The choice of X<sub>min</sub> and X<sub>max</sub> can be based either on the dataset (with or without the use of winsorizing at P5/P95) or on expert-defined thresholds to make sure normalised scores represent meaningful vulnerability gradients.&#x20;

2. &#x20;Class-based normalisation (for ordinal or nominal scales) - non-metric data are categorised into ordered classes (typically five), ranging from optimal to critical. Each class corresponds to a defined range on the normalised 0–1 scale, e.g., 0.1 for “optimal” up to 0.9 for “critical”. This method converts qualitative information into a quantitative form suitable for aggregation.&#x20;

The weighted arithmetic mean is the principal aggregation method in IVAVIA. It combines normalised indicators by multiplying each indicator (I<sub>i</sub>) by its assigned weight (w<sub>i</sub>) and dividing the sum by the total weight:&#x20;

![](../../.gitbook/assets/croatia-zagreb-zabok-heat-pluvial_image10.png)

This approach is transparent and easy to interpret, but allows full compensability, meaning high values in one indicator can offset low values in another. According to the IVAVIA methodology, vulnerability (V) encompasses both sensitivity (S, the degree to which a system is affected by climate stressors) and adaptive capacity (AC, the system's ability to adjust, cope, or recover). These two dimensions are combined into a composite vulnerability index using the aggregation method of weighted arithmetic mean, in which the composite sensitivity (S) and adaptive capacity (AC) (Note 1)  indicators are multiplied by their assigned weight (w) and divided by the sum of the total weight:&#x20;

![](../../.gitbook/assets/croatia-zagreb-zabok-heat-pluvial_image11.png)

In the same way, the risk (R) value is calculated, which encompasses hazard (H), exposure (EX) and vulnerability (V) indicators and their assigned weight:&#x20;

![](../../.gitbook/assets/croatia-zagreb-zabok-heat-pluvial_image12.png)

**Hazard indicator calculation based on frequency**

For both **Heat and Pluvial Flooding**, the climatic hazard indicators are calculated for each individual year of the selected baseline period, preferably a complete **30-year climatological period**. This annual calculation allows the CRA to account not only for the magnitude of climatic extremes, but also for how frequently hazardous conditions occur over time.

For the **Heat hazard**, annual calculations include the number of hot days and tropical nights, together with the annual number and duration of heatwaves according to the heatwave definition adopted for the assessment. For **Pluvial Flooding**, annual calculations include maximum 1-day precipitation (Rx1d), the number of heavy-rainfall days above 20 mm, and the number of consecutive rainy days with precipitation above 1 mm.

Because the selected indicators have different units and statistical characteristics, the raw annual values should not be combined directly. Instead, the annual value of each indicator is assigned to an **indicator-specific hazard class** and converted to a standardised score between **0 and 1**. Thresholds defining the individual classes should be established separately for each indicator on the basis of its climatological meaning, observed data distribution and, where available, relevant established thresholds. The same thresholds must be applied consistently to both Living Labs and to any later scenario comparison.

The frequency over the 10-year period is assigned to predefined hazard classes as in the following table:

|                                                                |                        |
| -------------------------------------------------------------- | ---------------------- |
| Frequency of an extreme event (hazard) during a 10-year period | Hazard indicator value |
| > 25                                                           | 1,0                    |
| 10 - 25                                                        | 0,75                   |
| 5 - 10                                                         | 0,50                   |
| 1 - 5                                                          | 0,25                   |
| 0                                                              | 0                      |

Table 8 - Frequency of an extreme event in a 10-year period and hazard indicators value

This means that normalization is not applied as a continuous min–max transformation of the raw temperature or precipitation values, but through a **class-based normalization of hazard occurrence and intensity**, in which the annual frequency, duration or magnitude of relevant Heat and Pluvial Flooding conditions is translated into an ordinal hazard score. In practice, this makes the hazard component easier to interpret within the CRA, because it shows how often and how strongly hazardous climatic conditions occur and converts them into a standardized score that can be compared with the other CRA components. Where a 30-year climatological period is used, the annual values should be assessed consistently across the full baseline period so that the resulting hazard score reflects the longer-term recurrence and severity of Heat and Pluvial Flooding conditions rather than a single short-term extreme period.

**Spatial and statistical indicators calculation**

Spatial and statistical datasets will be transformed into indicator values through GIS-based spatial analysis and tabular calculation, primarily by using operations such as intersect, clip, overlay, and zonal or summary statistics to quantify the relevant spatial shares, percentages, counts, lengths, or areas of exposed and sensitive elements within the defined hazard or susceptibility zones. In this way, exposure and sensitivity indicators are expressed as measurable values such as the share of buildings, road length, population, agricultural land, or tree-cover deficit located in the relevant classes or analysis units, after which they can be standardized and incorporated into the CRA framework. These raw values are then used as the basis for the later normalization and aggregation steps within the CRA framework.

Where sufficiently detailed spatial or statistical data are not available, the indicator value will be assigned through an ordinal scoring approach based on expert judgement, using clearly defined qualitative classes and transparent justification. This ensures that the assessment remains operational even in data-poor cases, while still preserving consistency with the overall indicator-based methodology.

**Definition and application of thresholds**

Thresholds and normalization rules are used to convert indicators expressed in different units and scales into comparable values between 0 and 1. Their definition therefore has a direct influence on the interpretation of the CRA results and should be transparent, thematically relevant and applied consistently across both Living Labs and all assessed scenarios.

For climatic hazard indicators, two types of thresholds should be distinguished. Event-definition thresholds determine when a specific climatic condition occurs, for example a hot day, tropical night, heatwave, heavy-rainfall day or rainy day. These thresholds are applied to the original meteorological time series to calculate the corresponding annual frequency, duration or magnitude. After the raw hazard indicator has been calculated, classification thresholds are used to convert its value into a standardized hazard score between 0 and 1.

For spatial and statistical indicators, normalization depends on the characteristics of the underlying variable. Continuous indicators, such as population density, percentage of sealed area, tree-canopy density or distance-based measures, may be normalized using a min–max transformation where the observed range provides a meaningful representation of differences between the analysed units. However, purely data-driven minimum and maximum values should not be used automatically where they would produce misleading or highly sample-dependent scores.

Where meaningful reference values are available, empirical, literature-based, regulatory or expert-defined thresholds can instead be used to establish classes representing progressively higher or lower levels of Exposure, Sensitivity or Adaptive Capacity. This approach is particularly useful where the relationship between an indicator and climate risk is not linear, or where a specific value has practical significance—for example, accessibility to green infrastructure within a defined distance or a level of surface sealing associated with substantially reduced infiltration.

For qualitative and institutional indicators, such as the functionality of the drainage system, availability of warning systems or readiness of operational forces, class-based normalization should be used. Clearly defined ordinal categories can be translated into standardized values between 0 and 1, provided that the criteria for assigning each class are documented and supported by available evidence.

The choice between min–max normalization and predefined thresholds should therefore depend on the nature of the indicator, the quality and distribution of the available data, and its thematic relationship with the assessed hazard. Where sufficient evidence exists, thresholds that represent meaningful changes in risk conditions are preferable to arbitrary statistical breaks. Where such thresholds cannot be justified, min–max normalization provides a transparent and replicable alternative.

Finally, the direction of each indicator must be defined before aggregation. For Hazard, Exposure and Sensitivity, higher normalized values generally represent higher risk contribution. For Adaptive Capacity, higher values represent stronger capacity and are therefore scored positively before being inverted or otherwise incorporated into the Vulnerability calculation according to the adopted IVAVIA formulation

**Indicator weighting of CRA components**

Indicator weighting is defined according to the relative influence that each indicator is expected to have on the overall score of its component, based on expert judgement supported by a clear methodological and logical explanation. At the same time, weights also reflect the empirical certainty and quality of the underlying data, so indicators derived from more reliable, up-to-date, and higher-resolution datasets can justifiably receive a stronger role than those based on lower-quality or more uncertain information. Where a justified expert-based differentiation of indicator importance is not possible, equal weighting may be applied as a fallback option, although this introduces a higher level of uncertainty because it assumes all indicators contribute equally to the component score.

##### Step 3 - Analysis and interpretation

Step 3 represents the baseline analysis stage, in which the normalized and weighted indicators are aggregated into the main CRA components and, finally, into an overall **Risk score**. Heat and Pluvial Flooding are assessed separately, but both follow the same IVAVIA-based structure: **Hazard, Exposure, Sensitivity, Adaptive Capacity, Vulnerability and Risk**.

Interpretation should proceed from the individual component scores toward the final Risk score. This is important because a similar overall risk level can result from very different combinations of climatic pressure, exposure, sensitivity and capacity to adapt.

**Hazard analysis**

The **Hazard** component represents the climatic conditions that can generate Heat or Pluvial Flooding impacts. For each hazard, the relevant normalized climatic indicators are weighted individually and aggregated into a **single composite Hazard score**. A higher Hazard score indicates that the climatic conditions associated with the respective hazard are more frequent, intense or persistent. Hazard therefore represents the climatic pressure acting on the assessed area, while the actual level of risk also depends on what is exposed and how vulnerable the affected system is.

**Exposure and Sensitivity analysis**

**Exposure** represents the presence of people, buildings, infrastructure and other elements that may be affected by the hazard. A higher Exposure score means that a larger share or concentration of relevant elements is potentially subject to climate-related impacts.

**Sensitivity** describes how strongly the exposed system may be affected once the hazard occurs. It reflects characteristics that can increase the severity of impacts, such as social vulnerability, spatial configuration, accessibility or physical conditions of the urban environment.

The Exposure and Sensitivity scores are calculated by aggregating their respective normalized indicators according to the assigned individual weights.

**Adaptive Capacity and Vulnerability**

**Adaptive Capacity** represents the ability of the area to anticipate, reduce, cope with and recover from Heat or Pluvial Flooding impacts. It may include institutional, technical, spatial and Nature-based Solution or blue-green infrastructure measures.

General and NbS-related measures are treated as **types of Adaptive Capacity**, rather than as separately weighted subcomponents. Each indicator receives its own weight and contributes directly to one overall Adaptive Capacity score. A higher score therefore represents stronger capacity to reduce potential impacts. For the calculation of Vulnerability, Adaptive Capacity is first converted into **Lack of Adaptive Capacity**:

![](../../.gitbook/assets/croatia-zagreb-zabok-heat-pluvial_image13.png)

Vulnerability is then calculated by combining **Sensitivity and Lack of Adaptive Capacity** using a **60:40 weighting**:

![](../../.gitbook/assets/croatia-zagreb-zabok-heat-pluvial_image14.png)

Sensitivity is given a somewhat higher weight because its indicators are generally derived from better-defined spatial and statistical datasets, which provides a higher level of analytical confidence. By contrast, several Adaptive Capacity indicators rely on ordinal or expert-based assessment, particularly where they represent institutional effectiveness, planning readiness or policy capacity that cannot be measured as consistently through standardized quantitative data.

This weighting therefore preserves the importance of Adaptive Capacity while giving slightly greater influence to the more empirically robust Sensitivity component.

**Baseline Result**

The baseline result represents the current climate-risk condition of the Living Lab and serves as the reference for comparison with future climate and adaptation scenarios.

![](../../.gitbook/assets/croatia-zagreb-zabok-heat-pluvial_image15.png)

Figure 9 - Illustrative example of baseline scenario CRA for the climate risk of Heat of the Lab area Park Novi Zagreb

The baseline analysis should identify not only areas with higher or lower overall Risk, but also the dominant drivers behind those results. This allows the CRA to support spatial prioritization and adaptation planning by distinguishing whether risk reduction should focus primarily on reducing Exposure, lowering Sensitivity, strengthening Adaptive Capacity, or addressing several components simultaneously.

The purpose of the analysis is therefore not only to produce a final numerical Risk score, but to provide a transparent explanation of **how the individual CRA components contribute to that score and which factors offer the most relevant entry points for adaptation**.

##### Step 4 - NbS testing for Heat and Pluvial flooding risk mitigation

The CRA for Heat and Pluvial Flooding should be carried out through **three comparable scenarios**, using the same IVAVIA structure and indicator framework in each case so that changes in risk can be interpreted consistently:

1. Baseline scenario
2. Future climate-change scenario
3. Future climate-change + NbS scenario

**The baseline scenario** represents current or recent conditions in the Living Lab. Hazard is calculated from observed climatic conditions, while Exposure, Sensitivity and Adaptive Capacity reflect the existing spatial, demographic, infrastructural and institutional situation. This scenario provides the reference risk level against which the future scenarios are compared and helps identify the current drivers and spatial patterns of Heat and Pluvial Flooding risk.

In the **future climate-change scenario**, the same CRA structure and calculation method are retained, but the climatic Hazard component is updated using projected future climate conditions.

For Heat, this reflects projected changes in the occurrence, intensity and persistence of high-temperature conditions. For Pluvial Flooding, it reflects projected changes in extreme and persistent precipitation conditions relevant to surface-water flooding.

Exposure, Sensitivity and Adaptive Capacity should generally remain unchanged from the baseline unless there is sufficiently reliable information to justify their modification. This allows the scenario to isolate the influence of climate change on the Hazard component and consequently on the overall Risk score.

**The future climate-change + NbS scenario** retains the future climatic Hazard conditions from the previous scenario while introducing planned or implemented Nature-based Solutions and blue-green infrastructure measures through the Adaptive Capacity component.

**NbS-related measures** should be reflected by adjusting the relevant Adaptive Capacity indicators according to the expected or planned improvement. General and NbS-related indicators remain part of the same overall Adaptive Capacity component and are weighted individually rather than being treated as separately weighted subcomponents. An increase in Adaptive Capacity reduces Lack of Adaptive Capacity, which in turn reduces Vulnerability and can therefore lower the final Risk score. This scenario makes it possible to assess how strengthening Adaptive Capacity through NbS can partially offset the increase in risk associated with future climatic conditions.

|                                 |                 |                                     |                                     |                                            |                                                            |
| ------------------------------- | --------------- | ----------------------------------- | ----------------------------------- | ------------------------------------------ | ---------------------------------------------------------- |
| **Scenario**                    | **Hazard**      | **Exposure**                        | **Sensitivity**                     | **Adaptive Capacity**                      | **Main purpose**                                           |
| **Baseline**                    | Current climate | Current conditions                  | Current conditions                  | Current conditions                         | Establish the reference risk level                         |
| **Future climate change**       | Future climate  | Baseline unless justified otherwise | Baseline unless justified otherwise | Baseline unless justified otherwise        | Isolate the effect of climate change on risk               |
| **Future climate change + NbS** | Future climate  | Baseline unless justified otherwise | Baseline unless justified otherwise | Improved according to planned NbS measures | Assess the potential contribution of NbS to risk reduction |

Table 9 – Scenario structure for testing NbS within the Heat and Pluvial Flooding CRA

Comparison of the three scenarios should focus not only on changes in the final Risk score, but also on the way individual CRA components contribute to those changes. In particular, the comparison between the **future climate-change** and **future climate-change + NbS** scenarios shows how improvements in Adaptive Capacity can reduce Vulnerability under the same future climatic conditions.

Within this indicator-based CRA, NbS scenario testing represents a **relative change in Adaptive Capacity and resulting Risk**, rather than a direct simulation of temperature reduction, flood depth or runoff volume. Such physical effects would require additional microclimate or hydraulic modelling.

![](../../.gitbook/assets/croatia-zagreb-zabok-heat-pluvial_image16.png)

Figure 10- Illustrative example of future climate-change + NbS scenario CRA for the climate risk of Heat of the Lab area Park Novi Zagreb

In conclusion, this tutorial demonstrates how an IVAVIA-based Climate Risk Assessment can support the assessment of **Heat and Pluvial Flooding risks** in urban and peri-urban areas. Its value lies not only in producing a final Risk score, but also in making the main drivers of risk visible and comparable through the separate analysis of Hazard, Exposure, Sensitivity and Adaptive Capacity.

For spatial-planning authorities, infrastructure managers, civil-protection services and other local stakeholders, the CRA can help identify areas where climate-related pressures are combined with higher exposure or vulnerability and where adaptation measures should therefore be prioritized. It also provides a structured basis for comparing present conditions with future climate scenarios and for examining how planned adaptation measures may reduce Vulnerability and overall Risk.

Nature-based Solutions and blue-green infrastructure should be understood as an **integral part of Adaptive Capacity**, complementing institutional, technical, planning and operational measures. Their contribution is therefore assessed through the indicators they influence rather than as a separate risk component.

The main purpose of the CRA is to support **spatial prioritization and adaptation planning** by showing where risk is concentrated, which factors are driving it, and where improvements in Adaptive Capacity can have the greatest effect. In this way, the methodology provides a transparent and replicable basis for moving from climate-risk identification toward more resilient urban planning and investment decisions.

#### Bonus section: small tutorial dataset

In this [**Zip archive**](https://drive.google.com/file/d/1KlVB9bi_NuvRxrDGX1AL7Oz0amhy-DHS/view?usp=drive_link), users can find the GIS, meteorological and demographic datasets supporting the Heat and Pluvial Flooding Climate Risk Assessment for both Park Novi Zagreb and Zabok Innovation Labs. The package includes datasets for both study areas, with some additional layers available specifically for Park Novi Zagreb, as detailed below.

Vector data:

* 3D\_Buildings\_Park\_Novi\_Zagreb - Buildings in Park Novi Zagreb with Z value
* 3D\_Buildings\_Zabok - Buildings in Zabok industrial area with Z value
* CLC\_Backbone\_Park\_Novi\_Zagreb - Corine Land Cover (Land use) units in Park Novi Zagreb
* CLC\_Backbone\_Zabok - Corine Land Cover (Land use) units in Zabok industrial area
* Lab\_boundary\_Park\_Novi\_Zagreb - spatial boundary of Lab Park Novi Zagreb
* Lab\_boundary\_Zabok - spatial boundary of Lab Zabok industrial area
* Public\_drinking\_fountains\_Park\_Novi\_Zagreb - locations of public drinking water fountains in Park Novi Zagreb

Raster data:

* DEM\_30m\_Park\_Novi\_Zagreb - Digital Elevation Model of Park Novi Zagreb
* DEM\_30m\_Zabok - Digital Elevation Model of Zabok
* Tree\_canopy\_cover\_Park\_Novi\_Zagreb - Tree canopy cover in Park Novi Zagreb

Tabular data:

* Meteo\_data\_Zagreb\_Grič - Meteorological data (temperature and precipitation) for the Zagreb-Grič main meteorological station
* Meteo\_data\_Zabok - Meteorological data (temperature and precipitation) for the Zabok climatologicall station
* Popis\_2021-stanovnistvo\_po\_naseljima - Croatian 2021 Census data per settlement
* Stanovništvo\_GZ GČ\_Popis 2021 - City of Zagreb 2021 Census data per city ​​districts
* Stanovništvo prema starosti i spolu po MO GZ, Popis 2021 - City of Zagreb 2021 Census data per local committees

**For the Lab Novi Zagreb,** additional Excel workbooks (both for Heat & Pluvial flooding) with indicator calculations, together with documentation of risk indicators and scoring thresholds, can be downloaded [here](https://drive.google.com/file/d/1PdRT93nuKXr07YhfkomCwGiosnkIthVd/view?usp=drive_link).

For the Lab Zabok, additional Excel workbooks (both for Heat & Pluvial flooding) with indicator calculations, together with documentation of risk indicators and scoring thresholds, can be downloaded [here](https://drive.google.com/file/d/14nDz3H2D-BTNVcHh2NkWipf5XYYyoXCh/view?usp=drive_link).

The empty template Excel workbooks (both for Heat & Pluvial flooding) can be downloaded [here](https://drive.google.com/file/d/1iDU7dEJTKXblo_B3sWpEiIDfPh--empL/view?usp=drive_link).

An additional document with climate indicator thresholds, normalization and indicator value methodology explanation is available [here](https://drive.google.com/file/d/1w3I0ez5RLjfK-MwrcdEo4bmLZoNJuiU3/view?usp=drive_link).

These materials will support the reproduction of the baseline and NbS scenario assessments described in Steps 3 and 4.

Each Excel workbook contains a Method sheet describing the CRA calculation procedure and two populated scenario worksheets: BAU (Business as Usual) and CC+NbS (Climate Change with Nature-based Solutions). These worksheets include the indicator values, normalization thresholds, weights, and calculated component and overall risk scores. Users can inspect the formulas and compare the two scenarios to understand how changes in climatic conditions, exposure and adaptive capacity affect the resulting CRA scores.

The GIS and tabular datasets provide the underlying spatial and meteorological information used in the assessment, while the empty Excel templates allow users to apply the same calculation framework to other study areas.

Users can explore the spatial datasets in QGIS or ArcGIS and follow the tutorial workflow before applying it to other study areas.

### Glossary table

|                  |                                                                               |
| ---------------- | ----------------------------------------------------------------------------- |
| **Abbreviation** | **Meaning**                                                                   |
| CRA              | Climate Risk Assessment                                                       |
| DEM              | Digital Elevation Model                                                       |
| DGU              | State Geodetic Administration (Croatian)                                      |
| DHMZ             | Croatian Meteorological and Hydrological Service                              |
| DZS              | Croatian Bureau of Statistics                                                 |
| HPC              | High-Performance Computing                                                    |
| IVAVIA           | Impact and Vulnerability Analysis of Vital Infrastructures and built-up Areas |
| LIDAR            | Light Detection and Ranging                                                   |
| LSI              | Landslide Susceptibility Index                                                |
| NbS              | Nature-based Solutions                                                        |
| P5 / P95         | 5th / 95th percentile                                                         |
| RegCM4           | Regional Climate Model, version 4                                             |
| RESIN            | Climate Resilient Cities and Infrastructures                                  |
| UNFCCC           | United Nations Framework Convention on Climate Change                         |

### Notes

1. Adaptive capacity is first scored positively and only inverted at the vulnerability stage (ACi = 1-AC). This avoids double counting and ensures that Adaptive capacity indicators are not inadvertently treated as risk-increasing variables too early in the workflow
