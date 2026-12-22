# Emilia-Romagna - Lab 3 - Forest Nurseries Romagna

### Region 1 - Innovation Lab 3: Controlled Infiltration Strips aimed to favour water quality and storage/Emilia-Romagna

### Introduction and Objectives of the Climate Risk Assessment

#### Regional context.

Co-Innovation Lab 3 focuses on the Castellaro forest nursery (Fig. 1), owned by the Emilia-Romagna Region and located in the municipality of Galeata, in the Bidente Valley of the Northern Apennines, Italy.

![](../../.gitbook/assets/er-lab3-controlled-infiltration-strips_image1.png)

_Figure 1 - Study area: Castellaro Forest Nursery_

The Lab examines **how a specific Nature-based Solution (NbS) can improve both water quality and water availability within the catchment upstream of the nursery, while supporting the reliability of its irrigation supply.** The study area links upland pastures and arable land, a wooded hillslope and the nursery itself, which is irrigated with water from a spring conveyed to a storage reservoir. Extreme rainfall events in May 2023 and September 2024, together with associated landslide activity, have highlighted the vulnerability of this system and reinforced concerns about erosion, sediment transport, diffuse pollution, seasonal water availability and local groundwater pathways. Within this context, the Lab is assessing the potential role of **Controlled Infiltration Strips (CIS)** located at the agricultural–woodland interface. The proposed strips are intended to intercept and redistribute surface runoff, promote controlled infiltration and natural filtering, and potentially improve water quality and spring-water availability, subject to confirmation of the relevant hydrogeological connections.

The selection of the study area, the development of the CIS concept and the assessment of its suitability have required close integration of stakeholder preferences and knowledge with hydrogeological, soil, forestry and agronomic expertise coming from both project partners and stakeholders. Local water and land experts involved in the deliberative process helped define priorities, identify feasible intervention areas and refine the proposed solution. This allowed the lab to develop a concept tailored to both social and technical needs in the Lab. Detailed site characterisation of geological, soil, hydrological and vegetation conditions provided the basis for developing a methodology for CIS assessment. In parallel, activities within the nursery address irrigation requirements, soil-water availability and irrigation-system performance. These activities support water-balance estimates and irrigation scheduling through the IRRIFRAME decision-support system.

By combining stakeholder engagement, field monitoring, site characterisation and hydrological modelling, the Lab aims to assess the feasibility and potential performance of CIS in relation to both catchment processes and nursery water demand. This approach links the sustainable production of forest planting material with the wider implementation of NbS in agricultural–woodland landscapes.

![](../../.gitbook/assets/er-lab3-controlled-infiltration-strips_image2.jpg)

_Figure 2 - Controlled Infiltration Strips localization showing the contributing catchment, pastures, wooded hillslope, spring and nursery._

The intervention is designed to be located in the upper part of the small catchment overlooking the nursery, near the transition between permanent pastures/arable land and the wooded hillslope (Fig. 2). The preliminary layout identifies an approximate length of 480 m. This represents the indicative extent of the proposed intervention, rather than a final construction length. Its exact alignment, continuity and possible subdivision into separate sections will be evaluated depending on local topography, runoff pathways, soil depth and permeability, geological conditions and land availability.

The concept combines runoff interception and redistribution with infiltration through soil and vegetation (Fig. 3). During rainfall, water flowing downslope from the pastures would enter the strips, where increased surface roughness and shallow temporary storage would slow the flow and extend its contact with the soil. The strips will include vegetated permeable surfaces distributed within shallow contour-aligned depressions. These trenches will be 5 m wide and around 0.6 m deep. These features would distribute water along the contour-aligned strips reducing the speed of run-off water but also the volumes passing from the pastures to the wooded slope.

![](../../.gitbook/assets/er-lab3-controlled-infiltration-strips_image3.jpg)

_Figure 3 - Controlled Infiltration Strips (CIS) dimensions and rendering. The picture was not developed to provide an executive project, but to provide an exemplification of CIS aimed at favouring its comprehension by stakeholders._

The proposed location also offers the opportunity to intercept sediments and pollutants transported in runoff from the grazing areas before they move farther downslope. Vegetation and the underlying soil could provide sediment retention and pollutant attenuation, complementing the hydrological function of the strips. However, the degree of treatment will depend on runoff distribution, residence time, soil properties and the substances present. Vegetation will consist exclusively of native species suited to the local ecological context and the intended functions of the CIS, selected on a case-by-case basis according to soil conditions, water availability and position within the strips. Potential candidates include shrubs such as elder (Sambucus nigra), common dogwood (Cornus sanguinea) and blackthorn (Prunus spinosa), alongside trees such as field maple (Acer campestre) and manna ash (Fraxinus ornus). The final species mix will be defined during detailed design, taking account of compatibility with existing vegetation and the expected alternation between wet and dry conditions.

