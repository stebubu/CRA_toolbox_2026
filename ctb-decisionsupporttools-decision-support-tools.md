# Decision Support Tools

### Before you start / prerequisites

The ARCADIA tutorials are **worked Climate Risk Assessment (CRA) workflows, not software manuals. Decision support usually comes from a chain of tools:** data preparation and spatial analysis, analytical or modelling components, and post-processing into indicators and maps that compare a baseline with scenarios using nature-based solutions (NbS) and blue-green infrastructure (BGI). What matters is the function each tool performs, not its name.

![](.gitbook/assets/decision-support-tools_image1.png)

Before starting, check these **prerequisites:** (i) a clear decision question at a suitable spatial and temporal scale; (ii) basic geographic information system (GIS) and geodata skills; (iii) input data checked and harmonised for coordinate system, resolution, extent, units and time coverage; (iv) knowledge of the assumptions, inputs, outputs and limits of the chosen models, plugins or platforms; (v) consistent baseline and NbS/BGI scenarios, so that changes can be attributed to the intervention; and (vi) documentation of sources, parameters, software versions and steps, for reproducibility. Where local data or proprietary tools are not available, several tutorials suggest open or European alternatives, which may require changes in resolution, parameters or interpretation.

### Decision-support approaches and external resources

<div align="left"><figure><img src=".gitbook/assets/decision-support-tools_image2.png" alt="" width="99"><figcaption></figcaption></figure></div>

Each Co-innovation Lab uses different software, but the toolchain logic is the same. For each component, check that its assumptions, scale and outputs fit the decision question.

The tools referenced in the tutorials can be grouped by role. They are not a fixed software stack: local data, licences, technical capacity and the required detail may justify equivalent alternatives.

