# Funen - Lab 3 - Vejrup Å

### Region 5 - Lab 3 - Vejrup: Assessing the combined effects of catchment-scale wetlands (NbS) on nutrient pollution in an agricultural catchment

### Introduction and Objectives of the Climate Risk Assessment

#### Regional context.

The Innovation Lab 3 is located in Vejrup Å in Northern Funen, in the catchment area of Odense Fjord.

Denmark is characterised by low-relief terrain and extensive agricultural land use, with agriculture occupying nearly 60% of its land area, making Denmark Europe’s most intensively cultivated country in the European Union. Agricultural production relies on fertiliser, manure and pesticide inputs, alongside extensive modification of the landscape to improve drainage and cultivation conditions. Nutrient inputs from chemical fertilisers and livestock manure remain an important source of pressure on water quality. Additionally, approximately half of Denmark’s agricultural land is estimated to be tile drained. Networks of subsurface drains, drainage ditches and straightened or deepened watercourses facilitate the removal of excess water from fields and low-lying areas. These modifications alter catchment hydrology and create direct pathways for water and nutrient transport from agricultural soils to receiving streams and subsequent coastal areas. Consequently, enhanced non-point source pollution of coastal water bodies is created when excess nutrients leave agricultural streams and enter into downstream water bodies.

**Heavy precipitation events** often generate high nutrient loading. Vejrup Å is a small (\~45 km2) primarily agricultural catchment with high nutrient loadings coinciding with storm events . In the near future (years), typical storm events are expected to be heavier. Therefore, addressing the excess nutrients with measures which capture nutrients upstream before they enter into the fjord are of interest in mitigating this problem.

High nutrient loadings to Odense Fjord create higher eutrophication potential, especially when combined with rising temperatures favoring the growth of opportunistic algae. Within this setting, **wetlands** are a Nature-Based Solution (NbS) to enhance infiltration, reduce runoff peaks, improve water quality by retaining nitrogen (e.g., denitrification) and phosphorus (e.g., settling, soil binding) in the upstream areas, before riverine water enters the fjord.

Wetlands function as an NbS because they not only promote nutrient retention but also support, for example, biodiversity and recreation opportunities. In this lab, we test a catchment based approach, assessing the capacity of wetlands coordinated at a catchment scale, rather than focus on a single implementation. Thus, the multifunctionality of wetlands combined with the catchment-based approach follows the definition of NbS as outlined by the IUDN to address multiple benefits at scales of _source to sea_. In this case, we prioritise both sustaining food production in agricultural landscapes while balancing water quality goals. This tutorial will show a tool which can estimate one facet of wetlands as an NbS, the nutrient reduction potential of increased wetland cover in a catchment area. This potential can also be tested under future climate to assess robustness of the NbS to future pressures.

**Site characteristics**

Vejrup Å is a catchment area characterized by relatively flat slopes, with the primary soil type being fine sandy clay soils (76%; Danish soil classification JB 6). The catchment is primarily agricultural, with smaller portions of low density urban and forested land-use.

Vejrup Å is primarily an unmonitored basin, with limited historical and current nutrient dataThe hydrological modeling analysis extends understanding of catchment dynamics through collection and integration of multiple data sources and calibrating the model to the observed data, of a somewhat understudied area, allowing for ‘testing’ of the NbS at widespreads scales under a historical climate as well as additional climate pressures.

#### Scope of the tutorial.

This tutorial describes a replicable Climate Risk Assessment (CRA) workflow designed for agricultural landscapes in Denmark. The assessment focuses on **wetlands** as a Nature-Based Solution to address water quality, specifically nutrient pollution.

The workflow integrates geospatial datasets, continuous environmental monitoring, climate information, and other collected datasets on catchment characteristics from literature. Methods can be transferred and adapted to other regions. The approach supports the integration of NbS into adaptation planning, providing indicators for land-use strategies, water quality management, and regional policy development.

**Disclaimer**

This tutorial is intended as a general workflow example for Denmark and does not replace software-specific documentation (e.g., GIS, hydrological, hydraulic models’ user/technical manuals). Users are expected to be familiar with geospatial data formats, pre-processing techniques, and the basic concepts of hydrological and environmental modelling. Inputs, outputs, and methodological details may need to be adapted depending on data availability, local conditions, and the specific software selected for the analysis, before attempting to replicate this workflow