The intended connection with the nursery operates through the existing water supply system. Water infiltrating in suitable areas of the upper catchment could contribute to subsurface storage and, where hydraulic connectivity exists, support the spring located in the wooded slope, supplying the nursery’s water storage basin. This pathway remains a hypothesis to be evaluated against the site’s hydrogeological characteristics. Increased infiltration at the strips cannot automatically be equated with an equivalent increase in spring discharge or irrigation water availability. The assessment must consider the destination and timing of subsurface flows in relation to seasonal nursery demand.

![](../../.gitbook/assets/er-lab3-controlled-infiltration-strips_image4.gif)

_Figure 4 - Castellaro Forest Nursery NbS virtuous circle._

The combination of CIS, the nursery’s storage reservoir and irrigation management through IRRIFRAME provides an integrated approach linking catchment processes with water storage and plant water demand. Within this approach, CIS are intended to improve runoff management, natural filtering and infiltration, while the reservoir stores water for irrigation and IRRIFRAME supports its efficient use through water balance calculations and irrigation scheduling. Discussions with project partners and local stakeholders identified this combination as a promising basis for making better use of local water resources and supporting the nursery’s production of planting material for wider NbS implementation.

Beyond the site considered in this project, this integrated approach offers opportunities for replication in territories facing comparable water-quality and seasonal water-availability challenges. Its transferability lies in combining complementary measures adapted to local conditions: managing runoff at agricultural–woodland interfaces, making effective use of available storage and aligning irrigation with plant requirements. The participatory process is central to this adaptation, bringing together technical evidence, landowners’ knowledge and water users’ needs to identify suitable configurations and management arrangements. The Castellaro experience can therefore provide a methodological reference for other sites, combining stakeholder engagement, site characterisation, modelling and monitoring to assess feasibility, refine design and evaluate performance.

#### Scope of the tutorial.

This tutorial describes a replicable Climate Risk Assessment (CRA) workflow designed for a mixed forest–agricultural landscape in Emilia-Romagna. The assessment focuses on **Controlled Infiltration Strips (CIS)** as a Nature-Based Solution to address flash runoff, erosion, and water scarcity. Two complementary workflows are presented:

* a **sub catchment-scale workflow**, aimed at quantifying how NbS influence runoff, water harvesting and water quality.
* a **site-scale workflow**, focused on the water demand and irrigation management of a single forest nursery assessing how improved water harvesting capacity supports sustainable operations.

Both workflows integrate geospatial datasets, environmental monitoring, and climate information, and are structured so that methods can be transferred and adapted to other regions. The approach supports the integration of NbS into adaptation planning, providing indicators for land-use strategies, water management, and regional policy development.

**Disclaimer**

This tutorial is intended as a general workflow example and does not replace software-specific documentation (e.g., GIS, hydrological, hydraulic models’ user/technical manuals). Users are expected to be familiar with geospatial data formats, pre-processing techniques, and the basic concepts of hydrological and environmental modelling. Inputs, outputs, and methodological details may need to be adapted depending on data availability, local conditions, and the specific software selected for the analysis, before attempting to replicate this workflow

#### CRA objectives

The CRA in Innovation Lab 3 aims to:

* **Establish the baseline** — Define the current hydrology and water-quality status of the Galeata–Santa Sofia sub-catchment.
* **Quantify CIS effects at sub-catchment/micro-catchment scale** — Measure changes in infiltration rate, catchment water-harvesting potential, and runoff peaks, under current conditions and, where available, projected climate.
* **Evaluate pollutant retention/phytoremediation and erosion control** — Track Nitrogen, Phosphorus, and Suspended Solids (SS) to assess water-quality improvement and sediment trapping.
* **Assess site-scale irrigation implications** — Quantify nursery water demand and examine whether increased water-harvesting potential can meet the optimized demand at the nursery, noting that catchment and site workflows are run independently.
* **Support planning and policy** — Deliver decision-ready indicators/data for Water Protection Plans (PTAs) and Rural Development Programs (RDPs) and future design guidelines for CIS.

#### Intended users.

The outputs are designed for **regional policymakers and planners, land-reclamation consortia and environmental organisations** that need quantitative, model-based evidence to:

* Support the draft or update Water Protection Plans (PTAs) and Rural Development Programs (RDPs) measures,
* develop best practices for Controlled Infiltration Strips and other NbS,
* guide day-to-day decisions on irrigation scheduling and soil-erosion control within the study catchment or in the specific area (e.g. nursery area in this case)

### Catchment-Scale Hazard: Runoff, Erosion & Water Quality

#### Description and context

The study area is the Galeata–Santa Sofia sub-catchment in the upper Bidente–Ronco basin, Emilia-Romagna. It is a mixed forest–rural–agricultural landscape affected by flash runoff from heavy rainfall and by summer water scarcity. These hazards impact water availability, soil stability, and crop productivity.

This workflow establishes the baseline hydrology and water-quality status, then tests Controlled Infiltration Strips (CIS) as a Nature-Based Solution at hillslope and riparian locations. The analysis quantifies changes in **infiltration rate**, **catchment water-harvesting potential**, and **runoff peaks**, and tracks **Nitrogen**, **Phosphorus**, and **Suspended Solids (SS)** to evaluate pollutant retention and sediment trapping. Climate-change scenarios can be included where compatible datasets are available.

