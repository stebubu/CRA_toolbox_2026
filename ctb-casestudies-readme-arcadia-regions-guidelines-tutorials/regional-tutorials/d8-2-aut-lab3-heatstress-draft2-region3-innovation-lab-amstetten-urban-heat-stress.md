# Lower Austria - Lab 3 Amstetten

### Region 3 - Innovation Lab Amstetten: Urban heat stress

### Introduction and Objectives of the Climate Risk Assessment

#### Regional context.

Innovation Lab 3 focuses on urban heat stress in [**Amstetten**](https://en.wikipedia.org/wiki/Amstetten,_Lower_Austria), [Lower Austria](https://en.wikipedia.org/wiki/Lower_Austria) (Figure 1). The study area comprises a densely built urban centre, residential neighbourhoods and surrounding rural land. This setting provides a basis for examining spatial differences in thermal conditions and the potential contribution of urban greening to climate adaptation.

The combination of sealed surfaces, dense buildings and limited vegetation can increase heat storage and restrict cooling in urban areas. The resulting urban heat island effect adds to the thermal load during hot weather, with particular relevance for older people, children and people with pre-existing health conditions.

Urban heat stress is therefore a priority for the Amstetten Climate Risk Assessment (CRA). Its consequences extend to outdoor comfort, public health and the demand for building cooling.

The assessment considers both historical climatic conditions and future warming. This temporal perspective is needed to place local adaptation measures within the longer-term development of heat hazard.

Nature-based Solutions (NbS), including urban trees, public green spaces and green roofs, offer opportunities to modify the thermal environment (Figure 2). Their effectiveness depends on the location and extent of implementation, the surrounding urban structure and the meteorological conditions.

The Amstetten CRA examines these relationships through complementary city-wide and city-centre modelling workflows. The aim is to provide spatial information on heat hazard and to evaluate the thermal effects of specified greening measures for urban planning.

![](../../.gitbook/assets/lower-austria-lab3-amstetten_image1.jpg)

![](../../.gitbook/assets/lower-austria-lab3-amstetten_image2.jpg)

_Figure 1 - Physical map of Lower Austria (top) and location of Amstetten (bottom). Source: https://maps-austria.com/lower-austria-map._

![](../../.gitbook/assets/lower-austria-lab3-amstetten_image3.jpg)

_Figure 2 – Example of NbS in urban areas following the sponge-city principle. © P. Hirner, NiG._

#### Scope of the tutorial.

This tutorial describes the modelling and post-processing workflow applied in Amstetten and the main requirements for reproducing the assessment. It addresses two questions: how the frequency of heat-related temperature thresholds varies across the city under historical and future climatic conditions, and how greening measures affect heat stress within the city centre.

MUKLIMO\_3 was used to derive city-wide mean annual numbers of hot days, summer days and tropical nights for four historical periods and three Global Warming Levels (GWLs). ENVI-met was used to resolve the thermal environment at higher spatial resolution and to compare three city-centre scenarios. Together, the two approaches provide information at the temporal and spatial scales relevant to strategic adaptation and local intervention planning.

The workflow comprises data acquisition, model setup, analysis and interpretation, and NbS scenario testing. Steps 1–3 describe the MUKLIMO\_3 and ENVI-met procedures separately, while Step 4 evaluates the ENVI-met scenarios. Application to another city requires suitable local data and a consistent definition of the evaluation indicators. UMEP offers a possible alternative workflow where the licences or access required for either model are unavailable.

The outputs describe the spatial distribution of heat hazard and the simulated response to interventions. A broader assessment of risk combines these physical outputs with population exposure and vulnerability information in GIS. This distinction is necessary because a temperature or thermal-comfort field alone does not establish the consequences for the exposed population.

**Disclaimer**

_This tutorial is intended as a general workflow example and does not replace software-specific documentation (e.g., GIS, heatwave modelling tools user/technical manuals). Users should already be familiar with the relevant geospatial data formats, data pre-processing techniques, and modelling concepts, as well as with the specific input/output requirements and run functionalities of the modelling software before attempting to replicate this workflow._

#### CRA objectives.

The Climate Risk Assessment (CRA) in Amstetten aims to:

* **Identify and quantify high-risk heat exposure zones**, especially in urban areas with limited vegetation and high sealing.
* **Evaluate the effectiveness of NbS interventions** (tree canopy management, public green spaces, green roofs) in reducing thermal stress.
* **Provide technical evidence (spatial risk assessment) to be integrated into urban planning processes**, enabling proactive and spatially differentiated decision-making.
* **Provide evidence base for investment in green infrastructure**, public awareness, and long-term climate resilience.
* **Acknowledge limitations** related to microclimatic variability, climate projection uncertainties, and NbS performance under extreme heat scenarios.

#### Intended users.

The CRA in Lab 3 is designed for stakeholders involved in **urban planning, environmental health, and climate adaptation policy**.

The intended users include:

* **City administrations and municipal planning departments** – to integrate heat risk maps and NbS scenarios into local development frameworks.
* **Public health authorities** – to identify vulnerable groups and prepare targeted protection measures during heatwaves.
* **Municipal environmental departments and regional authorities** – to prioritise NbS interventions and guide climate adaptation strategies.

By providing spatially explicit evidence, the CRA enables these actors to **prioritize interventions, develop adaptation strategies, and embed NbS** into decision-making processes for stronger long-term urban resilience.

### Hazard – Urban heat stress.

#### Description and context

Urban heat stress in Amstetten is examined as the interaction between climatic conditions and the built environment. Building geometry, sealed surfaces and vegetation influence the spatial distribution and daily evolution of heat, including the capacity of densely built areas to cool.

The consequences depend on both the thermal conditions and the people exposed to them. Population distribution and vulnerability are therefore considered alongside the physical hazard. Historical observations and climate projections provide the temporal context for assessing how this hazard may change.

The assessment uses this distinction to identify areas requiring adaptation and to evaluate the thermal response to greening. Relevant NbS include:

* management and expansion of urban tree canopy;
* installation of green roofs and facades.

MUKLIMO\_3 characterises the frequency with which daily temperature thresholds are reached across the city. ENVI-met describes the hourly thermal environment within the city centre and its response to the three specified scenarios. The first workflow establishes the climatic context; the second evaluates the local effects of interventions. The indicators in Table 1 reflect these different purposes.

|                                   |                                                                                                |                                                                      |                                                                                                        |
| --------------------------------- | ---------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| _**Dimension**_                   | _**Indicator(s)**_                                                                             | _**Unit**_                                                           | _**Purpose**_                                                                                          |
| _Heat-related climate indicators_ | _Hot days (HD): Tmax ≥ 30°C; Summer days (SD): Tmax ≥ 25°C; Tropical nights (TN): Tmin ≥ 20°C_ | _Mean annual days or nights; differences in days or nights per year_ | _City-wide historical periods and GWL2, GWL3, GWL4; explicitly labelled references_                    |
| _Local thermal environment_       | _Hourly air temperature, surface temperature, PET and UTCI_                                    | _°C; scenario differences in °C_                                     | _Map the spatial distribution of heat stress and demonstrate the effectiveness of adaptation measures_ |

_Table 1 – Key indicators for the urban heat stress hazard._

#### Data sources and tools

The MUKLIMO\_3 spatial inputs describe land cover, surface sealing, terrain, buildings and vegetation. CORINE Land Cover provides the basis for land-cover classification, while compatible digital surface and terrain models support the representation of building heights and ground elevation. The industrial-area example also includes tree density. Historical meteorological observations from Amstetten support the reference-period calculations, and EURO-CORDEX series provide the future climatic inputs. Dataset identifiers and processing records are required to distinguish the actual simulation inputs from the source repositories listed in Table 2.

ENVI-met requires a more detailed representation of the city centre. Its inputs include buildings and their heights, materials, sealed and unsealed surfaces, soils, two-dimensional vegetation cover and individual three-dimensional trees. Façade and roof vegetation are included where relevant to the scenario. Meteorological forcing defines the simulated weather conditions, while population and socio-economic data are prepared separately for the exposure and vulnerability assessment.

Terrain elevation and building height serve different functions in the model geometry. Figure 3 illustrates a national digital terrain model (DTM) at 10 × 10 m resolution; a digital surface model (DSM) additionally represents above-ground structures. Reproduction requires the source, acquisition date, resolution and processing history of both datasets. The resolution of this terrain example describes the input data and does not establish the simulation grid spacing.

|                                                                                                                                       |                                                                                                                                                                                                                                                                                                                                           |                                                                                                                                                                                                                                                                                                                       |                                                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| _**Data type**_                                                                                                                       | _**Source / repository**_                                                                                                                                                                                                                                                                                                                 | _**Role in workflow**_                                                                                                                                                                                                                                                                                                | _**Open/EU alternative**_                                                                                                                           |
| [_Meteorological Observations - Amstetten_](https://data.arcadia-adaptation.eu/dataset/meteorological-observations-amstetten)         | _Amstetten station data_ [_GeoSphere Austria_](https://data.hub.geosphere.at/dataset/klima-v2-1d)                                                                                                                                                                                                                                         | _Daily meteorological information for the MUKLIMO\_3 cuboid calculation; ENVI-met forcing prepared separately_                                                                                                                                                                                                        | [_ERA5-Land_](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-land?tab=overview)                                                         |
| _Future climate scenario data_                                                                                                        | [_ÖKS15_](https://data.hub.geosphere.at/en/group/oks15)_;_ [_EURO-CORDEX_](https://cds.climate.copernicus.eu/datasets/projections-cordex-domains-single-levels?tab=overview)                                                                                                                                                              | _Provide future climatic inputs for assessing changes in urban heat exposure; select the meteorological variables and projection periods corresponding to GWL2, GWL3 and GWL4._                                                                                                                                       | [_EURO-CORDEX_](https://cordex.org/data-access/cordex-cmip5-data/cordex-cmip5-esgf/)                                                                |
| _Topography_                                                                                                                          | _Digital terrain model (DTM)_ [_BEV DTM_](https://www.bev.gv.at/Services/Downloads/Produktbezogene-Downloads/Unentgeltliche-Produkte/DGM.html)                                                                                                                                                                                            | _Ground elevation; record the resolution of the actual model inputs_                                                                                                                                                                                                                                                  | [_BEV DTM datasets_](https://www.bev.gv.at/Services/Downloads/Produktbezogene-Downloads/Unentgeltliche-Produkte/DGM.html)                           |
| [_Building Geometries with Height - Amstetten_](https://data.arcadia-adaptation.eu/dataset/building-geometries-with-height-amstetten) | _Building footprints; DSM-derived heights_ [_BEV DSM_](https://www.bev.gv.at/Services/Produkte/Digitales-Oberflaechenmodell/Digitales-Oberflaechenmodell.html)                                                                                                                                                                            | _Building heights for MUKLIMO\_3 and detailed city-centre ENVI-met geometry_                                                                                                                                                                                                                                          | [_BEV DSM datasets_](https://www.bev.gv.at/Services/Produkte/Digitales-Oberflaechenmodell/Digitales-Oberflaechenmodell.html)                        |
| [Land Cover - Wagram](https://data.arcadia-adaptation.eu/dataset/land-cover-wagram)                                                   | _CORINE land cover_ [_CLC 2018_](https://land.copernicus.eu/en/products/corine-land-cover/clc2018)                                                                                                                                                                                                                                        | _Land-cover classes and surface properties; distinguish sealed and unsealed areas_                                                                                                                                                                                                                                    | [_Copernicus Imperviousness Density 2021_](https://land.copernicus.eu/en/products/high-resolution-layer-imperviousness/imperviousness-density-2021) |
| [_Urban Tree Inventory - Amstetten_](https://data.arcadia-adaptation.eu/dataset/urban-tree-inventory-amstetten)                       | _Tree density; tree geometry (non public dataset on request, a sample_ [_here_](https://drive.google.com/file/d/1REe4jbQlVud6y68BPsDv-qn7C7PZ10UR/view?usp=sharing) _)_                                                                                                                                                                   | _Vegetation cover and trees; document provenance and scenario modifications_                                                                                                                                                                                                                                          | [_Copernicus Tree Cover and Forests_](https://land.copernicus.eu/en/products/high-resolution-layer-forests-and-tree-cover?tab=tree_cover_density)   |
| [_Socio-economic and Demographic Data_](https://data.arcadia-adaptation.eu/dataset/socio-economic-and-demographic-data)               | _A1 mobile-network data (proprietary)_ [_StatAT population_](https://www.statistik.at/en/statistics/population-and-society/population/population-stock/population-at-beginning-of-year/quarter) [_StatAT regional data_](https://www.statistik.at/en/services/tools/regional-international-data/regional-information/regional-statistics) | _Map population exposure using StatAT resident-population data and the complementary A1 mobile-network data, and relate them to heat-hazard fields for planning. Retain the spatial and temporal definitions of each source; mobile-network measures are not automatically equivalent to resident-population counts._ | [_WorldPop Data Hub_](https://hub.worldpop.org/)                                                                                                    |

_Table 2 – used data, an alternative dataset to replicate the assessment outside the study area, when available_

**Note: high resolution Topography**

_Urban climate modelling at this scale generally benefits from high-resolution topographic data, typically derived from LiDAR surveys. Such datasets allow not only an accurate description of urban topography but also the extraction of critical (information, such as building heights from digital surface models (DSM), which can then be assigned to building footprints and other model element (Figure 4)._

![](../../.gitbook/assets/lower-austria-lab3-amstetten_image4.jpg)

_Figure 3 - Administrative boundaries of the city of Amstetten overlaid on the available national DTM at 10 × 10 m resolution. This terrain model provides the base layer for urban climate simulations._

![](../../.gitbook/assets/lower-austria-lab3-amstetten_image5.png)

_Figure 4 - The DTM is a filtered terrain model without obstacles such as trees or buildings. On the right, building footprints are overlaid to highlight missing above-ground elements, which need to be integrated from complementary datasets (e.g. DSM or building inventories)._

**Meteorological inputs**

_Meteorological input requirements, and formatting, vary depending on the modelling code used. the required additional variables usually include air temperature, dew point or relative humidity, surface pressure, wind speed and direction, shortwave radiation (global, diffuse and direct), depending on your Modeling suite , please see Step 1 - Data acquisition and preparation for further advice_

The MUKLIMO\_3 indicators are the number of hot days (HD; Tmax ≥ 30°C), summer days (SD; Tmax ≥ 25°C) and tropical nights (TN; Tmin ≥ 20°C), where Tmax and Tmin denote daily maximum and minimum air temperature. Historical outputs cover 1961–1990, 1971–2000, 1981–2010 and the reference period 1991–2020. Future outputs represent GWL2, GWL3 and GWL4, corresponding to Global Warming Levels of 2°C, 3°C and 4°C above pre-industrial conditions.

The ENVI-met analysis uses hourly fields of air temperature, surface temperature, Physiological Equivalent Temperature (PET) and the Universal Thermal Climate Index (UTCI). These variables describe different aspects of the local thermal environment. GIS is used to prepare, align and map the outputs and to compare scenarios on a common spatial basis.

UMEP within QGIS can provide an alternative, potentially more accessible workflow when the licences and/or access required for ENVI-met and/or MUKLIMO\_3 are unavailable. Module selection depends on the intended analysis, the available inputs and the required outputs. Its suitability and current access conditions should be checked for the specific application, since alternative modules do not necessarily reproduce the same climate indicators or scenario results.

|                                                                           |                                                                                   |                                                                                                                                                           |
| ------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Tool**                                                                  | **Type**                                                                          | **Role**                                                                                                                                                  |
| [MUKLIMO\_3](https://dwdbib.dwd.de/retrosammlung/content/titleinfo/46464) | [Urban climate model](https://www.dwd.de/EN/ourservices/palm4u_en/palm4u_en.html) | City-wide HD, SD and TN through the cuboid method for four historical periods and three GWLs                                                              |
| UMEP (QGIS plugin)                                                        | Alternative workflow option                                                       | Possible alternative where ENVI-met and/or MUKLIMO\_3 licences or access are unavailable; suitability depends on the selected module and required outputs |
| [QGIS](https://qgis.org/)                                                 | Open-source GIS                                                                   | Spatial data preparation, integration of geospatial layers, mapping and visualisation                                                                     |
| [ENVI-met](https://envi-met.com/)                                         | Microclimate model                                                                | Three city-centre scenarios; hourly air temperature, surface temperature, PET and UTCI                                                                    |

_Table 3 – Modelling and GIS tools used or considered for the urban heat workflow._

**Note on replicability of the CRA and tools.**

To reproduce the assessment, retain the model versions and configuration files, the spatial input layers, the meteorological data and the post-processing steps. Check the current terms of use and access arrangements for each selected tool. Where ENVI-met and/or MUKLIMO\_3 cannot be accessed, the retained UMEP examples provide an alternative tutorial route, subject to the requirements of the chosen module.

#### Methodology

The methodology links a city-wide analysis of historical and future heat hazard with a detailed assessment of city-centre interventions. MUKLIMO\_3 provides the climatic indicators, while ENVI-met resolves local heat stress and the response to three scenarios. GIS supports both workflows. Their domains, meteorological forcing and output indicators are specified separately so that each result can be interpreted at its intended scale.

The four steps follow the progression from input preparation to scenario evaluation. Mean pedestrian-level PET is the primary indicator for the ENVI-met comparison. Its spatial extent, output height, evaluation hours and thermal-comfort settings are defined before simulation and retained throughout the analysis. The MUKLIMO\_3 indicators provide the broader climatic context for interpreting the local assessment.

##### Step 1 – Data Acquisition

**MUKLIMO\_3 – City-wide workflow**

The city-wide workflow begins with the study boundary, terrain, building heights, land cover, sealing and tree-density information. Historical meteorological series and the EURO-CORDEX inputs for GWL2, GWL3 and GWL4 complete the minimum dataset. The repositories in Table 2 provide access points; the station identifiers, elevation tiles and input versions used in the simulations are specified in the project data register.

Spatial preparation establishes a common coordinate system, model extent and grid alignment. Layers are reprojected and clipped, checked for missing values, and aligned in origin and cell size. Land-cover categories are translated into model classes through an explicit lookup table. Building heights are derived from compatible DSM and DTM data, and the resulting geometry is checked against local imagery. Nearest-neighbour resampling preserves categorical labels; resampling and aggregation of continuous variables are documented separately.

The historical meteorological series are prepared for 1961–1990, 1971–2000, 1981–2010 and 1991–2020. Quality control covers station identifiers, variable definitions, time conventions, missing records and filtering. Future series are prepared from the selected EURO-CORDEX runs and their corresponding GWL time windows. The GWL difference products use 2001–2020 as their reference period.

A consistent city-wide extent is used for the historical and future indicator maps. Each output retains its indicator definition, period, units and valid-data coverage. HD, SD and TN respectively represent days with Tmax ≥ 30°C, days with Tmax ≥ 25°C and nights with Tmin ≥ 20°C.

This preparation yields aligned spatial inputs, a meteorological data register and a documented mapping between source and model classes. Figure 5 illustrates the industrial-area inputs alongside a simulated temperature field at 16:00. It supports interpretation of the spatial data used in the model.

![](../../.gitbook/assets/lower-austria-lab3-amstetten_image6.png)

_Figure 5 – Amstetten industrial-area example: satellite imagery, simulated air temperature at 16:00, land-cover classes, building height, impervious surfaces and tree density. Source: Lab 3 analysis and supplied figure._

**ENVI-met – City-centre workflow**

The city-centre workflow requires the domain boundary, terrain and building geometry, construction and surface materials, soils, sealed and unsealed surfaces, vegetation and meteorological forcing. Existing façade and roof vegetation, tree geometry and vegetation parameters are recorded explicitly. Local high-resolution data are needed to represent the intervention geometry. Broader land-cover and tree-density products can support initial screening but require additional information on individual objects, materials and vegetation.

The spatial data are checked for consistent heights, units, topology and coordinates. Street-surface polygons define the area over which the canopy target is evaluated. Their extent and area are recorded, together with the spatial extent selected for the PET comparison across the three scenarios.

Meteorological forcing is prepared from measured or otherwise representative data, with the simulation date, time zone, measurement heights and quality checks documented. All three scenarios use the same weather conditions. The pedestrian output height and evaluation hours follow the model configuration and define the conditions to which the scenario comparison applies.

Mean PET is selected as the primary thermal-performance indicator (Table 4). The comparison uses the same spatial extent, height, hours and physiological assumptions, retaining the PET or PET\* variant reported by the software. Air temperature and UTCI provide supporting indicators. These choices form a common evaluation specification for baseline and scenario processing.

_Table 4 – Indicators used to quantify NbS performance_

|                                  |                                                                   |                                                                          |                                                                                                                         |
| -------------------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| **Workflow / indicator**         | **Fixed evaluation basis**                                        | **Calculation and unit**                                                 | **Interpretation and limit**                                                                                            |
| ENVI-met: PET (primary)          | Same spatial extent, height, selected hours and comfort settings  | B\_PET or S\_PET = area/time-weighted PET. R\_PET = B\_PET − S\_PET, °C. | Positive R\_PET indicates lower modelled thermal load for the selected conditions; it is not a health-outcome estimate. |
| ENVI-met: UTCI / air temperature | Same valid cells and times as the corresponding baseline quantity | R\_X = B\_X − S\_X, °C; report each variable separately.                 | Use as supporting indicators. Avoid percentage reductions of Celsius-based comfort or temperature values.               |

##### Step 2 – Model Setup

**MUKLIMO\_3 – City-wide workflow**

The prepared terrain, building, land-cover, sealing and vegetation grids are imported into the project’s MUKLIMO\_3 input structure. The model configuration specifies the domain, horizontal and vertical grid, surface parameters, boundary settings and output heights. The model version, configuration files and class mapping are retained together to make the spatial representation reproducible.

The cuboid configuration combines lower and upper values of air temperature, relative humidity and wind speed, giving eight meteorological combinations. The corner values and wind-direction settings define the interpolation framework. In the general method, eight corner simulations are required for each relevant wind direction; the project run inventory establishes which wind-direction sets were used.

The corner simulations are run with the same urban configuration. Their daily temperature evolution provides the fields required to derive maxima and minima during climatological post-processing. Before interpolation, the outputs are checked for consistent units, timestamps and heights, as well as missing values or errors reported in the model logs.

The setup produces the reference urban configuration, a corner-run inventory and the temperature fields required for cuboid interpolation. The method follows Früh et al. (2011), https://doi.org/10.1175/2010JAMC2377.1. Reproduction also requires the execution settings associated with the model version used.

**ENVI-met – City-centre workflow**

The ENVI-met setup begins with the Status Quo geometry, prepared in the model-building tools available in the installed version, such as Spaces. Buildings, materials, soils, surface types and vegetation are assigned from the Step 1 data. Domain orientation, grid dimensions, boundary buffers and terrain representation are checked before a geometry map is exported to verify the location of streets, trees and buildings.

The simulation setup specifies the forcing file and options, start time, duration, output interval and initial conditions. These are configured in the tools provided by the selected version, such as ENVIguide and Forcing Manager. Where Full Forcing is used, the imported temperature, humidity, wind and radiation or cloud information are checked against the source data. The same forcing configuration is used for all scenarios.

Following the Status Quo run, the model logs and spatial outputs are inspected before thermal-comfort calculations. The post-processing tools available in the selected version, such as BIO-met, derive PET and UTCI from valid microclimate outputs. Physiological assumptions, reference height, spatial extent and time selection are recorded and applied consistently to all scenarios.

Hourly air-temperature, surface-temperature and PET/UTCI fields are exported with their units, timestamps and georeferencing. Atmospheric variables are extracted at the selected evaluation height, while surface-temperature layers retain their surface definition. Grid alignment and valid-data coverage are checked before calculating the baseline indicators.

**Optional UMEP workflow**

Where licences or access for ENVI-met and/or MUKLIMO\_3 are unavailable, select an appropriate UMEP module in QGIS and prepare its required inputs. UMEP can provide an alternative, potentially more accessible assessment route, but module outputs are not automatically equivalent to MUKLIMO\_3 climatic frequencies or the ENVI-met scenarios. The following retained tutorial illustrations show weather-file handling and spatial data preparation for that optional route.

![](../../.gitbook/assets/lower-austria-lab3-amstetten_image7.png)

_Figure 6 – EPW weather-file inspection and editing example for the optional UMEP workflow near Amstetten._

![](../../.gitbook/assets/lower-austria-lab3-amstetten_image8.png)

_Figure 7 - On the left, the vector file with building footprint polygons classified by building type. On the right, the raster land cover layer reclassified into impervious and vegetated surfaces according to the UMEP tutorial. The example is derived from a sample city dataset provided in the official UMEP documentation._

##### Step 3 – Analysis and interpretation

**MUKLIMO\_3 – City-wide workflow**

For each day in a historical meteorological series, temperature, humidity and wind information are related to the cuboid bounds and the applicable wind-direction configuration. Trilinear interpolation combines the corner-simulation temperature fields to reconstruct daily thermal conditions. The calculation records the treatment of missing days, values outside the parameter range and the time convention used to derive daily extrema.

Daily Tmax and Tmin are derived for each grid cell. Annual HD, SD and TN counts are obtained using the thresholds defined in Step 1 and averaged over each historical period. The calculation is repeated for the EURO-CORDEX series associated with GWL2, GWL3 and GWL4. Absolute counts and changes are mapped separately, with the valid years documented for each product.

Changes associated with future warming are calculated as count\_GWL − count\_2001–2020. The corresponding 2001–2020 product therefore provides the reference for each GWL difference map, whereas 1991–2020 remains the stated historical reference period for the relevant absolute products. These differences describe changes in climate hazard. Hourly temperature fields for a typical hot day are interpreted separately from the long-term counts.

![](../../.gitbook/assets/lower-austria-lab3-amstetten_image9.png)

![](../../.gitbook/assets/lower-austria-lab3-amstetten_image10.png)

_Figure 8: Example results.._

The climatic maps can be combined with population and vulnerability information where their spatial and temporal resolutions are compatible. This extends the interpretation from physical hazard to its relevance for people. Where independent observations are available, validation compares equivalent temperature quantities, heights and times. Land-surface temperature and near-surface air temperature require separate treatment.

**ENVI-met – City-centre workflow**

The Status Quo analysis describes the hourly distribution and daily evolution of air temperature, surface temperature, PET and UTCI. Evaluation uses the times and levels defined in Step 1. Geometry-related artefacts and the representativeness of the meteorological forcing are examined before interpreting spatial contrasts or comparing interventions.

The baseline PET indicator is calculated as B\_PET = Σ(a\_i × Δt\_j × PET\_ij) / Σ(a\_i × Δt\_j), where i denotes valid grid cells, j the selected hourly outputs, a\_i cell area and Δt\_j the represented duration. For equal-area cells and equally spaced outputs, this is the mean across the selected cells and times. Hourly means are retained alongside the aggregate to describe temporal variation, using a consistent height and set of physiological assumptions.

The baseline record includes the model version, scenario identifier, domain, date, time zone, evaluation hours, height, PET variant, physiological settings and valid-data coverage. This record defines the basis for Step 4. Where missing outputs require exclusions, the baseline and scenario indicators are calculated over the same valid cells and hours.

Interpretation relates the baseline thermal patterns to the urban geometry and, where appropriate, population and vulnerability data. Uncertainty arises from meteorological forcing, vegetation properties, soil moisture, materials and model resolution. The resulting indicators describe the simulated thermal environment; estimating health outcomes or annual population exposure requires additional evidence.

![](../../.gitbook/assets/lower-austria-lab3-amstetten_image11.jpg)

_Figure 9: Absolute PET values for different scenarios \[example result..]_

_Table 5 – Output products and interpretation across the two modelling scales_

|                                           |                                                              |                                                                                                                     |
| ----------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| **Product**                               | **Spatial/temporal scope**                                   | **Use and caveat**                                                                                                  |
| MUKLIMO\_3 hot-day temperature fields     | City-wide; hourly typical hot reference day                  | Interpret the daily temperature evolution; keep separate from long-term indicator counts.                           |
| Hot days, summer days and tropical nights | 1961–1990, 1971–2000, 1981–2010, 1991–2020; GWL2, GWL3, GWL4 | Mean annual absolute HD, SD and TN counts from daily maxima and minima.                                             |
| ENVI-met thermal variables                | City centre; hourly fields                                   | Air temperature, surface temperature, PET and UTCI; compare compatible times and heights.                           |
| ENVI-met baseline-minus-scenario maps     | Matched ENVI-met grids and times                             | Status Quo minus tree-removal or Greening output: positive values mean lower modelled thermal load in the scenario. |
| Exposure and vulnerability overlays       | Population-grid/time support                                 | Support spatial prioritisation; avoid inferring individual risk directly.                                           |
| MUKLIMO\_3 GWL differences                | Each GWL minus 2001–2020                                     | Difference in mean annual HD, SD or TN counts; preserve the stated comparison period.                               |

Figures 10 and 11 remain UMEP tutorial illustrations. They provide context for the optional workflow and are not reported baseline results from the Amstetten ENVI-met case study.

![](../../.gitbook/assets/lower-austria-lab3-amstetten_image12.png)

_Figure 10 – Above: Wind speed and global radiation from epw-file. Below: Air temperature from ground station data compared with those simulated in the grid of the model including the station (source_ (Note 1) _)_

![](../../.gitbook/assets/lower-austria-lab3-amstetten_image13.jpg)

_Figure 11 – example of temperature difference in mean ground temperature \[°C] for an urban area simulated with UMEP._

##### Step 4 – NbS Scenario Testing

**Scenario 1 – Status Quo** represents the existing city-centre configuration, including buildings, surfaces and trees, and provides the reference for both scenario comparisons.

**Scenario 2 – Negative scenario** removes all urban trees within the simulation domain. This comparison evaluates the thermal consequences of losing the existing tree cover.

**Scenario 3 – Greening** combines 50% canopy cover over street surfaces with 30–40% façade and roof greening. The implemented coverage is recorded separately for streets, façades and roofs, using the corresponding area definitions.

Scenario configurations are derived from Status Quo by modifying the specified tree and greening inputs. The extent of implementation is checked against the street-surface polygons and the defined façade and roof areas. Street canopy cover is calculated from the union of tree crowns intersecting street surfaces to avoid counting overlapping crowns more than once. Meteorological forcing, simulation duration, grid, evaluation times, height and thermal-comfort settings are held constant.

Scenarios 2 and 3 are then run and processed using the same PET/UTCI procedure as Status Quo. Model logs and geometry checks support quality control, followed by alignment of the exported fields. All comparisons use common valid cells and hours. If geometry or missing outputs require exclusions, the baseline indicator is recalculated on that same basis.

Scenario means, S2\_PET and S3\_PET, are calculated using the area- and time-weighted expression in Step 3. Thermal effects are expressed as R2\_PET = B\_PET − S2\_PET and R3\_PET = B\_PET − S3\_PET, in °C. Positive values indicate lower PET in the scenario and negative values indicate higher PET. Hourly difference maps and indicator series complement the aggregate by showing where and when conditions improve or deteriorate. The same sign convention applies separately to UTCI and air temperature.

![](../../.gitbook/assets/lower-austria-lab3-amstetten_image14.png)

_Figure 12: PET Delta between the “Null-” and “Greening” scenario. Showing NbS effects on heat load in public space._

![](../../.gitbook/assets/lower-austria-lab3-amstetten_image15.png)

_Figure 13: Area shares of PET-classes for the three different scenarios._

The Greening comparison is the primary assessment of NbS performance, while the tree-removal comparison describes the contribution of existing trees. Table 6 places these physical comparisons within a broader framework of hazard, exposure, sensitivity and adaptive capacity. Canopy and greening percentages describe intervention extent; thermal performance is reported as absolute differences in °C.

#### Bonus section: example dataset

In this [Zip Archives](https://drive.google.com/drive/folders/134nCu9uVgBshZZY85HQ7vfMilrYNYSjn?usp=drive_link) users can find the spatial input datasets, model configuration files and meteorological data used for the MUKLIMO\_3 and ENVI-met workflows described in this tutorial for the urban area of Amstetten, Austria.

##### MUKLIMO\_3 dataset

The package includes the following files:

Spatial input data (ESRI ASCII Grid, 50 m resolution):

* ter.asc – Digital Elevation Model (DEM)
* landcover.asc – Land-use and land-cover classes
* h1.asc – Mean building height
* vg1.asc – Building coverage fraction
* wai1.asc – Building wall-area index
* vs.asc – Sealed-surface fraction
* sigbm.asc – Tree canopy cover and density

Model configuration and additional data:

* lutab.rs – Lookup table defining land-cover parameters
* muklimo.in – MUKLIMO\_3 model configuration and simulation settings
* amstetten\_population.gpkg – Population grid for spatial exposure analysis

The raster datasets cover a 12.5 × 12.5 km area at 50 m resolution (EPSG:31259). The population layer uses EPSG:25833 and must be reprojected before combining it with the model rasters.

##### ENVI-met dataset

The package includes the following files:

Spatial input data (GeoPackage):

* bbox/amstetten\_envi\_bbox.gpkg – Model domain boundaries
* buildings/amstetten\_envi\_buildings.gpkg – Building footprints, heights and greening attributes
* landcover/amstetten\_envi\_surfaces.gpkg – Surface and soil classes with ENVI-met material IDs
* vegetation/amstetten\_envi\_vegetation.gpkg – Grass, forest and other vegetation areas
* trees/amstetten\_envi\_trees\_city.gpkg – Existing municipal trees
* trees/amstetten\_envi\_trees\_private.gpkg – Existing private trees
* trees/amstetten\_envi\_trees\_private\_city.gpkg – Combined municipal and private trees
* trees/amstetten\_envi\_trees\_greening.gpkg – Proposed trees for the greening scenario
* trees/amstetten\_envi\_trees\_all.gpkg – Combined existing and proposed tree dataset

Meteorological input data:

* amstetten\_envi\_met\_input\_20240824.csv – Meteorological time series (23–26 August 2024), including air temperature, humidity, wind, precipitation and cloud cover at 10-minute intervals.

The ENVI-met spatial datasets use EPSG:25833 and cover a model domain of approximately 1.21 × 1.34 km. The tree layers represent overlapping inventories and should not be counted independently.

##### Dataset use and reproducibility

The accompanying README.md files provide further details on the datasets, spatial references, attributes, units and model settings.

The MUKLIMO\_3 datasets support the preparation of urban climate simulations and population exposure analysis, while the ENVI-met datasets provide the spatial and meteorological inputs for detailed microclimate modelling, including existing vegetation and proposed greening interventions.

Users can explore these datasets in GIS software and use them to prepare the model configurations and scenarios described in the tutorial before applying the workflows to other study areas.

### Notes

1. [https://umep-docs.readthedocs.io/projects/tutorial/en/latest/Tutorials/UWGSpatial.html#executing-the-model](https://umep-docs.readthedocs.io/projects/tutorial/en/latest/Tutorials/UWGSpatial.html#executing-the-model)