#### CRA objectives

The Climate Risk Assessment in Innovation Lab 3 described in this tutorial aims to:

* **Establish the baseline scenario** — Define the current hydrology and water-quality status of the Vejrup Å catchment.
* **Quantify effects of increased catchment wetland area on catchment-level nutrient reduction under the historical climate** (**Scenario 1a)** — Assess changes in flow and nutrient loading at the catchment outlet
* **Quantify the effect of future climate on catchment-level changes in flow and nutrient loss (Scenario 1b)**
* **Support planning and policy** — Deliver assessments of NbS effectiveness under current ( historical) , providing a workflow ready to be used also for future climate scenarios, to guide resource and decision making on wetland planning

#### Intended users.

The outputs are designed for **regional and local policymakers and planners, land-reclamation consortia and environmental organisations** that need quantitative, model-based evidence to support the draft or update plans to help meet goals of the Water Framework Directive (WFD) as well as, in Denmark, municipal climate adaptation planning.

### Catchment-Scale Hazard: Water Quality and Eutrophication potential

#### Description and context

The study area is the Vejrup Å catchment in the Odense Fjord basin, on the island of northern Funen in Denmark. It is a primarily agricultural landscape affected by non-point source pollution runoff. This impacts water quality in the Odense Fjord and has further impacts on activities like recreation, fisheries, and public health.

This workflow establishes a model which simulates the baseline hydrology and water-quality mechanics in the landscape, then tests how depressional wetlands as a Nature-Based Solution in this landscape can alter hydrology and nutrient runoff. The analysis quantifies changes in **catchment level runoff and nutrient loading** (**nitrogen**) to evaluate pollutant retention and sediment trapping.

The assessment uses a mix of regional and global datasets for elevation, soils, land use, and daily meteorology. Outputs are geospatial layers and tables suitable for supporting land planning measures. The selected indicator, annual nitrogen load at the catchment outlet, demonstrates the effects of increased wetland cover by comparing the baseline (BASE) and wetland (WET) scenarios under historical climate conditions, providing a basis for integrated catchment-level planning.

| **Dimension** | **Indicator(s)**                          | **Unit** | **Purpose**                                |
| ------------- | ----------------------------------------- | -------- | ------------------------------------------ |
| Water quality | Average annual nitrogen load (water year) | kg yr⁻¹  | Evaluate pollutant reduction effectiveness |

Table 1 – Key indicators tracked – Catchment-Scale Hazard: Runoff, Erosion & Water Quality

#### Data sources and tools

The Soil and Water Assessment Tool (SWAT+) is used in this lab to delineate catchments and assess hydrology under the various scenarios of interest. SWAT+ is a powerful tool for simulating hydrology and nutrient loss in agricultural landscapes. It is especially skilled to handle climate analysis, as the model is process-based.

SWAT+ uses elevation to delineate the catchment and sub-catchments, and uses soils and land-use to generate hydrological response units. Open European datasets are listed to enable replication beyond Emilia-Romagna.