The assessment uses regional datasets for elevation, soils, land use, and daily meteorology, complemented by open European alternatives when replication outside the region is needed. Outputs are geospatial layers and tables suitable for supporting land planning measures Proposed set of indicators aims to isolate the CIS signal on catchment hydrology and water quality: changes in runoff peaks/base-flow, added infiltration and water-harvesting, and sediment/nutrient concentrations follow the original scope to deliver decision-ready evidence for regional planning measures.

| **Dimension**       | **Indicator(s)**                                        | **Unit**          | **Purpose**                                              |
| ------------------- | ------------------------------------------------------- | ----------------- | -------------------------------------------------------- |
| Hydrologic response | Runoff peak at catchment outlet; Base-flow              | m³ s⁻¹            | Detect peak attenuation and base-flow change due to CIS. |
| Water storage       | Infiltration rate; Catchment water-harvesting potential | m d⁻¹; m³ month⁻¹ | Quantify added soil-water and storage from CIS.          |
| Water quality       | Nitrogen; Phosphorus;                                   | mg L⁻¹            | Evaluate pollutant-filtering effectiveness.              |
| Erosion             | Suspended Solids (SS) concentration                     | mg L⁻¹            | Assess sediment trapping by forest cover.                |

_Table 1 – key indicators tracked- Catchment-Scale Hazard: Runoff, Erosion & Water Quality_

The Figure 5 shows the study basin with the sub-basin highlighted in red where the Soil and Water Assessment Tool Plus (SWAT+) model will be applied. It should be noted that the basin represented is the one obtained from the first simulations and is therefore not final. Moreover, the small size of the identified basin requires further evaluations to determine whether or not to confirm this preliminary result.

![](../../.gitbook/assets/er-lab3-controlled-infiltration-strips_image5.jpg)

_Figure 5– Example of the study area and the sub-basin in red where SWAT+ will be applied._

#### Data sources and tools

Catchment-scale analysis uses regional elevation, soils, land-use, and daily meteorology to delineate sub-basins, parameterize hydrological response units, and force baseline vs CIS scenarios. Open European datasets are listed to enable replication beyond Emilia-Romagna.

