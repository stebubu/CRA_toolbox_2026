# Croatia - Krapina-Zagorje

### Region 3 - Innovation Lab Pregrada – Desinić - Hum na Sutli: Landslides triggered by extreme precipitation

### Introduction and Objectives of the Climate Risk Assessment (CRA)

#### Regional context.

[Krapina-Zagorje County](https://en.wikipedia.org/wiki/Krapina-Zagorje_County) lies in north-western Croatia and is characterized by a dense settlement pattern, a dissected hilly relief, transport corridors, agricultural land, vineyards, forests and numerous small valleys. Within this county, the innovation-lab focus area comprises the municipalities of Pregrada, Desinić and Hum na Sutli, where dispersed settlements, road links, agricultural parcels and public services intersect with terrain that is often steep, weathered and hydrologically responsive during heavy rainfall.

![](../../.gitbook/assets/croatia-krapina-zagorje-landslides_image1.jpg)

Figure 1 - Position of Krapina-Zagorje County in the Republic of Croatia

![](../../.gitbook/assets/croatia-krapina-zagorje-landslides_image2.jpg)

Figure 2 - Location of the Pregrada – Desinić – Hum na Sutli living lab

For climate-risk assessment purposes, this landscape matters because rainfall-triggered landslides are not isolated point phenomena: they are spatial expressions of the interaction between predisposition (slope, geology, relief energy, drainage setting, land cover), meteorological forcing (short and prolonged extreme precipitation), and the presence of exposed people and assets. Krapina-Zagorje County has treated landslides as a strategic planning issue for years, and the county's recent [landslide-susceptibility study](https://kzz.hr/novosti/studija-podloznosti-na-klizanje-na-prostoru-krapinsko-zagorske-zupanije-poziv-javnosti-na-dostavu-primjedbi-i-prijedloga/) reports more than 6,500 mapped landslides or landslide traces, underlining the relevance of a systematic CRA workflow for planning and adaptation.

![](../../.gitbook/assets/croatia-krapina-zagorje-landslides_image3.png)

![](../../.gitbook/assets/croatia-krapina-zagorje-landslides_image4.png)

Figure 3 and Figure 4: Landslides endangering houses and road infrastructure in Krapina-Zagorje County

#### Scope of the tutorial.

This tutorial presents a replicable Climate Risk Assessment (CRA) workflow for landslides triggered by extreme precipitation in the innovation-lab area Pregrada - Desinić - Hum na Sutli. The methodology is based on the [IVAVIA methodology](https://climate-adapt.eea.europa.eu/en/metadata/guidances/impact-and-vulnerability-analysis-of-vital-infrastructures-and-built-up-areas), developed within the framework of the European project [RESIN](https://climate-adapt.eea.europa.eu/en/metadata/projects/climate-resilient-cities-and-infrastructure) - Climate Resilient Cities and Infrastructure, but the analytical implementation used here is an indicator-based spatial workflow rather than a fully process-based slope-stability simulation. In other words, the tutorial explains how to build a structured risk picture from harmonized hazard, exposure, sensitivity and adaptive-capacity indicators and how to compare current conditions with an NbS-enhanced scenario. A key boundary condition is that NbS are treated here as a component of adaptive capacity, not as a separate fifth pillar of the CRA. The tutorial therefore evaluates how planned or implemented NbS improve preparedness, management readiness, and the institutional ability to reduce landslide consequences, rather than claiming that short-term NbS implementation fundamentally changes the county-scale susceptibility map.

##### Disclaimer

This tutorial is intended as a general workflow example. It does not replace the official documentation of the modelling tools or GIS software. Users should already be familiar with geospatial data formats, pre-processing techniques, as well as with the specific input/output requirements and run functionalities of the modelling software before attempting to replicate this workflow.

In this CRA, landslides refer specifically to the geomorphological process of slope sliding on unstable terrain, and not to the broader overall set of erosion processes that may occur on steep slopes, such as rockfall, collapse, or general denudation.

#### CRA objectives.

The Climate Risk Assessment in Pregrada-Desinić-Hum na Sutli lab aims to:

* Characterize current landslide risk driven by extreme precipitation in the three-municipality innovation-lab area using a transparent IVAVIA structure
* Separate hazard predisposition, precipitation triggers, exposure, sensitivity and adaptive capacity so that each dimension can be interpreted and communicated to decision-makers
* Produce the five-class Landslide Susceptibility Index as the main hazard-conditioning layer and combine it with precipitation-trigger indicators derived from observed and projected climate data
* Test how Nature-based Solutions contribute to adaptive capacity, especially through planning integration, technical guidance, policy mainstreaming and improved recovery readiness
* Provide a workflow that is technically replicable in QGIS/ArcGIS plus spreadsheet software and can later be refined with more detailed local inventories, rainfall thresholds or site investigations
* Support prioritization of adaptation measures, monitoring needs and municipal planning discussions in Pregrada, Desinić and Hum na Sutli

#### Intended users.

The tutorial is intended for county and municipal planning authorities, civil-protection actors, county and local road managers, environmental and spatial-planning institutes, utilities, and technical teams working on climate adaptation, land management and public infrastructure. It is also relevant for consultants and researchers who need a transparent, documented approach for translating local and national datasets into a municipal-scale CRA.

For decision-making, the outputs are especially useful in three settings: first, in spatial planning, where susceptibility and exposure overlays can guide land-use restrictions and site-specific investigations; second, in investment planning, where settlements, roads or public facilities can be ranked by combined risk; and third, in adaptation planning, where NbS packages can be compared as capacity-building interventions rather than as generic green measures. This usage logic is directly aligned with the IVAVIA objective of identifying hotspots, clarifying cause-effect relationships and locating entry points for adaptation action.

### Hazard - Landslides triggered by extreme precipitation

#### Description and context

Landslides triggered by extreme precipitation are among the most relevant climate-sensitive hazards in the hilly parts of Krapina-Zagorje County. In this tutorial they are treated as rainfall-induced slope failures whose occurrence depends on two interacting elements: a relatively stable predisposition of the terrain and a time-varying precipitation trigger. Although a Study on the susceptibility to landslides in the Krapina-Zagorje County was already made in the 2025 ([LINK](https://kzz.hr/novosti/studija-podloznosti-na-klizanje-na-prostoru-krapinsko-zagorske-zupanije-poziv-javnosti-na-dostavu-primjedbi-i-prijedloga/)) by the Croatian Geological Institute ([HGI](https://www.hgi-cgs.hr/)), a finer refinement of the susceptibility mapping was needed for the CRA analysis in order to better explain the environmental (geomorphological) predisposition for landslides occurring/activating  in the study area, and also connecting it to the effects of climate change - precisely on how climatic indicators such as extreme precipitation or prolonged wet days preform as a “trigger” to landslide activation, but also how NbS (Nature-based Solutions) can perform as a type of adaptation measure or strategy to address it. &#x20;

In susceptibility work, Croatian professional and scientific practice consistently points to terrain slope, relief energy, engineering-geological units, drainage proximity and land cover as key landslide predictors. National and regional mapping studies therefore provide the logical starting point for the hazard-conditioning part of the CRA.

Within the IVAVIA-based Climate Risk Assessment for landslides triggered by extreme precipitation, the landslide susceptibility index represents the static or slowly changing predisposition of terrain to slope failure. It does not describe the rainfall trigger itself; instead, it summarizes the local terrain conditions that make some locations more likely than others to fail once intense or prolonged rainfall occurs.

| **Dimension**                | **Indicator(s)**                                                | **Unit**      | **Purpose**                                                              |
| ---------------------------- | --------------------------------------------------------------- | ------------- | ------------------------------------------------------------------------ |
| Slope stability              | Factor of Safety (FoS) at selected soil depths                  | dimensionless | Identifying unstable areas related to shallow landslide                  |
| Soil water content           | Water potential, volumetric water content, degree of saturation | kPa, %, ratio | Characterizing soil conditions linked to rainfall                        |
| Soil water balance processes | Lateral drainage, runoff, evaporation, transpiration            | mm/hour       | Quantifying hydrological fluxes that control slope wetness and stability |

Table 1 – key indicators tracked

#### Data sources and tools

The CRA combines regional climate information, county-level geomorphological evidence, and municipal or spatially disaggregated exposure and vulnerability layers. In practice, most of the workflow can be implemented through a GIS platform plus spreadsheet-based aggregation.

For replicability, the tutorial distinguishes between preferred Croatian data sources and open European alternatives. Croatian data should be used whenever available because they are better aligned with local planning practice, local coordinate systems and the administrative units relevant to Pregrada, Desinić and Hum na Sutli. European or global sources are valuable as gap-fillers and for transferability (replicability) to other regions.

| **Data type**                                        | **Source / repository**                                                                                                                                                                                                                                                                                                                                             | **Role in workflow**                                                                      | **Open/EU alternative**                                                                                                                                       |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Meteorological series - Observed daily precipitation | DHMZ - [Request for meteorological data and information](https://meteo.hr/proizvodi_e.php?section=proizvodi_usluge\&param=services) ([climatological](https://meteo.hr/infrastruktura_e.php?section=mreze_postaja\&param=pmm\&el=klimatoloske) and [precipitation](https://meteo.hr/infrastruktura_e.php?section=mreze_postaja\&param=pmm\&el=kisomjerne) stations) | Computation of Rx1day, Rx5day, R95p days and calibration of rainfall-threshold exceedance | [ERA5-Land](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-land?tab=overview) or [Climdex Indices](https://www.climdex.org/learn/indices/)        |
| Future climate scenario data                         | [RegCM4 outputs](https://repozitorij.meteo.hr/en/object/meteo:3) on HPC VELEbit, 12.5 km, [Eight National Communication under UNFCCC](https://klima.hr/razno/publikacije/8NIKP_DHMZ_en.pdf)                                                                                                                                                                         | Scenario change factors for trigger indicators under climate change                       | [EURO-CORDEX](https://www.euro-cordex.net/) if local RegCM4 outputs are not available                                                                         |
| DEM / terrain derivatives                            | [DGU](https://dgu.gov.hr/proizvodi-i-usluge/podnesite-zahtjev-91/91) (LIDAR 1m resolution – [request](https://dgu.gov.hr/UserDocsImages/dokumenti/Pristup%20informacijama/Podnesi%20zahtjev/PODACI%20ZA%20PONOVNU%20UPORABU/ZAHTJEV%20-%20LIDAR%20PODACI.pdf?vel=189120)) / county terrain data (EPSG: 3765)                                                        | Derivation of slope, relief energy and aspect as landslide susceptibility indicators      | [Copernicus DEM](https://documentation.dataspace.copernicus.eu/Data/Others/CCM.html#copernicus-dem)                                                           |
| Engineering-geological / geological units            | [HGI geological maps](https://www.hgi-cgs.hr/osnovna-geoloska-karta-republike-hrvatske-1100-000/) (1:100.000)                                                                                                                                                                                                                                                       | Geological units of the area as indicators for landslide susceptibility                   | National geological map sources or [EGDI geological maps](https://www.europe-geology.eu/data-tools/map-viewer/)                                               |
| Pedological / soil map                               | DPK-derived soil units or [Croatian soil map](https://pedologija.com.hr/iBaza/DPK-Hr_2021/index.html#2/44.1/16.1) (EPSG: 3765)                                                                                                                                                                                                                                      | Pedological (soil-type) units of the area as indicators for landslide susceptibility      | [European Soil Database](https://esdac.jrc.ec.europa.eu/resource-type/european-soil-database-soil-properties) or other national soil maps                     |
| Land cover and tree cover                            | [DGU](https://geoportal.nipp.hr/geonetwork/srv/hrv/catalog.search#/metadata/c1e2150d-1131-4da5-b349-7fe565c46656), [Corine](https://geoportal.nipp.hr/geonetwork/srv/hrv/catalog.search#/metadata/b5753807-9756-4029-9535-3057f1ddd564), [Copernicus HRL](https://land.copernicus.eu/en/products/high-resolution-layer-forests-and-tree-cover) (EPSG: 3765)         | Tree-cover deficit in susceptible terrain; support for sensitivity and NbS screening      | [Copernicus HRL Tree Cover](https://land.copernicus.eu/en/products/high-resolution-layer-forests-and-tree-cover)                                              |
| Population and social statistics                     | [DZS census](https://podaci.dzs.hr/media/td3jvrbu/popis_2021-stanovnistvo_po_gradovima_opcinama.xlsx) and [municipal statistics](https://kzz.hr/dokumenti/registri-i-baze-podataka-asset-lista/)                                                                                                                                                                    | Sensitivity indicators for CRA analysis                                                   | [WorldPop](https://www.worldpop.org/) or [Eurostat grids](https://ec.europa.eu/eurostat/web/gisco/geodata/population-distribution/population-grids) if needed |
| Buildings, construction land and roads               | [DGU Geoportal](https://dgu.gov.hr/proizvodi-i-usluge/podaci-topografske-izmjere/temeljna-topografska-baza/183) / local layers (EPSG: 3765)                                                                                                                                                                                                                         | Exposure indicators for CRA analysis                                                      | OpenStreetMap (GeoFabrik) for screening use                                                                                                                   |
| Agricultural land                                    | [Land-use](https://geoportal.nipp.hr/geonetwork/srv/hrv/catalog.search#/metadata/b5753807-9756-4029-9535-3057f1ddd564) or [ARKOD](https://www.apprrr.hr/prostorni-podaci-servisi/) layer (EPSG: 3765)                                                                                                                                                               | Exposure indicator for CRA analysis                                                       | [Corine / CLCplus Backbone](https://land.copernicus.eu/en/products/clc-backbone?tab=datasets)                                                                 |
| Planning and budget documents                        | [County](https://kzz.hr/dokumenti/plan-razvoja-krapinsko-zagorske-zupanije-2021-2027/) and municipal plans, programmes and budgets (Pregrada, [Desinić](https://desinic.hr/registri-i-propisi/), [Hum na Sutli](http://www.humnasutli.hr/sluzbeni-aktidokumenti-1.aspx))                                                                                            | Adaptation capacity indicators for CRA analysis                                           | No direct substitute; use local documentation                                                                                                                 |

Table 2 – used data, an alternative dataset to replicate the assessment outside the study area, when available.

##### Climate change effects

_A specific point for future scenario analysis is the use of RegCM4 climate-modelling outputs produced on the HPC VELEbit system at 12.5 km resolution. The Croatian meteorological repository explicitly links RegCM4 simulations to the 12.5 km VELEbit integration set, and these outputs are appropriate for deriving scenario deltas for the precipitation-trigger indicators used in this CRA._

The following tools can be used in the IVAVIA-based Climate Risk Assessment for the indicator value calculation and aggregation, weighting, overall risk calculation, including spatial and statistical presentation of the CRA results. GIS platforms (such as QGIS or ArcGIS Pro) serve as the technical processing environment for harmonizing spatial datasets, managing vector and raster layers, performing reclassification and class-based weighting, executing overlay and raster-calculator operations, extracting zonal and proximity statistics, aggregating results to the chosen reporting units, and producing the final analytical and cartographic outputs required for CRA. Spreadsheet software (such as Excel) serves as the tabular computation and transparency environment for organizing indicator tables, applying normalization rules, assigning weights, calculating composite indices through arithmetic aggregation, checking consistency of formulas and class scores, and documenting the intermediate and final values used in the CRA. Python or R serves as the scripting and analytical environment for automating climate indicators calculation, preprocessing large climate datasets, running statistical and time-series analyses, applying normalization and weighting routines reproducibly, and generating consistent analytical outputs that can be transferred to spreadsheet-based stages of the CRA.

| **Tool**                                                                     | **Type**                  | **Role**                                                                                                                                                |
| ---------------------------------------------------------------------------- | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [QGIS](https://qgis.org/)                                                    | Open-source GIS platform  | Preparation of overlays, spatial analysis, zonal statistics, raster calculation of weighted indicator overlays, hazard-exposure overlay, map production |
| [ArcGIS Pro](https://www.esri.com/en-us/arcgis/products/arcgis-pro/overview) | Prorietary GIS platform   | Preparation of overlays, spatial analysis, zonal statistics, raster calculation of weighted indicator overlays, hazard-exposure overlay, map production |
| Excel workbook / equivalent spreadsheet                                      | Aggregation and reporting | Indicator normalization, weighting, component scores and final risk aggregation using the IVAVIA-style formulas                                         |
| Python or R (optional)                                                       | Climate-index processing  | Batch computation of Rx1day, Rx5day, percentile thresholds and scenario deltas when not precomputed                                                     |

Table 3 – used tools and role in the workflow, when available a free similar alternative to proprietary solution is provided

#### Methodology

In the IVAVIA-based Climate Risk Assessment, landslides triggered by extreme precipitation are analysed through an **impact-chain workflow** in which the **climatic trigger** and the **non-climatic predisposition** of the terrain interact to produce a hazardous event and its consequences. The first part of the chain describes **hazard formation**: intense or prolonged rainfall acts as the activating factor (including the future climate scenarios, especially regarding extreme climatological events), while the **Landslide Susceptibility Index (LSI)** and related terrain factors describe how favourable the local geomorphological setting is for slope failure. In other words, the trigger explains **when** instability is likely to occur, while predisposition explains **where** it is more likely to occur.

![](../../.gitbook/assets/croatia-krapina-zagorje-landslides_image5.png)

Figure 5 - Impact chain workflow for landslides triggered by extreme precipitation

In parallel, the assessment identifies **exposure (EX)** as the spatial presence of relevant receptors within the hazard-prone area, while **vulnerability (V)** is derived from the interaction between **sensitivity (SE)** and **adaptive capacity (AC)**, or the lack of it, where sensitivity expresses how strongly the system can be affected and adaptive capacity expresses its ability to anticipate, cope with, and recover from impacts, or is lacking the ability.

![](../../.gitbook/assets/croatia-krapina-zagorje-landslides_image6.png)

Figure 6 - IVAVIA based Climate Risk Assessment framework

Indicators are the operational variables that translate the conceptual elements of risk into measurable values – they are selected to quantify those elements (factors) in a way that is relevant, data-based, and suitable for the assessment scale. At least one indicator is required for each risk component, because the later calculation of hazard, exposure, vulnerability, and risk depends on the aggregation of these individual indicator values into composite scores. These indicators either intensify or mitigate the elements of the exposed system regarding selected hazard type, and they must be explained with a clear analytical role.

For the before-mentioned elements of the CRA (hazard, sensitivity, exposure, adaptive capacity) key indicators have been defined in the following table. Because of the specifics of the hazard type (landslides triggered by extreme precipitation) and the thematics of using NbS (Nature-based Solutions) as a type of adaptation measure or strategy to address it, it’s worth noting that specific indicators have been used in the indicator table for the CRA. In that context, for the hazard predisposition subcomponent, the Landslide Susceptibility Index is calculated by 5 key elements: slope, relief energy, aspect, geological and pedological units, which will later be described in the _Data acquisition and preparation_ sub-chapter. On the other hand, Adaptation capacity is split into two subcomponents – a combination of General adaptive capacity, which is based on the common municipality/county policies and measures regarding landslide risk management, and NbS adaptive capacity as a form of an innovative approach to mitigate landslides risk occurrence, primarily as an complementary method to the common present or future policies and measures.

|                         |                                 |                                                                                                    |
| ----------------------- | ------------------------------- | -------------------------------------------------------------------------------------------------- |
|                         | **Subcomponent**                | **Indicator**                                                                                      |
| **Hazard**              | Predisposition                  | Landslide Susceptibility Index (5-class polygon layer)                                             |
|                         | Trigger                         | Maximum 1-day precipitation amount (Rx1day)                                                        |
|                         |                                 | Maximum consecutive 5-day precipitation amount (Rx5day)                                            |
|                         |                                 | Frequency of very wet days above the 95th percentile (R95p days)                                   |
|                         |                                 | Frequency of rainfall-threshold exceedance for landslide initiation                                |
| **Exposure**            | Built-up land                   | Share of construction land within medium-to-extreme landslide susceptibility classes               |
|                         | Building stock                  | Share of building stock within medium-to-extreme landslide susceptibility classes                  |
|                         | Transport infrastructure        | Share of road network length within medium-to-extreme landslide susceptibility classes             |
|                         | Agricultural assets             | Share of agricultural land within medium-to-extreme landslide susceptibility classes               |
| **Sensitivity**         | Social sensitivity              | Proportion of socially vulnerable population                                                       |
|                         | Settlement sensitivity          | Population residing in high-susceptibility classes                                                 |
|                         | Socioeconomic sensitivity       | Socioeconomic development index of local self-government units                                     |
|                         | Ecosystem-condition sensitivity | Share of medium-to-extreme landslide-susceptibility area lacking tree cover                        |
|                         | Protection deficit              | Share of exposed buildings/parcels without engineered drainage or slope-retaining measures         |
| **Adaptation capacity** | General adaptive capacity       | Availability and planning usability of landslide susceptibility study and maps                     |
|                         |                                 | Share of local plans requiring geotechnical checks in hazard zones                                 |
|                         |                                 | Coverage of the operational rain-gauge network                                                     |
|                         |                                 | Post-event repair and relocation support capacity                                                  |
|                         | NbS adaptive capacity           | Recognition of nature-based solutions for landslide risk reduction in spatial planning instruments |
|                         |                                 | Availability of a catalog or technical guideline of NbS options for landslide risk reduction       |
|                         |                                 | Mainstreaming of NbS into policy, programming, and funding mechanisms                              |

Table 4 - Landslides triggered by extreme precipitation- Climate hazard indices, exposure factors, sensitivity parameters, and adaptive capacity indicators relevant to the observed hazard of landslides activated by extreme precipitation in Lab Hum na Sutli-Pregrada-Desnić

##### Step 1 - Data acquisition and preparation

The first step is to assemble all spatial baseline datasets (using a GIS program) in a common coordinate reference system, clip them to the study area, and prepare the spatial units that will be used for reporting. In a county-scale application, the best operational unit is usually a 10 x 10 m analysis grid (or at least 100 x 100 m) or a set of municipal/settlement polygons with consistent overlay rules.

For the innovation-lab area of Pregrada, Desinić and Hum na Sutli, the Landslide susceptibility index (LSI) is implemented as a five-factor, multi-criteria overlay. The five-factor classes and the score are assigned to each class. The five factors are slope, relief energy (vertical dissection), geological substrate, pedology (soil units), and aspect. Together, they translate geomorphological, lithological, soil and topographic exposure conditions into a single dimensionless susceptibility score.

**Preparing the five factor layers for LSI**

From the LiDAR DEM, three morphometric factors used in the LSI can be derived directly in GIS: slope, aspect, and relief energy. As shown in the workflow figure, the DEM is first used as the common input terrain layer, and then separate raster-analysis tools are applied to generate each factor as a new thematic raster.

**Slope** is derived with the GIS slope tool, which calculates the steepness of the terrain for each DEM cell and produces a raster in degrees. This output is then reclassified into slope classes used in the susceptibility assessment, because landslide occurrence is strongly influenced by terrain steepness. **Aspect** is derived with the aspect tool, which determines the direction a slope faces. The result is again a raster, expressed in degrees from north, and then grouped into the main directional classes (N, E, S, W) used in the LSI. **Relief energy** is produced through focal statistics, where QGIS measures the local elevation range within a circular neighbourhood around each cell; in this case, the range is calculated within an area of 1 km², which allows the model to capture how vertically dissected or rugged the local terrain is. After this, the output is reclassified into relief-energy classes. In this way, the LiDAR DEM serves as the base topographic dataset from which the three LSI terrain factors are consistently derived.

![](../../.gitbook/assets/croatia-krapina-zagorje-landslides_image7.jpg)

Figure 7 - Workflow of creating morphometric factors from DEM through GIS

![](../../.gitbook/assets/croatia-krapina-zagorje-landslides_image8.png)

Figure 8 - Maps of DEM derived morphometric factors of a) elevation, b) slope, c) relief energy and d) aspect for the area of Lab Hum na Sutli-Pregrada-Desnić

**Geological substrate** and **Pedology / soil units** are derived from Geological and

Pedological maps – either they’re already pre-prepared as existing vector layers, or the maps are uploaded in GIS as .tiff files, georeferenced and then vectorized as polygon layers, in the form of feature classes with features of units in the attribute table.

![](../../.gitbook/assets/croatia-krapina-zagorje-landslides_image9.png)

Figure 9 - Maps of a) Geological substrates and b) Pedological / Soil type units for the area of Lab Hum na Sutli-Pregrada-Desnić

In GIS, the morphometric raster layers derived from the LiDAR DEM are converted into susceptibility scores through Reclassify by table – each class is assigned to its predefined score, depending on the expert-defined susceptibility factor for landslide activation. In this way, the original continuous rasters are transformed into standardized scored rasters that can directly enter the landslide-susceptibility calculation. The range for slope factors is from 0 to 5; for relief energy is from 0 to 2; and for aspect is from 0 to 1. The value and range of factors is expertly-defined by how much each morphometric class influences landslides activation.

Landslides as a geomorphological process of slope sliding most commonly develop on moderately steep slopes, typically in the range of about 12-32°, where gravitational stress is strong enough to induce downslope movement, but the slope is still able to retain sufficient weathered material and soil cover for sliding to occur. On steeper slopes, material is more often removed by rapid and destructive processes such as rock fall, collapse, or intense erosion, while on gentler slopes gravitational force is usually too low for frequent sliding, so they are generally less susceptible to landslide-type erosion.

Relief energy expresses the intensity of vertical terrain dissection, so higher values generally indicate stronger geomorphological activity and more intensive erosion processes, because larger elevation differences within a given area favour runoff concentration, slope instability, and denudation. By contrast, lower relief-energy values are associated with weaker erosion dynamics and a greater tendency toward accumulation, as flatter and less dissected terrain allows transported material to be deposited more easily.

Aspect influences landslide occurrence through its control on the local slope microclimate and soil-water regime: in the study area, north-facing slopes generally receive less direct solar radiation, which reduces surface warming and evapotranspiration, allowing soils to remain wetter for longer periods. This prolonged moisture retention can increase pore-water pressure, reduce shear strength, and favour conditions of greater slope instability compared with more strongly insolated aspects.

|                   |                        |                                     |           |
| ----------------- | ---------------------- | ----------------------------------- | --------- |
| **Factor**        | **Classes**            | **Class description**               | **Score** |
| **Slope**         | 0–2°                   | Flat terrain                        | 0         |
|                   | 2–5°                   | Gently inclined terrain             | 1         |
|                   | 5–12°                  | Moderately inclined terrain         | 3         |
|                   | 12–20°                 | Moderately steeply inclined terrain | 4         |
|                   | 20–32°                 | Steeply inclined terrain            | 5         |
|                   | 32–55°                 | Very steep terrain                  | 3         |
|                   | >55°                   | Scarps, cliffs, and escarpments     | 2         |
| **Relief energy** | 0–5 m/km²              | Levelled relief                     | 0         |
|                   | 5–30 m/km²             | Slightly dissected plains           | 0         |
|                   | 30–100 m/km²           | Slightly dissected relief           | 1         |
|                   | 100–300 m/km²          | Moderately dissected relief         | 2         |
|                   | > 300 m/km<sup>2</sup> | Strongly dissected relief           | 2         |
| **Aspect**        | N                      | North-facing slopes                 | 1         |
|                   | E / W                  | East- and west-facing slopes        | 0         |
|                   | S                      | South-facing slopes                 | 0         |

Table 5 - Classes and scores/weights of morphometric factors for the LSI for the area of Lab Hum na Sutli-Pregrada-Desnić

Geological units strongly influence slope instability because they determine the lithological composition, degree of weathering, fracturing, permeability, and mechanical strength of the slope material. Units composed of weakly consolidated sediments, clay-rich deposits, marls, weathered flysch, or highly fractured rocks are generally more prone to water infiltration, softening, and loss of shear resistance during prolonged or intense rainfall. As a result, geological structure is one of the key controls of landslide proneness, since it largely determines how a slope will respond to gravitational stress and hydrological loading.

Pedological or soil-type units influence slope instability because they control key properties such as texture, depth, structure, permeability, drainage behaviour, cohesion, and water-holding capacity. Soils that are clay-rich, poorly drained, deeply weathered, or prone to saturation can accumulate more water during intense or prolonged rainfall, which increases pore-water pressure and reduces the effective shear strength of the slope material. For that reason, soil-type distribution is an important control of landslide proneness, as different pedological units respond differently to hydrological loading and slope stress.

For geological substrate and pedological / soil-type units, the procedure starts with vector polygon layers. Each lithological or soil unit is first given its susceptibility score in the attribute table, usually by adding a new numeric field and filling it according to the scoring scheme for each mapped unit. Once all polygons have their values, the vector layers are rasterized using that score field as the raster value. During rasterization, the same cell size, extent, and projection are used as for the DEM-derived rasters, so that all layers match spatially. This step is essential because it makes the geological and soil information fully compatible with the slope, aspect, and relief-energy rasters, allowing all scored layers to be combined cell by cell in the Raster Calculator into one common landslide-susceptibility index. It’s recommended to have a unific spatial raster resolution of 10 x 10 m (up to 100 x 100 m is acceptable). The range for both geological substrate and pedological / soil type factors is from 0 to 3. The value and range are expertly-defined by how much different types of geological substrate and soil type units contribute to landslide formation and activation, due to instability. For different areas both regionally and country wide, it’s essential to acquire geological and pedological maps (layers) with a finer scale and to use scientific and expert sources and literature to define appropriate score/weights of the spatial units for LSI calculation.

| **Geological substrate units’ symbol** | **Geological substrate units name**               | **Score** |
| -------------------------------------- | ------------------------------------------------- | --------- |
| **Al**                                 | Alluvium                                          | 0         |
| **M**<sup>**2**</sup><sub>**3**</sub>  | Clayey and sandy marl, sand and sandstone         | 2         |
| **Om**                                 | Sand, sandstone, sandy clay, sandy marl and shale | 3         |
| **Pl**<sub>**1**</sub>                 | Sand, gravel, clay and sandy marl                 | 3         |
| **T**<sub>**2**</sub>                  | Clay shale, sandstone, dolomite, chert and tuff   | 1         |

Table 6 - Classes and scores/weights of the Geological substrate factor for the LSI in the area of Lab Hum na Sutli-Pregrada-Desinić

|                                                               |           |
| ------------------------------------------------------------- | --------- |
| **Pedological unit / soil type**                              | **Score** |
| Typical lessivated soil (luvisol) on loess and soft limestone | 2         |
| Rendzina on marl (flysch) or soft limestones                  | 3         |
| Acid brown soil on clastics                                   | 1         |
| Hillslope pseudogley                                          | 3         |
| Marshy gley soil, partly hydromeliorated                      | 0         |
| Rendzina on dolomite and limestone                            | 1         |
| Water surfaces (rivers, lakes, ponds)                         | 0         |

Table 7 - Classes and scores/weights of the Pedological / soil type factor for the LSI in the area of Lab Hum na Sutli-Pregrada-Desinić

After slope, relief energy, aspect, geological substrate, and pedological or soil-type units have each been standardized into spatially matching raster layers and reclassified into susceptibility scores, they are combined cell by cell in the GIS Raster Calculator through a weighted overlay or score-summation expression, so that every raster cell receives a final **Landslide Susceptibility Index (LSI)** value representing the cumulative influence of terrain steepness, local topographic dissection, slope orientation, lithological predisposition, and soil properties on landslide proneness. This makes the index suitable as the main terrain-conditioning layer within the hazard pillar of the CRA tutorial. In practice, the final product may be stored either as a raster or as a polygon layer, but the logic of calculation is the same: each spatial unit receives a reclassified score for each factor, the scores are combined using the factor weights, and the result is classified into five susceptibility classes from Very Low to Extreme.

|                  |                                             |                            |
| ---------------- | ------------------------------------------- | -------------------------- |
| **Range of LSI** | **Level of Landslide Susceptibility Index** | **Indicator value in CRA** |
| 0 – 3            | **Very low**                                | **0,00**                   |
| 3 – 6            | **Low**                                     | **0,25**                   |
| 6 – 8            | **Medium**                                  | **0,50**                   |
| 8 – 11           | **High**                                    | **0,75**                   |
| 11 – 14          | **Extreme**                                 | **1,00**                   |

Table 8 - Levels of LSI and their dedicated indicator values for the CRA

![](../../.gitbook/assets/croatia-krapina-zagorje-landslides_image10.jpg)

Figure 10. - Map of LSI of the Lab area Hum na Sutli-Pregrada-Desinić

**Preparing meteorological, spatial and statistical data**

Observed precipitation data must then be collected for the period used to characterize current climate risk. A 1991-2020 or latest available 30-year baseline is practical for current indicator computation, provided that DHMZ station (or different regional/state station) series are sufficiently complete. For each station or grid point linked to the study area, calculate or import the following trigger indicators: Rx1day, Rx5day, annual count of very wet days above the local 95th percentile, and annual frequency of rainfall-threshold exceedance for landslide initiation.

Spatial data (regarding built-up land, building stock, transport infrastructure, and agricultural assets) needs to be clipped to the lab surface area, containing its feature values (i.e. type of transport infrastructure – road, rail, etc…). For line-type of layers (i.e. roads) its recommended to transform them into polygon layers by using the “buffer” tool (10 m or more, depending on the type and significance of transport infrastructure) in order to better connect spatial conditions regarding the LSI and the exposure of line-type infrastructure (since area around the line infrastructure can also influence the segments of the analyzed line-infrastructure).

Statistical data (i.e. Census data regarding demography and economics) should also be prepared in a form of spreadsheet compatible format for statistical analysis and comparison.

##### Step 2 - Model setup and run

Critical determinants of vulnerability analysis based on risk determination depend on the hazards' type and intensity and the likelihood of their future occurrence. The risk is defined as a combination of the probability of hazard occurrence and the estimated adverse impact and consequences they may cause to vulnerable and exposed objects and people within the analysis area. In other words, indicators will be class-based, normalised, and combined with weighted means to produce composite H/EX/V and a RISK=f (H, EX, V) index for baseline vs. NbS scenarios.&#x20;

In the IVAVIA methodology, normalisation and aggregation are key steps in constructing composite indicators for climate risk and vulnerability assessment. IVAVIA distinguishes between two types of normalisation: &#x20;

1. &#x20;Min-max normalisation (for metric scales) - Indicator values are transformed into a range between 0 and 1 using:&#x20;

![](../../.gitbook/assets/croatia-krapina-zagorje-landslides_image11.png)

This method ensures compatibility among indicators with different units or scales. The choice of X<sub>min</sub> and X<sub>max</sub> can be based either on the dataset (with or without the use of winsorizing at P5/P95) or on expert-defined thresholds to make sure normalised scores represent meaningful vulnerability gradients.&#x20;

2. &#x20;Class-based normalisation (for ordinal or nominal scales) - Non-metric data are categorised into ordered classes (typically five), ranging from optimal to critical. Each class corresponds to a defined range on the normalised 0–1 scale, e.g., 0.1 for “optimal” up to 0.9 for “critical”. This method converts qualitative information into a quantitative form suitable for aggregation.&#x20;

The weighted arithmetic mean is the principal aggregation method in IVAVIA. It combines normalised indicators by multiplying each indicator (I<sub>i</sub>) by its assigned weight (w<sub>i</sub>) and dividing the sum by the total weight:&#x20;

![](../../.gitbook/assets/croatia-krapina-zagorje-landslides_image12.png)

This approach is transparent and easy to interpret, but allows full compensability, meaning high values in one indicator can offset low values in another. According to the IVAVIA methodology, vulnerability (V) encompasses both sensitivity (S, the degree to which a system is affected by climate stressors) and adaptive capacity (AC, the system's ability to adjust, cope, or recover). These two dimensions are combined into a composite vulnerability index using the aggregation method of weighted arithmetic mean, in which the composite sensitivity (S) and adaptive capacity (AC) (Note 1)  indicators are multiplied by their assigned weight (w) and divided by the sum of the total weight:&#x20;

![](../../.gitbook/assets/croatia-krapina-zagorje-landslides_image13.png)

In the same way, the risk (R) value is calculated, which encompasses hazard (H), exposure (EX) and vulnerability (V) indicators and their assigned weight:&#x20;

![](../../.gitbook/assets/croatia-krapina-zagorje-landslides_image14.png)

**Hazard trigger indicator calculation regarding frequency (option)**

For the precipitation-trigger indicators, values can also be calculated through the frequency calculation - indicators are first calculated for each individual year of the selected **10-year period**. These yearly values are then converted into a frequency-based hazard score by counting how many times, within that 10-year window, a given trigger condition occurs or is exceeded. Instead of keeping the original precipitation units, the result is expressed on a simplified hazard scale from 0.0 to 1.0, where more frequent occurrence of extreme-precipitation conditions means a higher trigger-related hazard level. The frequency over the 10-year period is assigned to predefined hazard classes as in the following table:

|                                                                |                        |
| -------------------------------------------------------------- | ---------------------- |
| Frequency of an extreme event (hazard) during a 10-year period | Hazard indicator value |
| > 25                                                           | 1,0                    |
| 10 - 25                                                        | 0,75                   |
| 5 - 10                                                         | 0,50                   |
| 1 - 5                                                          | 0,25                   |
| 0                                                              | 0                      |

Table 9 - Frequency of an extreme event in a 10-year period and hazard indicators value

This means that the normalization is not applied as a continuous min–max transformation of the raw precipitation magnitude, but as a **class-based normalization of event frequency**, where the number of occurrences in the observed 10-year period is translated into an ordinal hazard value. In practice, this makes the trigger component easier to interpret in the CRA, because it directly shows how often hazardous precipitation conditions appear in the area and converts that recurrence into a standardized hazard score comparable with the other CRA components. If the analysis is done for the 30-year period (highly recommended), it's advisable to choose the highest indicator value of the three 10-year periods in order to address the worst-case scenario for hazard calculation.

**Spatial and statistical indicators calculation**

Spatial and statistical datasets will be transformed into indicator values through GIS-based spatial analysis and tabular calculation, primarily by using operations such as intersect, clip, overlay, and zonal or summary statistics to quantify the relevant spatial shares, percentages, counts, lengths, or areas of exposed and sensitive elements within the defined hazard or susceptibility zones. In this way, exposure and sensitivity indicators are expressed as measurable values such as the share of buildings, road length, population, agricultural land, or tree-cover deficit located in the relevant classes or analysis units, after which they can be standardized and incorporated into the CRA framework. These raw values are then used as the basis for the later normalization and aggregation steps within the CRA framework.

Where sufficiently detailed spatial or statistical data are not available, the indicator value will be assigned through an ordinal scoring approach based on expert judgement, using clearly defined qualitative classes and transparent justification. This ensures that the assessment remains operational even in data-poor cases, while still preserving consistency with the overall indicator-based methodology.

**Indicator weighting of CRA components**

Indicator weighting is defined according to the relative influence that each indicator is expected to have on the overall score of its component, based on expert judgement supported by a clear methodological and logical explanation. At the same time, weights also reflect the empirical certainty and quality of the underlying data, so indicators derived from more reliable, up-to-date, and higher-resolution datasets can justifiably receive a stronger role than those based on lower-quality or more uncertain information. Where a justified expert-based differentiation of indicator importance is not possible, equal weighting may be applied as a fallback option, although this introduces a higher level of uncertainty because it assumes all indicators contribute equally to the component score.

##### Step 3 - Analysis and interpretation

Step 3 is the baseline analysis stage. Here the model is run with current or observed indicators in order to obtain the first full CRA picture for the innovation-lab area. The outputs should include individual indicator maps or municipal scores, composite component scores (hazard, exposure, sensitivity, adaptive capacity, vulnerability) and a municipal ranking table. Because the method is modular, interpretation should always move from indicators to components before moving to final risk.

The baseline hazard analysis should first use the five-class Landslide Susceptibility Index generated or quality-checked in Steps 1 and 2 as the spatial predisposition component of hazard. The precipitation-trigger indicators are then calculated from the station time series and processed tabularly; after normalization, weighting, and aggregation, they are combined with the predisposition values to produce the overall hazard score in the CRA. In this way, the hazard assessment does not only identify where the terrain is susceptible, but also incorporates the intensity and frequency of observed precipitation triggers into a single composite hazard value for the reporting units used in the analysis.

Exposure analysis is then performed by intersecting hazard-relevant susceptibility classes with buildings, construction land, roads and agricultural land. Depending on decision-making needs, additional exposed assets - schools, utility nodes, healthcare facilities or cultural sites - can be included as supplementary layers. For the core tutorial, however, the four exposure indicators are sufficient to produce a consistent baseline picture that is easy to replicate and compare.

Sensitivity analysis should be interpreted as the fragility filter of the CRA. A municipality with high exposure may still be less vulnerable if the exposed population is less socially fragile, if settlements are less concentrated on unstable terrain, if local development capacity is stronger, and if slopes maintain greater tree cover or engineered protection. Conversely, high sensitivity means that once a landslide occurs, disruption, recovery difficulty and cascading effects are likely to be more severe.

Adaptive capacity is analyzed last in the baseline stage because it requires both document review and institutional interpretation. The general AC indicators should be scored first, then the NbS-related indicators. In practice, baseline AC values are best agreed in a short expert workshop involving county planning, municipal services, civil protection, and technical staff familiar with landslide management. This preserves transparency and avoids giving institutional scores an artificial level of precision.

When all component scores are available, calculate vulnerability and final risk.

**Weighting of hazard, vulnerability and adaptive capacity**

![](../../.gitbook/assets/croatia-krapina-zagorje-landslides_image15.png)

Figure 11 - Weighting share of components of the CRA for the landslides triggered by extreme precipitation of the Lab area Hum na Sutli-Pregrada-Desinić

The weighting shown in the graph reflects the conceptual role and confidence level of each CRA component within the IVAVIA-based methodology for landslides triggered by extreme precipitation. Within the hazard component, a larger share is assigned to the Landslide Susceptibility Index (60%) because the geomorphological predisposition of the terrain represents the core structural condition for landslide occurrence: without a susceptible slope setting, even intense rainfall will not necessarily lead to failure. By contrast, extreme precipitation (40%) is treated as the triggering factor, meaning that it activates landslides in terrain that is already predisposed to instability; this also includes the climate-change dimension, since projected changes in heavy precipitation affect the likelihood and frequency of trigger conditions rather than replacing the underlying terrain control.

For adaptive capacity, the weighting is divided into 70% general adaptive capacity and 30% NbS adaptive capacity. This reflects the fact that Nature-based Solutions cannot on their own address the full landslide risk, especially in areas affected by severe or deep-seated instability, where engineering measures, planning controls, monitoring, and emergency-response capacity remain essential. In this framework, NbS are therefore treated as a supportive and complementary form of adaptive capacity, particularly valuable as a preventive or precautionary measure, but not as a substitute for conventional technical and policy instruments.

Within vulnerability, sensitivity is weighted more strongly (60%) than lack of adaptive capacity (40%) because the sensitivity indicators are derived mostly from better-defined spatial and statistical datasets, which gives them a higher analytical confidence. By contrast, many adaptive-capacity indicators must be assessed through ordinal or expert-based scoring, since they often refer to institutional effectiveness, planning readiness, or policy capacity that cannot easily be measured statistically or through a standardized quantitative method. For that reason, adaptive capacity remains an important part of vulnerability, but it is given a somewhat lower share to reflect its comparatively lower level of empirical certainty.

**Baseline Result**

The baseline result represents the current climate-risk condition of the study area before any additional adaptation or NbS measures are introduced, based on the existing combination of hazard, exposure, sensitivity, and adaptive capacity. In other words, it provides the reference risk level against which future scenarios and the potential effect of adaptation measures can be compared.

![](../../.gitbook/assets/croatia-krapina-zagorje-landslides_image16.png)

Figure 12 - Example of baseline scenario CRA for the landslides triggered by extreme precipitation of the Lab area Hum na Sutli-Pregrada-Desinić

A high final risk does not automatically mean that every place needs hard engineering intervention. Instead, the baseline identifies where monitoring, planning control, maintenance, relocation planning, or NbS-related adaptive-capacity measures should be prioritized. This interpretation step is central to IVAVIA: the method is intended to reveal hotspots and entry points for action, not merely to produce a single map.

##### Step 4 - NbS testing for landslides risk mitigation

The CRA for landslides triggered by extreme precipitation should be carried out through **three comparable scenarios**, using the same IVAVIA structure and indicator framework in each case so that changes in risk can be interpreted consistently:

1. Baseline scenario
2. Future climate-change scenario
3. Future climate-change + NbS scenario

In the **baseline scenario**, all indicators are calculated from the current or recent observed situation: the existing landslide susceptibility pattern represents the predisposition component of hazard, observed precipitation indicators represent the trigger component, and current exposure, sensitivity, and adaptive-capacity conditions define the present risk level. This scenario serves as the **reference state** against which all later changes are evaluated.

In the **future climate-change scenario**, the same framework is retained, but the **precipitation-trigger indicators** are updated using climate-model results (RegCM4 scenario data) or scenario-derived change factors, while the other components are kept unchanged unless robust evidence exists that they will also change. This allows the analysis to isolate the effect of climate change on the hazard level and to show how future precipitation conditions may increase the overall risk even if the territorial system itself remains the same.

In the **future climate-change + NbS scenario**, the future trigger conditions remain in place, but the **adaptive-capacity component** is improved by introducing planned or implemented **Nature-based Solutions** and related institutional support. Here it is important to show that **NbS adaptive capacity does not replace general adaptive capacity,** but rather complements it: NbS measures can strengthen planning, implementation readiness, ecosystem-based slope management, and recovery potential, while **general adaptive capacity** still depends on monitoring, geotechnical requirements, warning systems, studies, maintenance, and post-event support. Therefore, the highest overall adaptive capacity is achieved only when **both general AC and NbS AC are improved together**, which then reduces **lack of adaptive capacity**, lowers **vulnerability**, and ultimately decreases the final **risk level** in comparison with the baseline and climate-change-only scenarios.

![](../../.gitbook/assets/croatia-krapina-zagorje-landslides_image17.png)

Figure 13 - Example of future climate-change + NbS scenario CRA for the landslides triggered by extreme precipitation of the Lab area Hum na Sutli-Pregrada-Desinić

In conclusion, this tutorial shows that an IVAVIA-based Climate Risk Assessment is not only a method for calculating landslide risk, but also a practical decision-support tool for the intended users in the landslide prone areas, such as the area of the Lab Hum na Sutli-Pregrada-Desinić. For county and municipal planning authorities, it helps identify where planning restrictions, geotechnical checks, or more detailed site investigations are most needed; for civil-protection services and infrastructure managers, it helps highlight where disruption, emergency access problems, and recovery needs are likely to be greatest; and for adaptation, environmental, and land-management teams, it provides a structured basis for comparing measures and prioritizing interventions.

Its main value is therefore not only in producing a final risk score, but in making the drivers of risk visible, measurable, and comparable so that different institutions can understand what is causing risk and where they can act most effectively. Because the methodology combines spatial analysis, indicator-based aggregation, and scenario comparison, it helps users move from general awareness of landslide problems toward more concrete decisions in spatial planning, investment planning, maintenance, monitoring, and adaptation programming. In this sense, the CRA supports users not just in identifying risk hotspots, but in deciding which areas should be monitored more closely, which assets should be prioritized, and which types of measures are most justified under current and future climate conditions.

The tutorial also makes clear that Nature-based Solutions should be understood as a complementary part of adaptive capacity, not as a replacement for general adaptive-capacity measures such as planning controls, geotechnical requirements, monitoring, warning systems, and post-event recovery support. For the intended users, this means that the most useful application of the CRA is to help combine institutional, technical, and NbS-based measures into one coordinated adaptation pathway, allowing the area to move from risk identification toward more resilient, better-informed, and more proactive territorial management.

#### Bonus section: small tutorial dataset

In this [**Zip archive**](https://drive.google.com/file/d/1NBCstqvF_KzVrZAHjArOpikDxJUVrroa/view?usp=sharing), users can find the GIS datasets used for the Climate Risk Assessment of landslides triggered by extreme precipitation in the Pregrada–Desinić–Hum na Sutli Innovation Lab.

The package includes the following datasets:

Vector data:

* ARKOD\_polygon\_KZZ – Agricultural land
* Buildings\_polygon\_KZZ – Buildings
* Construction\_land\_outside\_settlements\_KZZ – Construction land outside settlements
* Construction\_land\_settlements\_KZZ – Construction land inside settlements
* Geology\_polygon\_KZZ – Geological units
* No\_tree\_area\_KZZ – Areas without tree cover
* Pedology\_polygon\_KZZ – Soil types
* Rain\_gauges\_KZZ – Rain-gauge locations
* Roads\_line\_OSM\_KZZ – Road network (OpenStreetMap)

Raster data:

* Aspect\_5m\_KZZ – Terrain aspect
* DEM\_10m\_KZZ – Digital Elevation Model
* LSI\_5m\_KZZ – Landslide Susceptibility Index
* Relief\_energy\_10m\_KZZ – Relief energy
* Slope\_10m\_KZZ – Terrain slope

These datasets support the GIS analyses described in Steps 1–3.

An additional Excel workbook with indicator calculations, together with documentation of precipitation indicators and scoring thresholds, can be downloaded [here](https://drive.google.com/file/d/1Wz8sNCuk1fqTM0_f-DNvCY0T4ITWc3Y3/view?usp=sharing). The empty template Excel workbook can be downloaded [here](https://drive.google.com/file/d/17Rww261ge6wGPjk2eBqzQfAafYnjZliq/view?usp=sharing).

An additional document with climate indicator thresholds, normalization and indicator value methodology explanation is available [here](https://drive.google.com/file/d/1kCZUYHOQG3mlAws1mswhBhVycyTv4_BR/view?usp=sharing).

These materials will support the reproduction of the baseline and NbS scenario assessments described in Steps 3 and 4.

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
| EGDI             | European Geological Data Infrastructure                                       |
| HGI              | Croatian Geological Institute                                                 |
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