In this lab, MapSWAT, a complementary GIS tool for SWAT+, was used to collect readily available datasets for input into SWAT+. These were supplemented by regional datasets when available. Note that SWAT+ has freely [available data](https://swat.tamu.edu/data/) for all necessary land-use, soil, elevation and weather variables to set-up a basic SWAT+ model, however, these may be at a course resolution and prevent analysis for smaller, local areas of interest.

| **Data type**                                                                                                 | **Source**                                                                                                                                      | **Role in workflow**                                                                               | **Open/EU alternative**                                                                                                                                                                                                                                                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Digital Terrain Model (DTM)](https://data.arcadia-adaptation.eu/dataset/digital-terrain-model-dtm-vollsmose) | [Dataforsyningen](https://dataforsyningen.dk/data/danmarks-hjdemodel--quick-dhm) (note you will need to create a user profile to download data) | Delineates watershed & sub-basins; slope & flow-direction grids for SWAT+                          | Copernicus DEM - Global and European Digital Elevation Model [(open – raster 30m, 10m for selected users)](https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/collections-description/COP-DEM)                                                                                                                                                                                 |
| Global soil map (DSOL Map, 250 m)                                                                             | [MapSWAT](https://adrlballesteros.github.io/MapSWAT/)                                                                                           | Supplies all necessary soil parameters to the model                                                | [European Soil Database v2.0 (vector and attribute data)](https://esdac.jrc.ec.europa.eu/content/european-soil-database-v20-vector-and-attribute-data)                                                                                                                                                                                                                                                                     |
| Land-cover, Copernicus 2019 (100 m)                                                                           | [MapSWAT](https://adrlballesteros.github.io/MapSWAT/)                                                                                           | Assign land-use to HRUs                                                                            | [CORINE Land Cover 2018 (vector/raster 100 m), Europe, 6-yearly](https://land.copernicus.eu/en/products/corine-land-cover/clc2018)                                                                                                                                                                                                                                                                                         |
| Predicted tile drain landscape                                                                                | [Møller et al., 2018](https://agro-open-geodata-gis-au.hub.arcgis.com/datasets/6128716ffb7345608abfe33837ea85d5/about)                          | Assign tile drains to HRUs                                                                         | Soil textural class (see 2a)                                                                                                                                                                                                                                                                                                                                                                                               |
| Daily observed meteorology                                                                                    | [DMI Frie Data](https://www.dmi.dk/frie-data) (in this case, Aarslev station historical data)                                                   | Provide model with historical precipitation, temperature, relative humidity, solar radiation, wind | Daily gridded observational dataset for precipitation, temperature, E-OBS [(open , gridded )](https://surfobs.climate.copernicus.eu/dataaccess/access_eobs.php), ERA5-Land post-processed daily statistics from 1950 to present ( [open, raster](https://cds.climate.copernicus.eu/datasets/derived-era5-land-daily-statistics?tab=overview))                                                                              |
| Climate change projections                                                                                    | This tutorial is climate change scenarios ready, C.C. projections not included in the current version                                           |                                                                                                    | [_Copernicus Temperature and precipitation climate impact indicators from 1970 to 2100 derived from European climate projections_](https://cds.climate.copernicus.eu/datasets/sis-hydrology-meteorology-derived-projections?tab=overview)_;_ [_Climate and energy indicators for Europe from 2005 to 2100 derived from climate projections_](https://cds.climate.copernicus.eu/datasets/sis-energy-derived-projections)_._ |

Table 2 – Used data, an alternative dataset to replicate the assessment outside the study area, when available

The [SWAT+ website](https://swat.tamu.edu/software/) provides all information on the necessary software requirements and downloads to install and use the latest version of SWAT+ (e.g., QGIS). The version of SWAT+ used in this tutorial was 62.0.0.

| **Tool**                                                                                                                                | **Type**                                                                                                                                                                                                                                                                                    | **Role in this workflow**                                                                                           |
| --------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| [QGIS](https://qgis.org/download/)                                                                                                      | Desktop GIS                                                                                                                                                                                                                                                                                 | Data prep, watershed delineation, HRU definition, mapping, results viewing.                                         |
| [QSWAT+](https://swat.tamu.edu/media/hjgelana/qswatplus-manual_v30.pdf) (QGIS plugin included in swat + installer hereafter)            | SWAT+ pre/post-processor                                                                                                                                                                                                                                                                    | Build sub-basins, LSUs, HRUs; export to SWAT+; visualize outputs and compare scenarios.                             |
| [SWAT+ Editor](https://swat-model.github.io/swatplus-editor-documentation/edit-inputs/)                                                 | Model [editor/runner](https://swatplus.gitbook.io/docs/installation) [youtube tutorial series 1](https://swat-model.github.io/swatplus-editor-documentation/edit-inputs/) [youtube tutorial series 2](https://www.youtube.com/watch?v=dBARtcejaPM\&list=PLK7YBpqQP_ePv-EVoWqPl_Bt2CmORifad) | Import project DB, set weather data and print options, run SWAT+, write outputs to SQLite for QSWAT+ visualization. |
| [Bayesian Optimization for Anything](https://boa-framework.readthedocs.io/en/latest/user_guide/getting_started.html#installation) (BOA) | Python package                                                                                                                                                                                                                                                                              | Calibration and scenario runs                                                                                       |

Table 3 – Used tools and role in the workflow, all tools are free to use.

#### Methodology

##### Step 1 - Basic SWAT+ model set-up, catchment delineation, and

SWAT+ has many detailed documents describing all required input data and formats. Links to all documents and tutorials are in Table 3, and will be referred to generally to describe the set-up of the catchment. **The focus of this tutorial will primarily be on the NbS wetland integration in current (historical) hydrological conditions**.

Following the SWAT+ tutorials and data requirements, all data from Table 2 was (if necessary) reformatted for QSWAT+ and the SWAT+ editor. This included clipping data to the area of interest, reprojecting data, fixing geometries, etc. Danish DEM data was resampled from 0,4 m resolution to 10 m to reduce delineation time (0,4 m creates a very long processing time in QSWAT+, even for a small catchment). All weather data, including historical observations and future climate projections, were reformatted to match the required daily inputs of SWAT+.

**Note: Difference between Full HRU and Actual HRU**

**Full HRU**: all unique combinations of land use, soil type, and slope are represented, even if they cover a very small area. This allows for maximum spatial detail but increases the number of HRUs and computational effort. **Actual HRU**: only HRUs above user-defined thresholds are kept, while smaller ones are merged into larger units. This reduces model complexity and simulation time, at the cost of some spatial detail.

![](../../.gitbook/assets/funen-lab3-vejrup-a_image1.png)

Figure 1. Vejrup Å catchment area (top left), SWAT+ subbasins and stream network (middle) and full HRUs with land use category (right)

##### Step 2 - Input data refinement and model calibration

**2a. Tile drains**

Tile drains or subsurface drainage significantly impact catchment hydrology and nutrient movement. It is therefore essential to incorporate them in SWAT+ models in very flat and poorly drained soils like in Denmark.

In this study, we used a published GIS dataset of likely drained areas, and created an intersection with HRUs. If the number of raster cells which were likely drained within the boundaries of the HRU were over 60% of the total HRU area, the tiles were added to the land use management.

Another way to incorporate tile drains is to assign tile drainage to all HRUs of poorly drained soils, typically clayey soils or soils with USDA hydrologic class C and/or D.

To apply or ‘turn-on’ tile drains, add a tile drained land-use in **landuse.lum** → add the tile drained land-use class to identified HRUs (above) in **hru-data.hru**. Tile drain parameters can be adjusted in **tiledrain.str**.

![](../../.gitbook/assets/funen-lab3-vejrup-a_image2.png)

Figure 2. Map of drained areas as predicted by Møller et al. (2018)

**2b. Calibration**

The results from step 2 should produce a TxtInOut folder which from now on we will edit directly.

Water quality data was first converted into loads (kg) using available discharge data to be comparable with SWAT+ outputs. Water quality sampling was done on a monthly timestep, thus the daily value was calculated using the average daily discharge value times the concentration on that day. The daily observed value was matched with the same daily simulated value to calculate performance statistics, with no data filling or correction.

Calibration was performed using Bayesian Optimization for Anything (BOA). BOA is a python tool which allows users to create a language-agnostic model wrapper to fetch model outputs and assessment criteria and use the best available Bayesian Optimization packages in Python to achieve decent performance in a relatively shorter amount of time. Detailed documentation on how to set up a BOA wrapper can be found [here](https://boa-framework.readthedocs.io/en/latest/user_guide/getting_started.html#installation).

**BOA configuration file (YAML)**

In this lab, an R script is used to aggregate simulated outputs and link catchment-level outputs with observed water discharge and water quality data. These data are then fed to BOA, which calculates new parameters and feeds them back to the R script through a JSON file. BOA metrics include the Nash–Sutcliffe Efficiency (NSE) and percent bias (PBIAS) as calibration metrics. Standardized thresholds for SWAT+ calibration are found in Moriasi et al. (2007).

The following example shows a BOA configuration file for SWAT+, linked to an R script which calculates discharge percent bias (q\_\_discharge\_cms\_\_pbias) and NSE (q\_\_discharge\_cms\_\_nse). Calibrated parameters include surlag, perco, cn3\_swf, esco, epco, and alpha\_bf.

```
objective:
  metrics:
    - name: q__discharge_cms__pbias
      minimize: true
    - name: q__discharge_cms__nse
      minimize: false
parameters:
  surlag:
    type: range
    bounds: [0.05, 3.0]
    value_type: float
  perco:
    type: range
    bounds: [0, 1]
    value_type: float
  cn3_swf:
    type: range
    bounds: [0.1, 0.9]
    value_type: float
  esco:
    type: range
    bounds: [0.1, 0.5]
    value_type: float
  epco:
    type: range
    bounds: [0.1, 0.5]
    value_type: float
  alpha_bf:
    type: range
    bounds: [0.1, 1]
    value_type: float
scheduler:
  n_trials: 250
  total_trials: 5000
script_options:
  run_model: Rscript ./Rscripts/RunSWATPlus.R
  working_dir: .
  output_dir: ./BOA_runs
  exp_name: vejrupaa_test
  append_timestamp: true
model_options:
  model_dir: .
```

![](../../.gitbook/assets/funen-lab3-vejrup-a_image3.png)

Figure 3. Preliminary flow duration curves for the Vejrup Å SWAT+ model, comparing observed (black) and simulated (red) discharge. Results are based on the uncalibrated model and are presented for illustrative purposes only.

##### Step 3 - Baseline assessment (BASE)

With the calibrated SWAT+ model, combined climate and wetland scenarios can be used to assess (1) future climate nutrient loss and eutrophication risk and (2) potential climate adaptation strategies. To do so, two scenarios, a baseline assessment and an increased wetland scenario are created.

Table 4 – Adaptation scenarios

|                                                       |               |                                                             |                                                                                              |
| ----------------------------------------------------- | ------------- | ----------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| Scenario                                              | Scenario name | What the scenario shows                                     | Changed TxtInOut inputs                                                                      |
| Baseline land-use and historical observed climate     | BASE          | Exisiting nutrient loss conditions                          | No change from calibrated model                                                              |
| Increased wetland cover (historical observed climate) | WET           | How wetlands can mitigate nutrient loss at the basin outlet | file.cio, wetland.wet, hydrology.wet, initial.res, res\_rel.dtl, hru-data.hru, nutrients.res |

Table 5– Key indicators to assess changes in basin hydrology and nutrient dynamics

| **Dimension**             | **Indicator(s)**            | **Unit**                 | **File**            |
| ------------------------- | --------------------------- | ------------------------ | ------------------- |
| Basin level nitrogen loss | Nitrogen loss at the outlet | Average annual load (kg) | channel\_sd\_yr.txt |

For the baseline scenario, nothing has changed from the initial calibrated model. The calibrated model reflects current conditions, and is used to understand relative changes in nitrogen loading when implementing wetlands. Baseline data should be reflective of the observed time-series, as the model was calibrated to fit this data. Data is plotted through extraction of nitrogen time series and averaged from daily values to plot average annual nitrogen load. Total load at the outlet can then be assessed.

##### Step 4 – Wetland implementation (WET)

Wetlands were implemented in SWAT+ at the hydrological response unit (HRU) level by modifying the wetland input files and linking individual HRUs to wetland storage objects. First, wetland objects are defined in **wetland.wet**, with their hydrological characteristics specified in **hydrology.wet.** In **hydrology.wet**, wetland extent is controlled through **hru\_ps** and **hru\_es**, which defines the relationships between wetland area, volume, and water depth. Each wetland was then assigned to its corresponding HRU by updating the surf\_stor field in hru-data.hru to reference the appropriate wetland object in wetland.wet. Finally, file.cio was modified to register the wetland input files under the reservoir section, ensuring that SWAT+ recognized and initialized the wetland routines. This configuration allowed wetland extent to be systematically modified across scenarios while retaining the underlying catchment structure. In this example, hru\_ps was set to 0.1 and dp\_ps at 500 mm, hru\_es at 0.15 and dp\_es at 750 mm. All other values were kept at the default values.

**File.cio** reservoir line should be updated as follows, with spacing to match columns:

```
 reservoir  initial.res  null  null  sediment.res  nutrients.res  null  wetland.wet  hydrology.wet
```

To alter nutrient removal from wetlands, **mid\_n\_stl** and **n\_stl** and **mid\_p\_stl** and **p\_stl** are used to represent all removal/transformations in the wetlands. Note they can be set to negative values to represent a net input of nutrients from the wetland, which may be particularly important in the case of phosphorus. The user can alter both a growing season and non-growing season parameters to reflect changes in biological processes and nutrient cycling with the growing season. The settling rates are in m/day, and can be modified in the nutrients.res file. Standard values can be used, or literature review and/or water quality time series data for the wetland can be used to calibrate settling rates. In this example, the default SWAT+ values of 5.5 for mid\_n\_stl and n\_stl were used, although values can range from 1-15.

To alter the total share of land-use as wetland, surf\_stor parameter in hru-data.hru was sequentially changed for every agricultural HRU starting from the first HRU to the last. This resulted in spatially disparate wetlands located across the catchment area which were proportional to the size of the HRU itself. The total area covered by the wetland scenario is within the scenario name **(**_**area\_**_**wetland\_ha).**

For more information about wetland parameters and file set-up, reference the SWAT+ gitbook [here.](https://swatplus.gitbook.io/io-docs/introduction-1/wetlands)

![](../../.gitbook/assets/funen-lab3-vejrup-a_image4.gif)

Figure 4 – Altering hru-data.hru to include a wetland representation through adjustment of the surf\_stor parameter, changing null (no wetland) to wet1 (wetland)

The water balance for a reservoir in SWAT+ is:

𝑉 = 𝑉𝑠𝑡𝑜𝑟𝑒𝑑 + 𝑉𝑓𝑙𝑜𝑤𝑖𝑛 − 𝑉𝑓𝑙𝑜𝑤𝑜𝑢𝑡 + 𝑉𝑝𝑐𝑝 − 𝑉𝑒𝑣𝑎𝑝 − 𝑉𝑠𝑒𝑒p

![](../../.gitbook/assets/funen-lab3-vejrup-a_image5.png)

Figure 5 - Wetland water and nutrient balance in SWAT

After summarizing the final outputs the changes to basin level nitrogen can be plotted as a function of increasing wetland area to assess the effectiveness of wetlands to address nitrate loss at the outlet. Changes from the baseline are calculated as

Percent change from the baseline as well as average annual nitrogen load are then plotted to assess how nitrate changes are affected through increased wetland area (Figure 6). These can be referenced with values from local water quality management plans or nitrogen goals from the Water Framework Directive, to assess how the estimated level of land-conversion needed to achieve nitrogen conservation aims. In this case, the baseline scenario (BASE) is represented by 0 ha of increased wetlands, or the leftmost point on the graph.

![](../../.gitbook/assets/funen-lab3-vejrup-a_image6.png)

Figure 6. Final graphic showing changes in nitrate loading at the outlet with increased wetland area implementation. Scenarios are from an uncalibrated model and are for illustrative purposes only.

Table 6 Example of summarized scenario data for plotting (Figure 6, above). Note that 0\_ha\_wetland is the BASE scenario. Scenarios are from an uncalibrated model and are for illustrative purposes only.

|                         |               |                          |                |                   |
| ----------------------- | ------------- | ------------------------ | -------------- | ----------------- |
| _wetland\_scen_         | _wetland\_ha_ | _NO3\_out\_baseline\_kg_ | _NO3\_out\_kg_ | _percent\_change_ |
| _103.041 \_ha\_wetland_ | _103_         | _28_                     | _23_           | _-19_             |
| _115.646 \_ha\_wetland_ | _116_         | _28_                     | _23_           | _-19_             |
| _13.893 \_ha\_wetland_  | _14_          | _28_                     | _28_           | _-1_              |
| _191.263 \_ha\_wetland_ | _191_         | _28_                     | _18_           | _-36_             |
| _211.341 \_ha\_wetland_ | _211_         | _28_                     | _18_           | _-36_             |
| _211.345 \_ha\_wetland_ | _211_         | _28_                     | _18_           | _-36_             |
| _230.151 \_ha\_wetland_ | _230_         | _28_                     | _18_           | _-36_             |
| _260.929 \_ha\_wetland_ | _261_         | _28_                     | _16_           | _-43_             |
| _272.753 \_ha\_wetland_ | _273_         | _28_                     | _16_           | _-43_             |
| _287.466 \_ha\_wetland_ | _287_         | _28_                     | _15_           | _-46_             |
| _3.813 \_ha\_wetland_   | _4_           | _28_                     | _28_           | _0_               |
| _300.918 \_ha\_wetland_ | _301_         | _28_                     | _15_           | _-46_             |
| _322.818 \_ha\_wetland_ | _323_         | _28_                     | _15_           | _-46_             |
| _343.423 \_ha\_wetland_ | _343_         | _28_                     | _14_           | _-50_             |
| _375.83 \_ha\_wetland_  | _376_         | _28_                     | _12_           | _-57_             |
| _410.933 \_ha\_wetland_ | _411_         | _28_                     | _10_           | _-64_             |
| _446.786 \_ha\_wetland_ | _447_         | _28_                     | _8_            | _-70_             |
| _56.805 \_ha\_wetland_  | _57_          | _28_                     | _25_           | _-12_             |
| _87.448 \_ha\_wetland_  | _87_          | _28_                     | _23_           | _-18_             |
| _103.041 \_ha\_wetland_ | _103_         | _28_                     | _23_           | _-19_             |
| _115.646 \_ha\_wetland_ | _116_         | _28_                     | _23_           | _-19_             |
| _13.893 \_ha\_wetland_  | _14_          | _28_                     | _28_           | _-1_              |
| _191.263 \_ha\_wetland_ | _191_         | _28_                     | _18_           | _-36_             |
| _211.341 \_ha\_wetland_ | _211_         | _28_                     | _18_           | _-36_             |
| _211.345 \_ha\_wetland_ | _211_         | _28_                     | _18_           | _-36_             |
| _230.151 \_ha\_wetland_ | _230_         | _28_                     | _18_           | _-36_             |
| _260.929 \_ha\_wetland_ | _261_         | _28_                     | _16_           | _-43_             |
| _272.753 \_ha\_wetland_ | _273_         | _28_                     | _16_           | _-43_             |
| _287.466 \_ha\_wetland_ | _287_         | _28_                     | _15_           | _-46_             |
| _3.813 \_ha\_wetland_   | _4_           | _28_                     | _28_           | _0_               |
| _300.918 \_ha\_wetland_ | _301_         | _28_                     | _15_           | _-46_             |
| _322.818 \_ha\_wetland_ | _323_         | _28_                     | _15_           | _-46_             |
| _343.423 \_ha\_wetland_ | _343_         | _28_                     | _14_           | _-50_             |
| _375.83 \_ha\_wetland_  | _376_         | _28_                     | _12_           | _-57_             |
| _410.933 \_ha\_wetland_ | _411_         | _28_                     | _10_           | _-64_             |
| _446.786 \_ha\_wetland_ | _447_         | _28_                     | _8_            | _-70_             |
| _56.805 \_ha\_wetland_  | _57_          | _28_                     | _25_           | _-12_             |
| _87.448 \_ha\_wetland_  | _87_          | _28_                     | _23_           | _-18_             |
| _0\_ha\_wetland_        | _0_           | _28_                     | _28_           | _0_               |

#### Bonus section: small tutorial dataset

In this [ZIP archive](https://drive.google.com/file/d/1IIKAF9h7_JIxBhROlnKBYkN0cuMps2hC/view?usp=sharing), users can find the geospatial input datasets used to prepare the SWAT+ model for the Vejrup Å catchment.

The package includes:

* **DEM:** Digital Elevation Model from the Danish Data Agency, resampled from 0.4 m to 10 m resolution, with the stream network burned into the terrain.
* **LANDUSE:** Copernicus 2019 land-cover dataset at 10 m resolution, retrieved through MapSWAT.
* **SOIL:** DSOL soil map at 250 m resolution, retrieved through MapSWAT.
* **INFO\_GIS/POLYGON:** Catchment polygon used to clip the input datasets in MapSWAT.

The GWFLOW component is not used in this tutorial.

These datasets provide the spatial inputs required to prepare the baseline SWAT+ model and follow the initial model setup described in the tutorial. The accompanying README provides a brief description of the input files. Users can use the provided GIS datasets to build their own SWAT+ model, obtaining any additional inputs (e.g. historical meteorological data) independently and following the procedures described in Steps 1–4 and the official SWAT+ documentation to reproduce the BASE/WET comparison. Results may differ from those presented in this tutorial depending on the selected inputs and model settings.

### References

Moriasi, J.G. Arnold, M.W.V. Liew, R.L. Bingner, R.D. Harmel, T.L. Veith, Model evaluation guidelines for systematic quantification of accuracy in watershed simulations, Trans ASABE 50 (2007).

Møller, A. Beucher, Bo. v. Iversen, M.H. Greve, Predicting artificially drained areas by means of a selective model ensemble, Geoderma 320 (2018) 30–42. https://doi.org/doi.org/10.1016/j.geoderma.2018.01.018.