**1. GIS, terrain and spatial-analysis tools.** Most workflows start in a GIS, where layers are harmonised, clipped, reprojected and checked, and where hazard, exposure, vulnerability and NbS information are combined. [QGIS](https://qgis.org/) is the most common open GIS in the tutorials; [ArcGIS Pro](https://www.esri.com/en-us/arcgis/products/arcgis-pro/overview) is used in several spatial-analysis and planning workflows. For rapid flood screening, the [ArcGIS Pro Flood Simulation](https://pro.arcgis.com/en/pro-app/latest/help/mapping/simulation/simulation-in-arcgis-pro.htm) toolset supports GIS-based flood visualisation and scenarios. Terrain and hydrological preprocessing may use [SAGA GIS](https://saga-gis.sourceforge.io/saga_tool_doc/8.1.1/ta_hydrology_25.html) for flow or LS-factor derivatives and [TauDEM](https://hydrology.usu.edu/taudem/taudem5/) for flow paths and watersheds. These tools build the spatial basis for modelling and indicators.

**2. Hydrological, hydraulic and flood-process models.** When water movement must be simulated explicitly, tutorials combine complementary models. [HEC-HMS](https://www.hec.usace.army.mil/software/hec-hms/) generates rainfall-runoff responses or design hydrographs for hydraulic analysis in [HEC-RAS](https://www.hec.usace.army.mil/software/hec-ras/download.aspx), which derives flood extent and depth. Urban drainage and stormwater quality can be modelled with [SWMM](https://www.epa.gov/water-research/storm-water-management-model-swmm) or [MIKE URBAN](https://www.dhigroup.com/upload/campaigns/mike-urban-plus/MIKE-URBAN-Plus-highlight-flyer.pdf); [SaferPlaces](https://saferplaces.co/) offers cloud-based rapid screening of fluvial, pluvial or coastal hazard; [ANUGA](https://anuga.anu.edu.au/) is a hydrodynamic option for coastal inundation. The aim is decision-relevant flood or drainage outputs, not just a model run.

**3. Catchment, soil, slope and water-management tools.** At catchment scale, [SWAT+](https://swat.tamu.edu/software/plus/) simulates hydrology and water quality and compares baseline and NbS scenarios; [QSWAT+](https://swatplus.gitbook.io/docs/installation) is its QGIS interface. Water demand and irrigation can be explored with [IRRIFRAME](https://www.irriframe.it/irriframe/Content/IrriFrame_Documentation_english_version.pdf), with [AquaCrop](https://www.fao.org/aquacrop/en/) as an open crop water-balance alternative. For rainfall-induced shallow landslides, [CRITERIA-3D](https://github.com/ARPA-SIMC/CRITERIA3D) links soil-water dynamics and slope stability to indicators such as the Factor of Safety. Soil-erosion workflows use the [RUSLE](https://esdac.jrc.ec.europa.eu/content/soil-erosion-water-rusle2015/) framework to estimate average annual soil loss and test land-management or NbS scenarios.

**4. Urban-climate and supporting tools.** Heat-stress tutorials use urban-climate approaches at different levels of detail. [UMEP](https://umep-docs.readthedocs.io/projects/tutorial/en/latest/) combines urban morphology, land cover and microclimate functions in QGIS; [ENVI-met](https://envi-met.com/) provides detailed 3D microclimate simulation; [MUKLIMO\_3](https://dwdbib.dwd.de/retrosammlung/content/titleinfo/46464) is used for urban climate modelling at neighbourhood or city scale. [Elements](https://bigladdersoftware.com/projects/elements/) helps inspect and edit the EPW weather files used as model input. The choice depends on spatial scale, computing capacity and the heat indicator required.

**5. Indicator-based, scripting and operational workflows.** Not every CRA needs a process model. Some tutorials combine GIS with transparent indicator calculation, weighting and aggregation in spreadsheets or scripts: the Croatia tutorial, for example, uses an [IVAVIA](https://ec.europa.eu/research/participants/documents/downloadPublic?documentIds=080166e5a8ddd795\&appId=PPGMS)-based structure to combine hazard, exposure, vulnerability and adaptive-capacity indicators. Others use sector platforms, such as Forest Sharing in the Sustainability Credits tutorial. In all cases, the calculation chain, assumptions and indicator meaning must stay traceable.

![](.gitbook/assets/decision-support-tools_image3.png)

**These toolchains can be complemented by appraisal and planning** approaches that compare alternatives, account for co-benefits and link results to implementation. They are decision layers around the technical workflow, not substitutes for it.

**Multi-Criteria Analysis (MCA).** Compares options against several criteria, such as cost, risk reduction, co-benefits, feasibility and maintenance. It is useful when no single metric captures the value of an NbS and trade-offs must be made explicit to stakeholders. The [ICARUS](https://icarus.project.cedr.eu/) approach is one example of linking criteria to key performance indicators (KPIs).

**Cost-Benefit Analysis (CBA) with ecosystem valuation.** Valuing ecosystem services and avoided impacts, such as flood storage by wetlands or health benefits from reduced heat, prevents NbS from being judged on construction cost alone.

**Scenario planning and climate-impact modelling.** Tests how risks and intervention performance change under alternative climate or management conditions, from qualitative stress tests to model runs, with transparent assumptions and consistent boundary conditions.

**How the tools are used in the** tutorials. Prepare and check inputs; configure the analysis at the right scale; set and, where possible, verify the baseline; represent the NbS/BGI as a controlled scenario change; rerun with comparable settings; compare indicators. Interpret outputs in light of data resolution, model assumptions and uncertainty.

**Policy and planning integration tools.** Checklists, alignment matrices and participatory methods connect results to planning and governance. Choose tools from the decision question and required outputs, not from the software name: screening may need only GIS or indicators, while detailed assessment may need hydraulic, hydrological, slope-stability, erosion or urban-climate models. Compare proprietary and open options for scale, data needs, assumptions and output compatibility, and involve stakeholders in interpreting trade-offs and co-benefits.

### External reference: CLIMAAX CRA Handbook

<div align="left"><figure><img src=".gitbook/assets/decision-support-tools_image4.png" alt="" width="116"><figcaption></figcaption></figure></div>

As a complementary external resource, the [**CLIMAAX CRA Handbook**](https://handbook.climaax.eu/intro.html) offers interoperable Climate Risk Assessment workflows, executable notebooks and guidance on data preparation, hazard assessment, risk calculation and uncertainty. Several ARCADIA tutorials refer to CLIMAAX where it complements the Lab workflows.

The Handbook includes workflows for [**floods**](https://handbook.climaax.eu/notebooks/workflows/floods.html), [**heavy rainfall**](https://handbook.climaax.eu/notebooks/workflows/heavy_rainfall.html), [**heatwaves**](https://handbook.climaax.eu/notebooks/workflows/heatwaves.html), [**droughts**](https://handbook.climaax.eu/notebooks/workflows/droughts.html), as well as [**fire**](https://handbook.climaax.eu/notebooks/workflows/fire.html), [**snow**](https://handbook.climaax.eu/notebooks/workflows/snow.html) and [**storms**](https://handbook.climaax.eu/notebooks/workflows/storms.html). They help explore alternative approaches, especially when transferring ARCADIA workflows to regions with different data or modelling capacity.

**CLIMAAX is a complementary European** reference, not a substitute: the ARCADIA tutorials remain the entry point for seeing how CRA methods, data, indicators and NbS/BGI scenarios are applied in the Co-innovation Labs.
