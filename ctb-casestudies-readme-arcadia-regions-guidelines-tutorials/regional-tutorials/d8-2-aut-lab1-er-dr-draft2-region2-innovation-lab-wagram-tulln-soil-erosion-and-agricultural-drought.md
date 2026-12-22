# Lower Austria - Lab 1 Wagram

### Region 2 - Innovation Lab Wagram-Tulln: Soil Erosion and Agricultural Drought

### Introduction and Objectives of the Climate Risk Assessment

#### Regional context.

[Lower Austria](https://en.wikipedia.org/wiki/Lower_Austria) is a predominantly rural, arable landscape where agriculture is the primary exposure unit for climate risk analysis. The regional Climate Risk Assessment (CRA) focuses on **agricultural areas and evaluates risks at municipal and state scales.**

Innovation Lab 1 addresses water-related extremes—intense precipitation and drought—framed as **“too little and too much water.”** **Nature-based Solutions (NbS)** such as [multifunctional hedgerows](https://resist-project.eu/story/nature-based-solutions-in-rural-areas-hedgerows-and-traditional-bocages/) are considered to reduce **water-induced soil erosion and drought impacts** in crop areas.

![](../../.gitbook/assets/lower-austria-lab1-wagram-tulln_image1.jpg)

Figure 1 - Physical map of Lower Austria. Source: https://maps-austria.com/lower-austria-map

Under **future climate conditions**, both hazards are expected to intensify. The CRA therefore couples climate projections with exposure and vulnerability in farmland to quantify changing erosion and drought risks.

![](../../.gitbook/assets/lower-austria-lab1-wagram-tulln_image2.jpg)

Figure 2 – example of an existing multi-purpose hedges in the Wagram region of Lower Austria. Picture by V. Schalk.

The assessment is co-developed with regional partners to support evidence-based adaptation, informing state-level strategy and coordination of local measures and land-use planning.

#### Scope of the tutorial.

This tutorial sets out a replicable Climate Risk Assessment for Lower Austria’s Innovation Lab 1, written to be followed by practitioners who need to reproduce the work in other regions. It explains how to **evaluate risk for two agricultural hazards—water-induced soil erosion and agricultural drought**—and how to test multifunctional hedgerows as an adaptation option under the overarching theme of “too little and too much water.”

The assessment targets **arable land and is designed to inform decisions at both state and municipal levels** by linking spatial risk with adaptation potential, so that stakeholders can prioritize where and how to implement measures. Co-development with regional partners ensures that the workflow supports real planning needs and coordination of local actions.

**Transferability is explicit:** users may replace European inputs with national or local datasets, adjust parameters, and adapt visualizations without altering the core logic of the workflow. The expected outcome is a **portable methodology** that connects risk assessment to targeted adaptation planning.

The tutorial also states the main boundaries of the approach. **Uncertainty in regional climate** projections and variability in **hedgerow performance** across soils, topographies, and practices limit precision; **prolonged drought followed by intense rainfall may exceed NbS capacity**, so results should feed an adaptive planning process.

![](../../.gitbook/assets/lower-austria-lab1-wagram-tulln_image3.jpg)

Figure 3 -1 year-old multi-use hedge in Absdorf (Wagram). The hedge will be extended to create a habitat network during Lab 1. Picture by K. Deim (ABB).

**Disclaimer**

_This tutorial is intended as a general workflow example for Innovation Lab 1 and does not replace software-specific documentation (e.g., GIS, hydrological or crop/soil erosion modelling tools user/technical manuals). Users should already be familiar with the relevant geospatial data formats, data pre-processing techniques, and modelling concepts applicable to extreme precipitation, soil erosion, and agricultural drought, as well as with the specific input/output requirements and run functionalities of the modelling software before attempting to replicate this workflow._

#### CRA objectives.

The Lower Austria CRA aims to:

* Characterize **current and future** hazard conditions for **water-induced soil erosion and agricultural drought** in arable land using EURO-CORDEX and ÖKS15 projections together with national topographic and exposure datasets.
* Quantify **spatial risk and identify hotspots at municipal and state levels** to support evidence-based adaptation and coordination of local measures.
* Evaluate the effectiveness of **multifunctional hedgerows** as a Nature-based Solution to reduce erosion and drought impacts (and wind erosion where relevant) and indicate where they deliver the highest benefits.
* Provide a **transferable methodology** that links risk assessment with targeted adaptation planning and can be replicated by substituting datasets and adjusting parameters.
* **Inform adaptive planning under uncertainty** through a co-developed process that combines spatial risk with adaptation potential.

#### Intended users.

The Climate Risk Assessment developed in Innovation Lab 1 is designed to support both **broad-scale strategic planning at the state level** and the **coordination of local adaptation measures** in rural, arable regions of Lower Austria. It addresses stakeholders from **science and administration** who are directly involved in **land-use planning and climate adaptation**, and it is co-developed together with partners from the pilot region.

By combining spatial risk assessment with adaptation potential, the CRA is intended to inform **decision-making processes and help authorities and practitioners** prioritize actions and align them with long-term climate resilience goals.

### Hazard – Soil erosion.

#### Description and context

The assessment of soil erosion in Innovation Lab 1 focuses on **water-induced processes affecting arable land** in Lower Austria. The CRA applies the Revised Universal Soil Loss Equation (RUSLE) to estimate average annual soil loss and to evaluate how erosion risks may evolve under changing climate conditions. The approach builds on an Austria-wide erosion risk study ([Schmaltz et al., 2023](https://www.sciencedirect.com/science/article/pii/S0167880923002499)) and refines it for the regional scale by incorporating **updated climate projections and local exposure patterns**.

Future scenarios are produced by coupling the RUSLE framework with EURO-CORDEX precipitation and temperature projections under different Representative Concentration Pathways (RCPs). The resulting analysis provides a **spatially explicit view of soil erosion risks**, serving as a basis for testing adaptation measures such as multifunctional hedgerows and for informing land-use planning in agricultural landscapes.

| **Dimension**           | **Indicator(s)**                                               | **Unit**                   | **Purpose**                                                                            |
| ----------------------- | -------------------------------------------------------------- | -------------------------- | -------------------------------------------------------------------------------------- |
| Soil loss               | Average annual soil erosion from cropland estimated with RUSLE | t/ha/yr                    | Quantify baseline and future erosion risk                                              |
| Rainfall erosivity      | R-Factor from climate projections and station data             | MJ mm ha-1 h-1 yr-1        | Represent intensity of precipitation as driver of erosion, may change in CC conditions |
| Topography              | LS-Factor (slope length and steepness)                         | dimensionless              | Capture terrain influence on erosion susceptibility, used to simulate Nbs effect       |
| Land cover & management | C-Factor reflecting crops, practices, and NbS (hedgerows)      | dimensionless              | Assess effect of land use and measures on erosion rates, used to simulate Nbs effect   |
| Exposure                | Extent of arable land at municipal and state level             | hectares                   | Define spatial units where erosion risk is calculated                                  |
| Vulnerability           | Socio-economic farming characteristics                         | index (municipality level) | Integrate social dimension into erosion risk assessment                                |

Table 1– key indicators tracked-Erosion Hazard

#### Data sources and tools

The soil erosion workflow in Innovation Lab 1 builds on the Austrian national erosion **risk assessment described by** [**Schmaltz et al. (2023)**](https://www.sciencedirect.com/science/article/pii/S0167880923002499), adapting it to the regional scale of Lower Austria.

The approach combines **high-resolution national datasets with climate projections** to parameterize the RUSLE model. Hazard drivers such as rainfall erosivity, soil erodibility, topography, and land management are derived from Austrian sources including **ÖKS15 climate scenarios, the 10 m DEM, INVEKOS crop parcel data, and national soil maps**. These are complemented by socio-economic data (Farm Structure Survey) to integrate exposure and vulnerability.

To ensure that the workflow can be replicated in other regions, European open datasets provide equivalent substitutes: Copernicus DEM for topography, the Copernicus Climate Data Store for climate projections and impact indicators, and ESDAC for soil parameters. This dual setup—national where available, European where needed—guarantees both local accuracy and transferability.

| **Data type**                                                                                                                                     | **Source**                                                                                                                                                   | **Role in workflow**                                                                                | **Open/EU alternative**                                                                                                                                                                                                                                                                                                                                                                                               |
| ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Climate Projections - Wagram](https://data.arcadia-adaptation.eu/dataset/climate-projections-wagram)                                             | [ÖKS15](https://data.hub.geosphere.at/group/oks15) (Austrian scenarios, 1 km),                                                                               | Input for rainfall erosivity (R-factor), baseline and future scenarios                              | Copernicus [EURO-CORDEX](https://cds.climate.copernicus.eu/datasets/projections-cordex-domains-single-levels?tab=overview) (12.5 km /0.11°)                                                                                                                                                                                                                                                                           |
| [Meteorological Observations - Wagram](https://data.arcadia-adaptation.eu/dataset/meteorological-observations-wagram)                             | [Austrian weather station network](https://data.hub.geosphere.at/group/stationsdaten)                                                                        | Calibration and validation of rainfall erosivity                                                    | ERA5-Land post-processed daily statistics from 1950 to present ( [open, raster](https://cds.climate.copernicus.eu/datasets/derived-era5-land-daily-statistics?tab=overview)) Daily gridded observational dataset for precipitation, temperature, E-OBS [(open , gridded )](https://surfobs.climate.copernicus.eu/dataaccess/access_eobs.php),                                                                         |
| [Digital Terrain Model - Austria](https://data.arcadia-adaptation.eu/dataset/digital-terrain-model-austria)                                       | [National DEM Austria](https://www.data.gv.at/datasets/d88a1246-9684-480b-a480-ff63286b35b7?locale=en) (10 m)                                                | Derivation of LS-factor (slope, flow accumulation)                                                  | Copernicus DEM - Global and European Digital Elevation Model [(open – raster 30m, 10m for selected users)](https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/collections-description/COP-DEM)                                                                                                                                                                            |
| [Land Cover - Wagram](https://data.arcadia-adaptation.eu/dataset/land-cover-wagram)                                                               | [INVEKOS](https://geoportal.inspire.gv.at/metadatensuche/inspire/ger/catalog.search#/metadata/c5d236f0-6db3-42ec-8d7f-8cc87e179dae) parcel dataset           | Agricultural fields and crop information Input for C-factor and definition of arable exposure units | [CORINE Land Cover 2018 (vector/raster 100 m), Europe, 6-yearly](https://land.copernicus.eu/en/products/corine-land-cover/clc2018)                                                                                                                                                                                                                                                                                    |
| [Soil Properties - Wagram](https://data.arcadia-adaptation.eu/dataset/soil-properties-wagram)                                                     | [Austrian national soil maps](https://geometadatensuche.inspire.gv.at/metadatensuche/inspire/ita/catalog.search#/search?any=soil)                            | Input for K-factor (soil erodibility)                                                               | ESDAC datasets (500 m [K](https://esdac.jrc.ec.europa.eu/content/soil-erodibility-k-factor-high-resolution-dataset-europe)-[R](https://esdac.jrc.ec.europa.eu/content/rainfall-erosivity-european-union-and-switzerland) factor, 100 m [C](https://esdac.jrc.ec.europa.eu/content/cover-management-factor-c-factor-eu), and [P](https://esdac.jrc.ec.europa.eu/content/support-practices-factor-p-factor-eu)-factors) |
| [Agricultural Structure and Socioeconomics - Wagram](https://data.arcadia-adaptation.eu/dataset/agricultural-structure-and-socioeconomics-wagram) | Austrian [Farm Structure Survey](https://www.statistik.at/en/statistics/agriculture-and-forestry/structure-of-holdings/general-data-of-farms/holdings/farms) | Vulnerability indicators (farm structure, income dependency, demographics) at municipal level       | [Eurostat Geospatial data from agricultural census](https://ec.europa.eu/eurostat/web/experimental-statistics/geospatial-data-agricultural-census)                                                                                                                                                                                                                                                                    |

Table 2– used data, an alternative dataset to replicate the assessment outside the study area, when available

**Climate change effects**

_The rainfall erosivity factor (R) is available from_ [_ESDAC_](https://esdac.jrc.ec.europa.eu/content/rainfall-erosivity-european-union-and-switzerland) _as a baseline dataset for the EU and Switzerland, derived from high-resolution pluviography data and interpolated to a 500 m grid (Panagos et al., 2015). In addition to the baseline, ESDAC also provides future projections of R under climate change, calculated from bias-corrected regional climate model outputs (EURO-CORDEX). These projections indicate a general increase in rainfall erosivity towards 2050, especially in central and northern Europe, reflecting the expected intensification of extreme precipitation. Users can therefore choose between present-day R for baseline assessments and climate-adjusted R layers for scenario analyses in RUSLE applications._

![](../../.gitbook/assets/lower-austria-lab1-wagram-tulln_image4.jpg)

Figure 4 - Example layer showing reference parcels and digitized landscape elements defined by Agrarmarkt Austria under the EU Horizontal CAP Regulation, annually updated, enabling precise linkage of soil erosion modelling results with field-scale agricultural units.

![](../../.gitbook/assets/lower-austria-lab1-wagram-tulln_image5.png)

Figure 5 - For large-scale assessments, vulnerability proxies are available from Eurostat’s experimental geospatial agricultural census datasets (multi-resolution grids, 1–80 km), providing spatially harmonised indicators on farm number, cultivated areas, farmer demographics (age, gender), livestock, labour, and production methods. While coarser in scale, these can serve as vulnerability layers when regional data are unavailable.

The soil erosion workflow is implemented using a **RUSLE-based modelling approach**, adapted to the regional scale of Lower Austria. The model itself is not a standalone application but is coded and executed within a spatial analysis environment. **RUSLE is essentially a multiplicative model: once all factor layers (R, K, LS, C,** **P) are prepared,** the application reduces to a raster-based calculation in GIS, as will be detailed later in the methodological section.

To handle geospatial data, preprocess inputs, and visualize outputs, a **GIS platform such as QGIS** is used. This provides the necessary functionality to manage raster and vector datasets, derive topographic parameters from the DEM, and integrate climate and land-use data.

The combination of RUSLE calculations with GIS processing ensures that erosion risk can be **mapped consistently** across agricultural areas and aggregated at municipal and state levels for decision support.

| **Tool**                                                                                                                                                                                                                                                  | **Type**               | **Role**                                                                                                                                                                                           |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [RUSLE](https://www.ars.usda.gov/southeast-area/oxford-ms/national-sedimentation-laboratory/watershed-physical-processes-research/docs/revised-universal-soil-loss-equation-rusle-welcome-to-rusle-1-and-rusle-2/) (Revised Universal Soil Loss Equation) | Open / empirical model | Core model to estimate average annual soil loss under current and future climate scenarios. (see note)                                                                                             |
| [QGIS](https://qgis.org/)                                                                                                                                                                                                                                 | Open-source GIS        | Data preprocessing, derivation of LS-factor (directly through SAGA GIS tools), conversion of land use and soil/parcel data into necessary RUSLE factors mapping and visualization of erosion risk. |

Table 3 – used tools and role in the Erosion Hazard workflow, all tools are free to use.

**Note on deriving R K, C and P factors.**

_The calculation of soil erodibility (K), cover/management (C) and support practices (P) requires **reclassification of local datasets** (soil maps, crop parcels, or land management layers) using standard **lookup tables**. In the Austrian case, this could be done following the methodology of_ [_**Schmaltz et al. (2023)**_](https://www.sciencedirect.com/science/article/pii/S0167880923002499)_, where K is assigned to soil units, and C and P are linked to INVEKOS crop and management information._

_For replication in regions where only European data are available, **users may apply the pre-computed ESDAC layers (R, K at 500 m; C, P at 100 m)**. However, these products are relatively coarse. To increase accuracy, user may invest time in deriving_ [_R_](https://www.sciencedirect.com/science/article/pii/S004896971500011X) [_K_](https://www.sciencedirect.com/science/article/pii/S0048969714001727)_,_ [_C_](https://www.sciencedirect.com/science/article/pii/S0264837715001611) _and_ [_P_](https://www.sciencedirect.com/science/article/pii/S1462901115000611) _from more detailed meteorological , spoil or parcel datasets when available, using the lookup values provided in in the ref. article from the European Soil Data Centre._

#### Methodology

##### Step 1 - Data acquisition and preparation

The first step of the workflow is the collection and preprocessing of all input datasets required to parameterize the RUSLE model. **When local and national datasets are available, each factor must be recalculated specifically for the study area.**

* Topography (LS-factor): **directly derived from the DEM** using the LS-factor function of SAGA GIS within QGIS. This ensures a spatially explicit representation of slope length and steepness adapted to local terrain conditions.
* Rainfall erosivity (R-factor), soil erodibility (K-factor), cover-management (C-factor), and support practice (P-factor): require **reclassification of local data sources.** Values are assigned using lookup tables based on soil maps, parcel and crop information, and national climate data, as described in the previous section.

![](../../.gitbook/assets/lower-austria-lab1-wagram-tulln_image6.png)

Figure 6 – Schematic workflow of the soil erosion modeling

Preprocessing: includes harmonizing coordinate systems, resampling datasets to a common resolution, and rasterizing vector inputs such as field parcels or management practices.

As an alternative, where local data are not available, users may rely on the precomputed ESDAC products (R at 500 m, K/C/P at 100 m). These datasets are coarser in resolution but provide a consistent and harmonised European baseline for exploratory assessments and large-scale applications, as illustrated in the example maps provided below.

![](../../.gitbook/assets/lower-austria-lab1-wagram-tulln_image7.png)

Figure 7 – example of 10 m Lidar derived DTM from Austrian geoportal(left) and corresponding Ls factor derived in Qgis (right)

![](../../.gitbook/assets/lower-austria-lab1-wagram-tulln_image8.png)

Figure 8– examples of Rainfall Erosivity R \[MJ mm ha-1 h-1 yr-1] (left) and Soil Erodibility (K- Factor, right) from ESDAC databases.

##### Step 2 - Model setup and run.

The modelling step corresponds to the direct application of the RUSLE formula, i.e. the **multiplication of all prepared factor layers** via basic _raster calculator_ (_map algebra_) in GIS:

E=R×K×LS×C×P

where E is the estimated average annual soil loss (“Erosion”) in **t ha⁻¹ yr⁻¹**, see also ( (Note 1) )

Each factor layer (R, K, LS, C, P) had been previously (Step 2) derived or reclassified from local datasets, harmonised to the same projection and resolution.

In this case study, the P-factor was not explicitly considered (P = 1).

The resulting erosion map provides the **annual mean soil loss rate**, which represents the standard output unit for RUSLE applications.

For methodological details and reference values of the factors, users could also consult the following key sources:

* [**R-factor**](https://www.sciencedirect.com/science/article/pii/S004896971500011X) **(rainfall erosivity):** Panagos et al., 2015 (_Science of the Total Environment_) – ESDAC dataset for Europe.
* [**K-factor**](https://www.sciencedirect.com/science/article/pii/S0048969714001727) **(soil erodibility):** Panagos et al., 2014 (_Geoderma_) – European soil erodibility map.
* **LS-factor (topography):** [SAGA-GIS Tool Library](https://saga-gis.sourceforge.io/saga_tool_doc/8.1.1/ta_hydrology_25.html)
* [_C_](https://www.sciencedirect.com/science/article/pii/S0264837715001611)**- and** [_P_](https://www.sciencedirect.com/science/article/pii/S1462901115000611)**-factors (cover and practices):** Panagos et al., 2015 (_Environmental Modelling & Software_) – European C and P factor datasets.

For simplicity, the soil erosion map (E \[t ha⁻¹ yr⁻¹]) presented below (Figure 9) is derived directly from the [**RUSLE2015 soil erosion dataset**](https://esdac.jrc.ec.europa.eu/content/soil-erosion-water-rusle2015/) published by ESDAC, following the above described methodology

##### Step 3 - Analysis and interpretation

The erosion hazard map derived from the RUSLE model provides the core spatial output, but its value lies in how the results are analysed and interpreted. In Innovation Lab 1, this step focuses on transforming raw model outputs into information that can support planning and decision-making.

First, the raster of mean annual soil loss (_t ha⁻¹ yr⁻¹_) can be **aggregated from small to larger territorial unit ( e.g. municipal and state boundaries** (as in the example of Figure 9), allowing direct comparison across relevant administrative units and integration into existing planning frameworks. This allows local authorities to identify where erosion risk is systematically higher within their jurisdiction.

Second, the analysis highlights **erosion hotspots** by applying thresholds to the raster map and overlaying them with cropland exposure. These hotspots indicate priority areas for targeted interventions, including the implementation of multifunctional hedgerows and other Nature-based Solutions.

Third, **scenario comparisons** are undertaken. Results can be analysed **under different climate projections** (EURO-CORDEX, ÖKS15) to quantify the expected increase in hazard due to climate change.

Finally, the interpretation integrates **socio-economic vulnerability indicators** **at municipal level**, such as farm structure and dependence on agricultural income. This combination of hazard, exposure, and vulnerability highlights areas where physical risk coincides with lower adaptive capacity, providing a risk-oriented basis for prioritisation.

![](../../.gitbook/assets/lower-austria-lab1-wagram-tulln_image9.png)

![](<../../.gitbook/assets/lower-austria-lab1-wagram-tulln_image10 (1).jpg>)

Figure 9– Left: extract from the RUSLE2015 soil erosion dataset (ESDAC), showing estimated average annual soil loss (t ha⁻¹ yr⁻¹) for a selected area in Austria, derived from the harmonised European layers of R, K, LS, C and P factors. Right: overlay of the same erosion map with INVEKOS reference parcels (Agrarmarkt Austria, 2025-1, Table 2), which represent agricultural blocks and digitised landscape elements under the EU CAP regulation. This integration allows soil erosion estimates to be directly linked to field-scale agricultural units. Aggregation example over larger territorial unit is provided in the lower figure.

##### Step 4 - NbS testing.

The testing of Nature-based Solutions (NbS) focuses on the introduction of **multifunctional hedgerows** in arable land as a measure to mitigate soil erosion. Within the RUSLE framework, the presence of hedgerows does not require changes to the hazard drivers (R, K) but can be represented through adjustments of the **LS- and C-factors**.

* **C-factor (cover and management):** hedgerows increase permanent vegetative cover, reduce raindrop impact and promote soil stability ( (Note 2) , (Note 3) ). This effect is simulated by assigning lower C values to cropland areas adjacent to or intersected by hedgerows.
* **LS-factor (slope length and steepness):** the establishment of hedgerows effectively interrupts slope length and alters runoff pathways, reducing the effective contributing area upslope of a pixel. In GIS terms this can be simulated by shortening slope lengths or by recalculating LS with breaks introduced along hedgerow alignments **modifying DTM to count for new morphology induced by NBS before reprocessing.**

In our case we implemented hedge rows by modifying the LS-factor, C-factor stayed untouched.

The workflow in steps 2 and 3 shall then be repeated with adjusted LS and C values representing hedgerow implementation. The comparison of “with” and “without NbS” maps quantify the potential reduction of annual soil loss, highlighting those hotspots where hedgerows deliver the highest benefit.

**Integration of hedges as a nature-based solution for erosion mitigation in the RUSLE model (LS-factor)**

The objective of this workflow was to represent hedgerows as a nature-based solution within the RUSLE framework by explicitly modifying the slope length (L) factor through terrain- and flow-based analysis. The approach combines terrain analysis, rule-based hedge placement, and hydrological enforcement to quantify how hedges disrupt downslope runoff connectivity.

First, a 10 m resolution digital elevation model (DEM) was hydrologically conditioned by filling depressions to ensure continuous flow paths. Specific contributing area (SCA) was used as a proxy for the RUSLE L-factor, which was used to prioritise placement of hedges based on the upslope contributing area (L-factor), thus ensuring that hedges are preferentially placed where erosion risk is highest.

Potential hedge locations were generated from contour lines extracted from the DEM, constrained to agriculturally relevant areas (intersecting with arable paddocks), elevation limits (<600 m), and slopes exceeding a defined threshold (>4°). Contour segments were split into individual line features. Additional filtering enforced minimum hedge length (500 m) and spatial thinning rules to avoid unrealistically dense hedge networks. Two scenarios were produced by varying slope (4°, 5°), L-factor (>40, >100), and spacing thresholds (100 m, 150 m).

To account for the hydrological effect of hedges, selected hedge lines were rasterised and “burned” into the DEM as elevated linear barriers. This modified DEM was subsequently filled again to remove artefacts and used to recompute flow accumulation and SCA. The resulting hedge-adjusted SCA raster represents a reduced effective slope length downslope of hedges and was directly integrated as an adapted L-factor in RUSLE for the two hedge scenarios.

Overall, the method provides a spatially explicit and process-based representation of hedges as runoff-interrupting features, allowing erosion mitigation effects of hedge scenarios to be quantified consistently within the RUSLE modelling framework.

#### Bonus section: example dataset

The accompanying [data package](https://drive.google.com/file/d/1qzRU6siiZoVRV9LZcSnxWpWEy3xMHUKE/view?usp=sharing) provides a parcel-based GIS example for applying the **RUSLE soil erosion assessment** in northeastern Austria, supporting the four-step workflow described in this tutorial.

**The package includes:**

* **model\_domain.gpkg:** Boundary of the demonstration area (approximately 378 ha).
* **rusle\_input.gpkg:** Agricultural parcels containing the RUSLE input factors (R, K, LS and C), including rainfall erosivity values for the reference period (r\_ref) and the RCP4.5 scenario (r\_rcp45). Crop assignments are illustrative.
* **hedge\_scenario.gpkg:** Hedge geometries representing a Nature-based Solution scenario.

All GeoPackages use the ETRS89 / LAEA Europe coordinate system (EPSG:3035).

**Use in the workflow**

The parcel attributes support **Steps 1–3**, from the preparation of RUSLE factors to the calculation and spatial comparison of soil erosion under reference and future climate conditions.

The hedge geometries provide spatial inputs for **Step 4**, which describes how hedgerows can be represented in the erosion assessment as an adaptation measure.

The accompanying **README\_rusle\_data.md** describes the supplied files, coordinate reference system and main attributes, providing a reference for using the example data in GIS.

### Hazard – Agricultural drought.

#### Description and context

The second hazard assessed in Innovation Lab 1 is **agricultural drought**, understood here as the insufficient availability of soil water to sustain crop growth during the vegetation period. In the context of Lower Austria, drought has become an increasingly relevant climate risk alongside water-induced soil erosion. While the region is traditionally well supplied with rainfall, recent summers have shown more frequent dry spells and heat periods, affecting yields and farm income.

Within the CRA, drought is approached through an **indicator-based method** that combines climate variables (precipitation and temperature) with soil and land use characteristics to estimate water deficit conditions in cropland. Climate change scenarios (EURO-CORDEX, ÖKS15) are used to explore how frequency and severity of droughts may evolve under future conditions.

The objective is to provide **spatially explicit drought hazard maps**, comparable with the erosion analysis, and to identify where agricultural areas are most exposed to prolonged soil moisture deficits. These results allow stakeholders to evaluate the relative importance of “too little water” in comparison to “too much water” and to consider adaptation options at both municipal and regional planning levels.

| **Dimension** | **Indicator(s)**                                                               | **Unit**             | **Purpose**                                                                     |
| ------------- | ------------------------------------------------------------------------------ | -------------------- | ------------------------------------------------------------------------------- |
| Hazard        | Potential crop yield loss in rainfed conditions (derived from ETₐ / ETₙ ratio) | % yield loss         | Quantify drought stress on crops under baseline and future climate              |
| Vulnerability | Share of irrigated fields per municipality                                     | % of irrigate fields | Identify highly vulnerable field area due to a lack of irrigation possibilities |

Table 4 – key indicators tracked-Agricultural Drought Hazard

#### Data sources

The assessment of agricultural drought in Innovation Lab 1 is explicitly based on the [**CLIMAAX Risk Workflow for agricultural systems**](https://handbook.climaax.eu/notebooks/workflows/DROUGHTS/02_agriculture_drought/AGRICULTURE_Risk_workflow_description.html). By design this CRA methodology follows an **indicator-based approach** that combines climate drivers, soil water holding capacity, crop exposure, and vulnerability information to derive **potential yield losses under rainfed conditions**.

In this section we therefore focus only on the **datasets required to apply the workflow**, both at Austrian and European scale. The full methodological description is not repeated here but is entirely referred to the official [**CLIMAAX Risk Workflow for agricultural systems**](https://handbook.climaax.eu/notebooks/workflows/DROUGHTS/02_agriculture_drought/AGRICULTURE_Risk_workflow_description.html).

For the regional application in Lower Austria, the CRA uses **ÖKS15 climate scenarios** (1 km), **EURO-CORDEX simulations** (12.5 km), and national meteorological observations as the basis for calculating reference evapotranspiration (ET₀) and effective evapotranspiration (ETₐ).

Soil water holding capacity is derived from **national soil maps**, while exposure is defined through the **INVEKOS parcel dataset** with crop-specific attributes.

**National agricultural statistics** provide information on crop production and economic value, while irrigation distribution and socio-economic data from the **Farm Structure Survey** represent the main vulnerability layers.

Elevation and climate zoning are also included to reflect topographic and thermal conditions influencing crop growth.

To ensure replicability outside Austria, equivalent **European open datasets** can be used, such as **Copernicus CDS** (precipitation, temperature, evapotranspiration indices), **ESDAC** (soil hydraulic properties), **MapSPAM/FAO-IIASA GAEZ** (crop maps, yields, irrigation, climate zones), the **Copernicus DEM**, and **Eurostat agricultural census data**. This dual setup allows both accurate local analysis and transferability to other regions.

| **Data type**                                                                                                       | **Source (Austria)**                                                                                                                                         | **Role in workflow**                                             | **Open/EU alternative**                                                                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [Climate Projections - Wagram](https://data.arcadia-adaptation.eu/dataset/climate-projections-wagram)               | [ÖKS15](https://data.hub.geosphere.at/group/oks15) (Austrian scenarios, 1 km),                                                                               | Input for ET₀, ETₙ, ETₐ and drought hazard calculation           | Copernicus [EURO-CORDEX](https://cds.climate.copernicus.eu/datasets/projections-cordex-domains-single-levels?tab=overview) (12.5 km /0.11°)                                                                                                |
| [Digital Terrain Model - Austria](https://data.arcadia-adaptation.eu/dataset/digital-terrain-model-austria)         | [National DEM Austria](https://www.data.gv.at/datasets/d88a1246-9684-480b-a480-ff63286b35b7?locale=en) (10 m)                                                | Derivation of topographic effects and climate zoning             | Copernicus DEM - Global and European Digital Elevation Model [(open – raster 30m, 10m for selected users)](https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/collections-description/COP-DEM) |
| [Thermal climate zones](https://data.arcadia-adaptation.eu/dataset/thermal-climate-zones-wagram)                    | _Global dataset used_                                                                                                                                        | Crop-specific growing conditions and evapotranspiration          | [FAO-IIASA GAEZ](https://www.gaez.iiasa.ac.at/) climate zones Thermal climate zones of the world ([FGGD](https://data.apps.fao.org/catalog/iso/68790fd0-690c-11db-a5a5-000d939bc5d8))                                                      |
| [Soil available water capacity (AWC)](https://data.arcadia-adaptation.eu/dataset/soil-available-water-capacity-awc) | _Global dataset used_                                                                                                                                        | Soil buffering capacity against drought                          | [Hengl and Gupta (2019)](https://zenodo.org/records/2629149)                                                                                                                                                                               |
| [Crop distribution](https://data.arcadia-adaptation.eu/dataset/crop-distribution-wagram)                            | [INVEKOS](https://geoportal.inspire.gv.at/metadatensuche/inspire/ger/catalog.search#/metadata/c5d236f0-6db3-42ec-8d7f-8cc87e179dae) parcel dataset           | Definition of crop types, derive Crop production map for Austria | [CORINE Land Cover 2018 (vector/raster 100 m), Europe, 6-yearly](https://land.copernicus.eu/en/products/corine-land-cover/clc2018)                                                                                                         |
| [crop-specific information](https://data.arcadia-adaptation.eu/dataset/crop-specific-information)                   | _Global dataset used_                                                                                                                                        | specific parameters needed for the hazard assessment             | [Climaxx Handbook](https://handbook.climaax.eu/notebooks/workflows/DROUGHTS/02_agriculture_drought/crop_table.html)                                                                                                                        |
| [Crop production \[ton](https://data.arcadia-adaptation.eu/dataset/crop-production)]                                | _Global dataset used_                                                                                                                                        |  crop production to calculate exposure (first exposure dataset)  |  [MapSPAM repository](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/SWPENT)                                                                                                                                     |
| [crops aggregated value](https://data.arcadia-adaptation.eu/dataset/crops-aggregated-value)                         | _Global dataset used_                                                                                                                                        | second exposure dataset                                          | FAO-GAEZ [Global Agro-Ecological Zones](https://www.fao.org/gaez/en/)                                                                                                                                                                      |
| [Irrigation availability](https://data.arcadia-adaptation.eu/dataset/irrigation-availability)                       | [Austrian farm structure survey](https://www.statistik.at/en/statistics/agriculture-and-forestry/structure-of-holdings/general-data-of-farms/holdings/farms) | cropland full-irrigation availability to define vulnerability    | GAEZ v5  [Share of irrigated land](https://data.apps.fao.org/catalog/iso/5e11e7c5-9088-4f1a-80df-04ef026bd726)                                                                                                                             |

Table 5 – used data, an alternative dataset to replicate the assessment outside the study area, when available

#### Methodology

##### Step 1 - Data acquisition and preparation

The required input data were mainly obtained directly through the CLIMAAX agricultural drought workflow notebook. These include daily EURO-CORDEX climate data (precipitation, minimum and maximum temperature, relative humidity, wind speed and solar radiation), soil available water capacity, elevation and thermal climate zones.

The study area covers the Wagram region in Lower Austria. However, the entire NUTS 2 region of Lower Austria (AT12) was selected in the CLIMAAX workflow for data acquisition and processing. The climate data were processed while retaining their daily temporal resolution. Soil available water capacity values were checked for invalid negative values, which were set to zero, and converted from values representing a 0–200 cm soil profile to mm per metre of soil depth.

In addition, municipality-level data from the Austrian Agricultural Structure Survey (Agrarstrukturerhebung) were acquired in CSV format. These data provide information on the share of agricultural land that can potentially be irrigated within each municipality. The tabular data were joined with municipality boundary geometries to create a spatial dataset for further analysis.

For the nature-based solution (NbS) scenarios, additional spatial and meteorological datasets were acquired. These include long-term wind direction measurements (1991–2024) from the Langenlebarn and Stockerau meteorological stations, agricultural parcel geometries from the Integrated Administration and Control System (IACS/InVeKoS), and spatial data on existing hedgerows planted by the Agrarbezirksbehörde (ABB). The wind measurements were aggregated by cardinal and intercardinal directions to identify the prevailing wind direction. Agricultural parcels classified as arable land were extracted for subsequent hedge placement modelling. These datasets served as the basis for developing the hedge scenarios and assessing their potential effects on evapotranspiration, as described in Step 4.

##### Step 2 - Model setup

As mentioned above the CLIMAAX agricultural drought workflow served as a basis for this modelling. For the general methodology refer to the CLIMAAX handbook. The workflow was modified so that instead of a periodic daily average of the climatic parameters, daily resolved parameters were used to calculate ET<sub>0</sub>. This should ensure that particularly dry years are not averaged out too much. This results in annual average yield loss values ​​for the studied periods and scenarios (Historical 1971-2000; RCP8.5 2041-2070; RCP4.5 2071-2100; RCP8.5 2071-2100). The yield loss calculation was carried out for eight different crops, which are of great importance in agricultural production in Lower Austria. In total, an ensemble of six EURO-CORDEX models was used for each scenario and period described.

![](../../.gitbook/assets/lower-austria-lab1-wagram-tulln_image11.png)

Figure 10 - Schematic workflow of the drought modeling

##### Step 3 - Analysis and interpretation

The modelling results provide raster data layers representing the spatial distribution of potential crop yield losses. These are compared with the reference period (1971–2000) to generate difference maps showing the spatial distribution, magnitude, and direction of changes in potential yield losses relative to the reference period. Positive values indicate an increase in potential yield losses, while negative values indicate a decrease.

![](../../.gitbook/assets/lower-austria-lab1-wagram-tulln_image12.png)

Figure 11 - Spatial changes in mean potential crop yield losses for eight crops under RCP8.5 (2071–2100) compared to the historical reference period (1971–2000). Differences are expressed in percentage points, with positive values (red) indicating increased yield losses and negative values (blue) indicating decreased yield losses.

![](../../.gitbook/assets/lower-austria-lab1-wagram-tulln_image13.png)

Figure 12 - example boxplot for resulting mean yield loss values per crop across the studied climate scenarios.

##### Step 4 - NbS testing

**Hedge scenarios for wind-effect modelling for agricultural drought.**

_Identifying the prevailing wind direction for optimal hedge placement_

The first step involves determining the prevailing wind direction to place hedges at right angles to this direction. For the case of the Wagram Lab, long-term [annual wind data](https://doi.org/10.60669/6yna-mw14) (1991–2024) from two meteorological stations (Langenlebarn and Stockerau) were analysed. Daily occurrences of wind direction were aggregated by cardinal and intercardinal directions (e.g., N, NE, E) and used to identify the dominant wind direction relevant for hedge effects in the context of agricultural drought. Based on the prevailing wind direction across the two stations (Langenlebarn: southwest, Stockerau: west), the dominant wind direction of 247.5° (WSW) was selected as most relevant for the study area (Figure 13). Hedges with an orientation of SSE-NNW were therefore considered as most optimal to reduce the effect of wind on evapotranspiration in the context of agricultural drought.

![](../../.gitbook/assets/lower-austria-lab1-wagram-tulln_image14.png)

Figure 13 - Occurrences of wind direction (%) based on weather station measurements at Langenlebarn and Stockerau (1991-2024).

_Extraction of wind-perpendicular hedge lines from paddock boundaries_

The second step involves generating hedge geometries directly from agricultural paddock boundaries to represent plausible hedge line scenarios. In this example, the land parcels from the Integrated Administration and Control System (IACS or InVeKoS) are used. Parcels classified as arable land were first converted into boundary line segments. These boundaries were split and merged based on changes in segment orientation (tolerance = 45°) to obtain continuous line segments with generally consistent azimuths. Segment azimuths were then compared against directions perpendicular to the prevailing wind direction (±90°), allowing for a specified angular tolerance (30° or 45° for different scenarios).

From these candidate segments, only those located on the western side of paddocks (i.e. facing the prevailing wind) were retained. Additional filtering was applied to ensure that, for narrow paddocks, only the most representative boundary segment, i.e. the longest, was kept. Finally, hedge candidates were filtered by minimum length (40 m) and spatially thinned using a band-based approach to enforce a minimum spacing between hedges (150 m or 300 m for different scenarios). Within each north–south band, overlapping or closely spaced candidates were resolved by retaining the longer segment. The resulting hedge lines form the spatial input for the four hedge scenarios used in subsequent analyses. The four hedge scenarios are given by defining two angular tolerances for hedge orientation relative to wind direction (±30° and ±45°) with two minimum spacing constraints between hedges (150 m and 300 m).

_Spatial modelling of wind shelter effects of hedges_

The third and final step involves the approximation of hedge effects on evapotranspiration. Change factors for potential evapotranspiration (ET<sub>0</sub>) were derived to represent the sheltering effect of hedgerows on near-surface microclimatic conditions in the lee of the hedge. Following the empirical findings of Orfánus and Eitzinger (2010) – a study also undertaken in Lower Austria, ET<sub>0</sub> was assumed to increase with distance from the hedge, reflecting a gradual reduction in wind protection and shading effects. Observed ET<sub>0</sub> values at different distances (8 m, 20 m, and 80 m) under both low- and high-demand atmospheric conditions were normalised relative to ET<sub>0</sub> at 80 m, which was defined as the reference condition (change factor = 1.0). Across demand regimes (low vs. high), this resulted in relative change factors of approximately 0.4–0.5 close to the hedge and values approaching unity at 80 m distance.

Based for each hedge scenario, as well as the actual hedges planted by the Agrarbezirksbehörde (ABB), a raster-based change factor was calculated to represent wind shelter effects on evapotranspiration in the lee of hedges. For each raster cell (10 m), the shortest distance to the nearest hedge was computed, and cells located downwind of hedges were identified using angular relationships between wind direction and hedge orientation. A linear distance-decay function was applied to a factor of change, with maximum shelter at the hedge (0.5) and a gradual reduction to no effect beyond a defined distance of 80 m. The result is a spatially explicit change-factor raster that can be used to modify evapotranspiration (ET<sub>0</sub>-Layer) in subsequent modelling steps (Figure 14).

![](../../.gitbook/assets/lower-austria-lab1-wagram-tulln_image15.png)

Figure 14 - Example of a hedge scenario with change factors for evapotranspiration in the Wagram Lab.

Given the site specifics of the field measurements undertaken by Orfánus and Eitzinger (2010), this approach assumes an average hedgerow height of 8 m, consistent shelter effects across soil types, a uniform prevailing wind direction, and a maximum effective shelter distance of 80 m despite potential site-specific variability. A key limitation is the implicit assumption that yield responses are primarily driven by soil moisture availability during dry summer conditions. While this assumption is appropriate for drought years, it likely overestimates the positive effects of reduced ET<sub>0</sub> under average climatic conditions, as it does not explicitly account for potential negative effects related to reduced photosynthetically active radiation (PAR) or below-ground competition. Tree and hedge effects are expected to be beneficial under very dry conditions but neutral or negative under normal conditions (Koch et al., 2024; Majaura et al., 2025; Reuse & Langhof, 2025). This limitation is partly mitigated within the CLIMAAX framework, as the relative importance of ET increases under dry conditions, thereby reducing the influence of shelter effects in wetter or average years.

#### Bonus section: example dataset

The accompanying [data package](https://drive.google.com/file/d/1Nf3JgqDbeillkcaTvHDvMHBDw4lfoEAB/view?usp=drive_link) provides local agricultural structure and irrigation information for the **Wagram area in Lower Austria**, supporting the spatial characterisation of agricultural vulnerability described in this tutorial.

**The package includes:**

* **data\_wagram.gpkg**, containing two vector layers:
  * **borders:** Boundary of the study area.
  * **agricultural\_structural\_survey:** Agricultural statistics for 26 administrative polygons, including farm-size distribution, the proportion of main-income farms and the share of irrigable agricultural areas.

The dataset uses the WGS 84 coordinate reference system (EPSG:4326).

**Use in the workflow**

The agricultural structure layer supports the vulnerability component of the drought assessment, particularly the preparation and spatial integration of agricultural statistics in **Step 1** and the interpretation of vulnerability indicators in **Step 3**.

In particular, the bewaesseru attribute represents the proportion of irrigable areas, which can be used to characterise differences in irrigation availability across the study area.

The accompanying **README\_drought\_data.md** describes the supplied layers and attributes. The broader climate-driven drought assessment follows the CLIMAAX methodology referenced in the main tutorial.

### References

Majaura, M., Sutterlütti, R., Böhm, C., Freese, D., 2025. High and dry: Barley (Hordeum vulgare) yield benefits from tree presence in a temperate alley cropping system during a drought year. Agroforest Syst 99, 166. [https://doi.org/10.1007/s10457-025-01267-9](https://doi.org/10.1007/s10457-025-01267-9)

Reuse, C., Langhof, M., 2025. The impact of tree height and distance on crop yields in a temperate short rotation alley cropping agroforestry system: a multi-year study. Agroforest Syst 99, 140. [https://doi.org/10.1007/s10457-025-01237-1](https://doi.org/10.1007/s10457-025-01237-1)

Koch, O., Moore, J., Hörl, J., Cormann, M., Gayler, S., Lewandowski, I., Marhan, S., Munz, S., Pflugfelder, M., Piepho, H.-P., Schneider, J., Von Cossel, M., Weinand, T., Winkler, B., Schweiger, A.H., 2024. Sheltered by trees – long-term yield dynamics in temperate alley cropping agroforestry with changing water availability. [https://doi.org/10.21203/rs.3.rs-4861911/v1](https://doi.org/10.21203/rs.3.rs-4861911/v1)

Orfánus, T., Eitzinger, J., 2010. Factors influencing the occurrence of water stress at field scale. Ecohydrology 3, 478–486. [https://doi.org/10.1002/eco.182](https://doi.org/10.1002/eco.182)

### Notes

1. [https://esdac.jrc.ec.europa.eu/themes/rusle2015](https://esdac.jrc.ec.europa.eu/themes/rusle2015)
2. [https://savoursoilpermaculture.com/the-ecological-significance-of-hedgerows-a-multidimensional-approach/](https://savoursoilpermaculture.com/the-ecological-significance-of-hedgerows-a-multidimensional-approach/)
3. [https://www.sciencedirect.com/science/article/abs/pii/S1161030109000653](https://www.sciencedirect.com/science/article/abs/pii/S1161030109000653)