| **Data type**                                                                                                                                   | **Source**                                                                                                                                             | **Role in workflow**                                                      | **Open/EU alternative**                                                                                                                                                                                                                                                                                                                       |
| ----------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [DTM 5X5m latest edition](https://data.arcadia-adaptation.eu/dataset/dtm-5x5m-latest-edition)                                                   | Emilia-Romagna Geoportal ([open- WCS service](https://geoportale.regione.emilia-romagna.it/servizi/servizi-ogc/wcs))                                   | Delineates watershed & sub-basins; slope & flow-direction grids for SWAT+ | Copernicus DEM - Global and European Digital Elevation Model [(open – raster 30m, 10m for selected users)](https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/collections-description/COP-DEM)                                                                                                    |
| [Soil Map](https://data.arcadia-adaptation.eu/dataset/https-datacatalog-regione-emilia-romagna-it-catalogcta-dataset-r_emiro_2016-01-28t184735) | Emilia-Romagna regional soil map ([open , shapefile )](https://datacatalog.regione.emilia-romagna.it/catalogCTA/dataset/r_emiro_2016-01-28t184735)     | Supplies texture, OC, Ksat for each HRU; controls infiltration & erosion  | [European Soil Database v2.0 (vector and attribute data)](https://esdac.jrc.ec.europa.eu/content/european-soil-database-v20-vector-and-attribute-data)                                                                                                                                                                                        |
| [Land Use - 2023](https://data.arcadia-adaptation.eu/dataset/land-use-2023)                                                                     | ([open AGREA shapefile](https://geoportale.regione.emilia-romagna.it/catalogo/dati-cartografici/pianificazione-e-catasto/uso-del-suolo/layer-uso2023)) | Re-mapped to HRUs to parameterize vegetation and management               | [CORINE Land Cover 2018 (vector/raster 100 m), Europe, 6-yearly](https://land.copernicus.eu/en/products/corine-land-cover/clc2018)                                                                                                                                                                                                            |
| [Daily Meteorology Data](https://data.arcadia-adaptation.eu/dataset/daily-meteorology-data)                                                     | ARPAE DEXT3R [(open- gauges time series)](https://simc.arpae.it/dext3r/)                                                                               | Atmospheric baseline and CIS scenarios                                    | Daily gridded observational dataset for precipitation, temperature, E-OBS [(open , gridded )](https://surfobs.climate.copernicus.eu/dataaccess/access_eobs.php), ERA5-Land post-processed daily statistics from 1950 to present ( [open, raster](https://cds.climate.copernicus.eu/datasets/derived-era5-land-daily-statistics?tab=overview)) |

_Table 2 – used data, an alternative dataset to replicate the assessment outside the study area, when available_

**Climate change effects**

_Bias-corrected climate-projection datasets may be incorporated, with particular focus on hydrogeological modelling._

_For example_ [_Copernicus Temperature and precipitation climate impact indicators from 1970 to 2100 derived from European climate projections_](https://cds.climate.copernicus.eu/datasets/sis-hydrology-meteorology-derived-projections?tab=overview)_;_ [_Climate and energy indicators for Europe from 2005 to 2100 derived from climate projections_](https://cds.climate.copernicus.eu/datasets/sis-energy-derived-projections)_._

As tools you need a GIS platform, likely QGIS 3 LTR or higher given the availability of a specific plugin for the QSWAT+ to build the catchment model, and the SWAT+ Editor to configure and run simulations; the SWAT+ installer bundles QSWAT+ and the Editor, and QSWAT+ requires SWAT+ Editor v3.0+

| **Tool**                                                    | **Type**                                                             | **Role in this workflow**                                                                                           |
| ----------------------------------------------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| [QGIS](https://qgis.org/download/)                          | Desktop GIS                                                          | Data prep, watershed delineation, HRU definition, mapping, results viewing.                                         |
| QSWAT+ (QGIS plugin included in swat + installer hereafter) | SWAT+ pre/post-processor                                             | Build sub-basins, LSUs, HRUs; export to SWAT+; visualize outputs and compare scenarios.                             |
| [SWAT+ Editor](https://swat.tamu.edu/software/plus/)        | Model [editor/runner](https://swatplus.gitbook.io/docs/installation) | Import project DB, set weather data and print options, run SWAT+, write outputs to SQLite for QSWAT+ visualization. |

_Table 3 – used tools and role in the workflow, all tools are free to use._

#### Methodology

##### Step 1 - Data acquisition and preparation

This step assembles regional inputs and prepares a coherent catchment dataset before any model run. Acquire the base geospatial layers (e.g., 5 m DTM from the Emilia-Romagna Geoportal, regional soil map, 2023 land-use shapefile) and **clip them to a single area-of-interest mask**. Reproject to a **common CRS**, align **resolution and extent**, and fix No Data or geometry issues to ensure clean overlays. Build a **land-use and soil crosswalk** so that classes and attributes match the categories and parameters expected later in the analysis; include slope derivation where needed to support hydrological response unit (HRU) structuring in subsequent steps. (Figure 6).

Prepare meteorological inputs as **station-based daily Time Series** in the model’s required text format. For each gauge provide **ID, name, latitude, longitude, elevation**, and a file with daily values; use the documented variable set and **units** and apply the specified **missing-value code**. Typical variables are precipitation and max/min temperature, with solar radiation, wind, and relative humidity either provided or simulated by the weather generator. During runs, each sub-basin is associated with the **nearest** available precipitation and temperature stations.

**Read the model documentation first** to confirm exact fields and layouts. Keep the simulation period consistent with the available time frame (e.g. from ARPAE ground stations).

The following images (Figure 6) show the basin analysed within **Innovation Lab 3**, together with the results of the first tests carried out with **SWAT+** on the study area in terms of **Full HRU** and **Actual HRU**. It should be noted that the simulations are still ongoing; therefore, the results presented here are only **preliminary**.

![](../../.gitbook/assets/er-lab3-controlled-infiltration-strips_image6.png)

_Figure 6- Example of preprocessing of geospatial base layers clipped to the area of interest. Figure A represents the preliminary watershed identified from the first simulations; Figure B shows the basin with the DEM background; Figure C illustrates the Full HRUs and Figure D the basin with the Actual HRUs (see note for the definition of Full and Actual HRUs)._

**Note: Difference between Full HRU and Actual HRU**

**Full HRU**: all unique combinations of land use, soil type, and slope are represented, even if they cover a very small area. This allows for maximum spatial detail but increases the number of HRUs and computational effort. **Actual HRU**: only HRUs above user-defined thresholds are kept, while smaller ones are merged into larger units. This reduces model complexity and simulation time, at the cost of some spatial detail.

**Note: Dimensions of the selected area**

The sub-basin selected as Lab 3 constitutes an interesting case study for the NbS context. However, to the sole hydrogeological modelling perspective, the catchment above the forest nursery is relatively small (both extent and variety of HRU) to achieve the full potentials of such models which are generally implemented in larger areas. Nonetheless, modelling challenges are often not affected by the basin size and the selected area’s dimensions offer the possibility of more accurate results.

##### Step 2 - Model setup and run.

Load the pre-processed geospatial layers and station-based meteorological series into the modelling environment and define the study area (Galeata–Santa Sofia) and time window for the **baseline**. Use the same spatial framework and forcing prepared in Step 1.

Initialize the model with the catchment topology, soil–land-use attributes, and daily climate forcing so that it reproduces present hydro-geological processes. Configure a suitable warm-up and the daily time step.

The baseline run must yield decision-ready outputs for the key indicators tracked in Table 1: **runoff peak** and **base-flow** at the outlet, **infiltration/storage proxies**, and **water-quality/erosion indicators** (here we focus on **water flow, soil erosion, and nutrient dynamics**). Results are saved as tables and can be linked to sub-basin/HRU layers for inspection in GIS.

Baseline processing, in brief: perform **DEM-based topographic processing** to delineate watershed, sub-basins, and channels; then **assign attributes** by intersecting land use, soils, and slope to create **HRUs**; finally **run the daily water-balance and water-quality simulation** so outputs can be mapped and analyzed at **HRU/LSU/channel** level, including sediment.

![](../../.gitbook/assets/er-lab3-controlled-infiltration-strips_image7.jpg)

_Figure 7 – example of topographic processing delineates the watershed, sub-basins, and channels from the DEM. After reading grids and intersecting land use, soils, and slope, potential HRUs are created as polygons, enabling HRU-level mapping and analysis, source_ [_QSWAT+ manual_](https://1905549715-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FgsvY4UbwriwcK1CI5lan%2Fuploads%2FgHq0X4ezLSWlotZ8Llyv%2FQSWATPlus%20Manual_v3.0.pdf?alt=media\&token=dcaf77fa-a670-4a62-86d6-4451d593e69b)_. The images represent an illustrative example and are not related to our case study, as the modeling is still in progress and consistent results are not yet available._

**Note — interface options**

_This tutorial targets QSWAT+ within QGIS. However, the SWAT+ toolchain can be used without the GIS interface by working directly with the SWAT+ Editor and its runners. If you prefer not to use QGIS, consult the official_ [_SWAT+ software page_](https://swat.tamu.edu/software/plus/) _for alternative installers and workflows, then keep project databases and input folders consistent with this tutorial._

##### Step 3 - Analysis and interpretation

We convert the baseline run into decision-ready indicators by extracting outlet runoff peak and base-flow, computing infiltration/storage proxies, and reading water-quality and erosion metrics (N, P, SS) at sub-basin and HRU level, consistent with the Lab 3 scope.\
Results are inspected as tables and geospatial layers in GIS to map HRU/sub-basin patterns, plot time series, and export summaries for reporting; this locates runoff hot spots, sediment sources, and reaches with elevated nutrient.\
Relate spatial signals to soils, land use, slope, and drainage, then record where baseline conditions meet objectives and where they do not. This becomes the key indicators baseline and the sole reference for Step 4 comparisons.

Use two standard outputs (Figure 8, Figure 9): **a static HRU map** and an outlet flow time series. The HRU map is generated as a static shapefile with aggregated metrics ready for GIS analysis; the outlet series is plotted with **SWATGraph options** and can be compared with recorded values, for example a gauged hydrograph.\
If a gauge exists at basin closure, compare simulated and observed discharge and **iteratively refine the baseline setup before proceeding to Step 4,** also quality parameters may be compared in output Vs observed values.

![](../../.gitbook/assets/er-lab3-controlled-infiltration-strips_image8.png)

_Figure 8 - Top: Static HRU results Bottom: Outlet discharge time series. The static view exports HRU polygons with model metrics for GIS analysis; the time series plots simulated flow at basin closure and supports calibration against observed hydrographs, source_ [_QSWAT+ manual_](https://1905549715-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FgsvY4UbwriwcK1CI5lan%2Fuploads%2FgHq0X4ezLSWlotZ8Llyv%2FQSWATPlus%20Manual_v3.0.pdf?alt=media\&token=dcaf77fa-a670-4a62-86d6-4451d593e69b)

![](../../.gitbook/assets/er-lab3-controlled-infiltration-strips_image9.gif)

_Figure 9 - EXPLANATORY Example: with the sample data provided, above, in the basin, the outflow is simulated as the result of runoff, drainage, and infiltration. The colour represents the monthly risk index (with green-blue indicating the highest flow rates)._

##### Step 4 - CIS testing.

Duplicate the calibrated baseline, keep forcing, spatial setup, warm-up, and print options identical, and introduce **Controlled Infiltration Strips** by **converting only the selected hillslope and riparian polygons to forest where Lab 3 plans CIS**. Do not change soil or climate inputs. Re-run the same period so any change reflects the CIS signal on the key indicators tracked in Table 1 (runoff peak, base-flow, infiltration/storage proxies, N, P, SS).

Compare baseline and CIS by exporting static HRU/sub-basin layers and plotting outlet hydrographs; map deltas in GIS and overlay hydrographs to show peak attenuation and base-flow shifts. This mirrors the project’s intended use of SWAT+ to test CIS scenarios against the present conditions defined in Step 2–3. Use QSWAT+ **visualization options** to generate static result layers and **SWATGraph** for discharge time series at basin closure when inspecting differences.

Eventually introduce **Climate Change effect in weather forcings** to test more climate related scenarios with/wo CIS.

To provide an explanatory example, the output with the outflow and flooded area can be used to analyze NBS implementation for wetlands and lamination basins (in blue):

![](../../.gitbook/assets/er-lab3-controlled-infiltration-strips_image10.png)

_Figure 10 - explanatory example, the output with the outflow and flooded area can be used to analyze NBS implementation for wetlands and lamination basins (in blue)_

USES:

**Scenario Assessment:** Allows comparison between situations _with_ and _without_ NbS interventions, providing a quantitative estimate of the benefits of wetlands, riparian buffers, reforestation, and other green solutions.

**Scalability and Detail:** Thanks to the flexible structure of sub-basins and landscape units, it is possible to analyze interventions from the local level to the basin scale, thus integrating site-specific actions with territorial planning.

**Decision Support:** The modeling results (reduced flood risk, lower erosion, greater water retention) are clear and communicable indicators for public decision-makers, technicians, and stakeholders.

**Integration with Territorial Data:** GIS interfaces and calibration tools make the model an operational and replicable instrument, capable of interacting with the information systems of agencies and consortia.

### Nursery-Scale Hazard: Irrigation Water Demand & Drought Resilience

#### Description and context

The nursery in the Galeata–Santa Sofia area is analysed to quantify **nursery plants** water requirements and support drought-resilient irrigation scheduling. The assessment uses a field-scale decision-support tool (IRRIFRAME; open alternative AquaCrop) that ingests site-specific inputs—soil analyses from a specific season, continuous soil-moisture readings, **coefficients (Kc) for nursery plants**, local meteorology, and recorded irrigation events—and returns **tabular demand estimates;** compatible **climate projections may be explored for future demand**. This nursery workflow is methodologically independent from the catchment analysis and informs operational water management and planning.

Key indicators tracked in this tutorial at a Nursery-Scale are listed hereafter:

| **Dimension**                      | **Indicator(s)**                              | **Unit**          | **Purpose**                                                                            |
| ---------------------------------- | --------------------------------------------- | ----------------- | -------------------------------------------------------------------------------------- |
| Irrigation demand                  | Crop water need (ETc for nursery plants)      | mm d⁻¹; mm/season | Computed from daily ETo and Kc by growth stage.                                        |
| Irrigation scheduling & efficiency | Irrigation advice (next date and event depth) | date; mm/event    | Event timing and depth from soil–plant water balance thresholds (“irrigation advice”). |

_Table 4 – key indicators tracked-Nursery scale-water demand._

#### Data sources and tools

At local scale, an irrigation-balance model (field, block, or nursery in this example) needs **site-specific inputs** to compute (Note 1) **crop evapotranspiration (ETc)** and get the **irrigation advice** (“when” and “how much”): recent soil analyses, soil-moisture observations, crop coefficients for nursery plants, daily meteorology, and irrigation logs. Outputs are typically tabular; you may also consult the IRRIFRAME documentation ([ENG](https://www.irriframe.it/irriframe/Content/IrriFrame_Documentation_english_version.pdf) leaflet, [ITA](https://www.irriframe.it/irriframe/Content/Manuale_Irriframe.pdf) manual) to get more details on how such water balance models works.

IRRIFRAME is a web-based irrigation decision support system developed by ANBI and the Canale Emiliano Romagnolo (CER) and widely adopted in Emilia-Romagna for operational irrigation management. The tool is designed to support farmers, technicians, and water managers in optimizing irrigation scheduling at field, crop-block, or nursery scale, with the objective of improving water-use efficiency and reducing unnecessary withdrawals.

IRRIFRAME implements a daily soil–plant–atmosphere water-balance model. It combines local meteorological data (precipitation, air temperature, and reference evapotranspiration), crop-specific coefficients (Kc by phenological stage), soil physical properties (field capacity, wilting point, texture), and recorded irrigation events. When available, in-situ soil-moisture measurements can be integrated to refine the balance and validate model outputs.

Based on the evolution of soil-water depletion relative to predefined thresholds, IRRIFRAME provides operational irrigation advice, indicating both the optimal timing and the recommended depth of the next irrigation event. Outputs are delivered in tabular form and can be aggregated at daily, weekly, or seasonal scale to support planning and reporting.

Within this workflow, IRRIFRAME is used as a field-scale decision tool to quantify nursery water requirements and assess how improved infiltration and soil water storage, for example associated with Nature-Based Solutions such as Controlled Infiltration Strips, can reduce irrigation demand without altering crop water needs.

| **Data type**                                                                                                                            | **Source**                                                                                                                                                                       | **Role in workflow**                                                                                                                                                                                                  | **Open / EU alternative**                                                                                                                               |
| ---------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Soil analyses](https://data.arcadia-adaptation.eu/dataset/maps-of-chemical-physical-properties-weaving-of-regional-soils-layer-0-30-cm) | <p>Nursery lab tests (2024 season)<br>At regional scale (<a href="https://datacatalog.regione.emilia-romagna.it/catalogCTA/dataset/r_emiro_2023-08-02t140310">open repo</a>)</p> | Main soil properties like field capacity, wilting point, and soil parameters for the soil–plant water balance                                                                                                         | European Soil Database & soil properties ( [open. Raster-vector](https://esdac.jrc.ec.europa.eu/resource-type/european-soil-database-soil-properties))  |
| Soil-moisture [readings](https://data.arcadia-adaptation.eu/dataset/soil-moisture-readings)                                              | On-site sensors                                                                                                                                                                  | Trigger thresholds and validation of advice                                                                                                                                                                           | [Soil moisture gridded data from 1978 to present](https://cds.climate.copernicus.eu/datasets/satellite-soil-moisture?tab=overview) (coarse 0.25°X0.25°) |
| [Nursery plants Kc and crop info](https://data.arcadia-adaptation.eu/dataset/nursery-plants-kc-and-crop-info)                            | Nursery records (species, stage)                                                                                                                                                 | Compute ETc from ETo×Kc; scheduling by stage                                                                                                                                                                          | [FAO-56 Kc tables;](https://www.fao.org/4/x0490e/x0490e0b.htm) [Chapagain and Hoekstra (2004)](https://ayhoekstra.nl/pubs/Report16Vol2.pdf).            |
| [Daily Meteorology Data](https://data.arcadia-adaptation.eu/dataset/daily-meteorology-data)                                              | ARPAE [DEXT3R](https://simc.arpae.it/dext3r/) station series                                                                                                                     | <p>Drives ETo/ETc and advice.<br>(ETo may be computed with the <a href="https://www.fao.org/4/x0490e/x0490e08.htm">Hargreaves equation</a>) if precipitation and air temperature series are the only for the site</p> | [ERA5-Land hourly data from 1950 to present](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-land?tab=overview)                              |
| Irrigation cycles logs                                                                                                                   | Nursery records of past events                                                                                                                                                   | Compare applied vs recommended; fine-tune scheduling                                                                                                                                                                  | —                                                                                                                                                       |

_Table 5 – used data, an alternative dataset to replicate the assessment outside the study area, when available_

| **Soil property**          | **Unit** | **Value** |
| -------------------------- | -------- | --------- |
| Sand content (upper layer) | %        | 36.2      |
| Clay content (upper layer) | %        | 16.6      |

_Table 6 - Texture composition of the upper soil layer at the nursery site used as input for the IRRIFRAME model._

| **Parameter**                 | **Unit** | **Value**                      |
| ----------------------------- | -------- | ------------------------------ |
| Irrigation system type        | –        | Generic drip irrigation system |
| Emitter spacing along the row | m        | 0.5                            |
| Row spacing                   | m        | 3.0                            |
| Single emitter discharge      | L h⁻¹    | 2.0                            |

_Table 7 - Irrigation system characteristics used as input for the IRRIFRAME model._

**Climate change effects**

_Bias-corrected climate-projection datasets may be incorporated, with particular focus on hydrogeological modelling._

_For example_ [_Copernicus Temperature and precipitation climate impact indicators from 1970 to 2100 derived from European climate projections_](https://cds.climate.copernicus.eu/datasets/sis-hydrology-meteorology-derived-projections?tab=overview)_;_ [_Climate and energy indicators for Europe from 2005 to 2100 derived from climate projections_](https://cds.climate.copernicus.eu/datasets/sis-energy-derived-projections)_._

At local scale, we use an irrigation decision tool to compute **ETc** and the **irrigation advice** (“when” and “how much”) from site soils, nursery-plant Kc, daily meteorology, and irrigation logs. Primary option is IRRIFRAME; AquaCrop is the open alternative. Outputs are tabular:

| **Tool**                                                         | **Type**                                                                                                                                           | **Role in this workflow**                                                                                                                                                                                                                                                      |
| ---------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [**IRRIFRAME**](https://www.consorziocer.it/irrinet/) (ANBI/CER) | <p>Proprietary <a href="https://www.irriframe.it/irriframe/Content/IrriFrame_Documentation_english_version.pdf">Cloud DSS</a><br>Working in ER</p> | Produces nursery-plant water requirement and operational **irrigation advice** from soil analyses, optional soil-moisture readings, Kc, local daily ETo/meteorology, and applied-irrigation logs; returns next irrigation date and event depth for scheduling and water-saving |
| [**AquaCrop**](https://www.fao.org/aquacrop/en/) (FAO)           | [Open alternative](https://openknowledge.fao.org/server/api/core/bitstreams/ccfd6f4c-2900-4fb2-9a91-e0a93b1cbbda/content)                          | Open alternative when IRRIFRAME is unavailable; runs the soil–crop–climate water balance to estimate **ETc** and event depths, enabling comparable irrigation scheduling at nursery scale.                                                                                     |

_Table 8 – used tools and role in the workflow, all tools are free to use._

#### Methodology

##### Step 1 - Data acquisition and preparation

Assemble local inputs as clean, time-consistent series and tables: current-season soil analyses, soil-moisture observations, nursery-plant Kc by growth stage, daily ETo/precipitation/air temperature, and irrigation logs. Keep phenology calendars and Kc tables aligned with species and stages; the model will account for soil-water stress in the irrigation advice.

Ensure soil parameters (field capacity, wilting point, texture) are available to drive the soil–plant balance and use the irrigation log to check “when” and “how much” against the model thresholds for event depth.

The following diagram (from the IRRINET English manual) schematises the soil–plant–atmosphere water-balance fluxes.

**Note: tool specific formatting**

_Use of alternative tools such as AquaCrop requires strict adherence to its input formats: the project file must reference climate files (e.g. ETo, temperature, rain) plus calendar, crop, irrigation/field management, soil profile, groundwater, initial/off-season and field-data files; consult the AquaCrop manual and match its file structures before any run._

![](../../.gitbook/assets/er-lab3-controlled-infiltration-strips_image11.png)

_Figure 11 – fluxes of input-output in the water balance model implemented in IRRIFRAME, aimed at crop irrigation management at a field scale, courtesy of_ [_CER_](https://www.irriframe.it/irriframe/Content/IrriFrame_Documentation_english_version.pdf)

##### Step 2 - Model setup and run.

The model advances a daily soil–plant water balance: it reads **ETo**, **precipitation**, **air temperature**, and nursery-plant **Kc**; computes **ETc = Kc × ETo**; updates soil water storage (inputs, evapotranspiration, percolation); and checks depletion against operational thresholds. When thresholds are exceeded, it outputs an **irrigation advice** (next date and event depth) in tabular form. Inputs are site/season, daily meteorology, soil parameters, Kc by growth stage, and optional soil-moisture observations; exact formats and thresholds follow the official documentation.

Open alternative: **AquaCrop** applies the same balance and provides daily ET, **Kc (Tr)**, and **net irrigation requirement (Inet)** from which ETc and event depth can be derived.

![](../../.gitbook/assets/er-lab3-controlled-infiltration-strips_image12.png)

_Figure 12 - Source: Van Gaelen, H. (2012). The effect of field management on yield and water productivity \[Master’s thesis, Katholieke Universiteit Leuven]. ResearchGate. https://www.researchgate.net/publication/262952745\_The\_effect\_of\_field\_management\_on\_yield\_and\_water\_productivity_

##### Step 3 - Analysis and interpretation

Use the graphical outputs to derive two decision variables: ETc (crop water need) and the irrigation advice (next date and event depth).

![](../../.gitbook/assets/er-lab3-controlled-infiltration-strips_image13.png)

_Figure 13 - graphical outputs example of two decision variables: ETc (crop water need) and the irrigation advice (next date and event depth)._

You may then use a standard spreadsheet tool to make informing plots like plot daily ETc with precipitation and temperature, then overlay advised vs applied events from the nursery log to quantify compliance, stress days, and potential savings.

Outputs remain tables (CSV p similar database ready) rather than maps; and essentially provide data regarding the water requirements of the crops, indicating how much water will need to be allocated for irrigation in the nursery.

Users may aggregate to weekly or seasonal totals to size demand and optimize cycles. These analyses inform operational scheduling at the nursery and support resource-allocation and adaptation planning where water is limited.

##### Step 4 - DSS implementation

Set up a **scenario run** that mimics the hydrologic effect of Controlled Infiltration Strips at plot scale without changing crop demand logic.

Keep site, season, meteorology, and Kc identical to the baseline. Represent the CIS as an **infiltration-enhancing configuration** of the plot: increase rain storage and infiltration at the soil surface and reduce direct runoff so that a larger share of rainfall becomes **effective rainfall** in the soil balance.

In IRRIFRAME this follows the scheme where the soil surface layer governs **infiltration rate, runoff, and effective rainfall** within the field water-balance; you then let the advisory algorithm recompute the **next irrigation date and event depth** from the soil-water thresholds.

With **AquaCrop**, you may build an analogous scenario by adjusting the field/soil settings that control surface storage and runoff so more water **infiltrates** and less is lost as **RO**; the daily balance explicitly tracks **Surf**, **Infilt**, and **RO**, and program parameters allow runoff control via CN logic. Request daily outputs and compare **Inet/ET** and irrigation events between baseline and CIS scenario.

Analyze as in Step 3 but per scenario: fewer or smaller advised events indicate CIS benefit; unchanged Kc keeps plant demand constant, so differences arise from enhanced **effective rainfall** and soil storage, not from crop changes. Document the delta in seasonal irrigation requirement and event count for reporting.

#### Bonus section: small tutorial dataset

In this [zip archive](https://drive.google.com/file/d/1Dy1QbhwlS9UlOBhv1eHfDS--CK133uvf/view?usp=sharing) , users can find the input data required to reproduce the **Innovation Lab 3** SWAT+ tutorial case study (via **QSWAT+**). Keep the **filenames unchanged**, otherwise the project may not find rasters and climate inputs correctly.

The dataset includes:

* **Geospatial rasters** for model setup: **DTM/DEM**, **soil properties**, and **land use** (e.g. uso\_suolo\_32632.tif, UTM 32N / EPSG:32632).
* **Weather station definition files** (pcp.txt, tmp.txt, wind.txt) containing station ID, name, coordinates and elevation, to be paired with the corresponding daily time series used by SWAT+.

**Disclaimer:**

The tutorial dataset is based on public/open data.

### Notes

1. **ETc (crop evapotranspiration):** water use of the crop under standard conditions. Units: mm d⁻¹ or mm per period. Computation: **ETc = Kc × ETo**; with water-stress adjustment the actual ET is **ETa = Kc × Ks × ETo**. Used to size irrigation depth once effective rainfall and soil storage are considered.
