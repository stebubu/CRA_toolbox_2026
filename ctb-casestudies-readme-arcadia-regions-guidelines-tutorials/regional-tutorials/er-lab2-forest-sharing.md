# Emilia-Romagna - Lab 2 - Forest Management

### Region 1 - Innovation Lab 2: Sustainable Forest Management and Economic Valorisation of Ecosystem Services

### Introduction and Objectives of the Climate Risk Assessment

#### Regional context.

The Innovation Lab 2 is located within the territory of the Appennino Tosco-Emiliano Man and Biosphere UNESCO Reserve, which covers a total surface area of almost 500.000 hectares among the provinces of Parma, Reggio Emilia, Modena, Lucca, Massa Carra and La Spezia. It includes 80 municipalities and the resident population is about 400.000 people. The MaB Reserve is coordinated by the Appennino tosco-emiliano National Park (P12-PTE), located in the Apennines between Emilia-Romagna and Tuscany; it stretches along the Apennine ridge and covers territories in both regions. This unique position gives rise to two distinct climatic zones: Mediterranean in the south and continental in the north, resulting in an extraordinary biodiversity. The National Park hosts 70% of Italy’s flora and fauna, with more than 2.000 species including birds, mammals, amphibians, reptiles and fish of conservation interest. The vegetation typologies include beech-forest (mostly managed by coppice), oak and chestnut woods, high-altitude grasslands and sub-alpine prairies. The landscape has been shaped over centuries by traditional farming, grazing and old trade routes, reflecting a strong and lasting connection between people and nature. As a result of the abandoning of the mountains by local communities which have moved to the cities, the territory is extremely fragmented, and the majority of forestry properties are not planned. The extreme weather events and the effects of climate change occurring in the region have dramatic consequences on the ecosystem services provided by forests and on the whole regional territory, leading to severe floods, landslides, soil instability and other hazards.

![](../../.gitbook/assets/er-lab2-forest-sharing_image1.jpg)

_Figure x - Representative forest within the project area._

The aim of the National Park is to improve forests’ resilience to the effects of climate change and to create a system of PES (payment for ecosystem services) based on the sustainable forest management. In order to achieve this goal, the National Park has established a Certification Group to obtain the double FSC(C180546) (Forest Stewardship Council) and PEFC(18-22-23/03) (Program for the Endorsement of Forest Certification) certifications, both for the Sustainable Forest Management and for the Ecosystem Services. Through this system, the National Park has created the Sustainability Credits tool, tested as Nature-based Solution to enhance forest planning, support sustainable forest management and establish a local circular economy based on the credits generated within the certified forests. The measurement unit of these types of credits is the tCO₂eq (carbon dioxide equivalent ton): one Sustainability Credit corresponds to one ton of carbon dioxide additionally absorbed by certified forests, but in its economic value it also includes all the other ecosystem services provided by forests. This mechanism follows the PEFC(18-22-23/03) Ecosystem Services Standard, through which it is possible to apply the IPCC formula for the calculation of the tCO₂eq absorbed by certified forests. The credits are sold on the voluntary credits market and all the income is redistributed proportionally from the National Park to the forest owners with the aim of reinvesting in sustainable forest management activities.

![](../../.gitbook/assets/er-lab2-forest-sharing_image2.jpg)

_Figure 1 - Appennino Tosco-Emiliano Certification Group: forest properties in different colours. In yellow, the boundaries of the Man and the Biosphere UNESCO Reserve coordinated by the National Park._

To give economic value to all ecosystem services, the National Park has created the Sustainability Credits tool and has unified all the ecosystem services in the carbon sequestration and storage ecosystem service as a pilot project. This was possible because it already existed a voluntary market and a measurement unit for carbon, internationally recognised.

The composition of the Certification Group and the development through years of the Sustainability Credits initiative are shown in Table1.

|      |         |                  |                           |                   |                    |
| ---- | ------- | ---------------- | ------------------------- | ----------------- | ------------------ |
| year | members | Management units | Total certified area (ha) | Credits generated | Economic value (€) |
| 2022 | 13      | 14               | 10,315                    | 4,110             | 135,630            |
| 2023 | 30      | 37               | 26,203                    | 14,905            | 491,865            |
| 2024 | 34      | 41               | 28,869                    | 17,430            | 575,190            |
| 2025 | 40      | 49               | 31,623                    | 18,346            | 605,418            |
| 2025 | 43      | 52               | 34,834                    | 14,658            | 513,030            |

_Table 1 – Composition of PNATE Certification Group (members, management units), total forest area certified per year (in hectares), Sustainability Credits generated per year and economic value (in euros)._

#### Aims of the Co-Innovation Lab2.

Lab2 operates within a governance framework that supports the widespread application of SFM, starting from land aggregation, moving through economic valorization through SC, and which may be further supported by additional resources through biodiversity credits. Following this structure, the analysis of governance approaches and forms of property aggregation, including online platforms (e.g. Forest Sharing by Bluebiloba s.r.l.) and financial instruments/funds, is conducted. These activities assessed the methodology, advantages and disadvantages of different forms of property aggregation, as a tentative way to aggregate and manage extremely fragmented properties (P12-PTE, P1-ART-ER, P9-RER).

#### Scope of the tutorial.

The scope of this tutorial is to set up a replicable workflow based on the framework of the \*\*Sustainability Credits tool developed by the National Park to increase the planned forestry area at regional and national levels, to improve forests’ resilience to the effects of climate change and to give economic value to ecosystem services.\
\*\*The tutorial outlines the main phases of the procedure, taking into account hazard identification and vulnerability assessment, to ensure that project developers, forest managers, and stakeholders have a clear and practical methodology to identify, evaluate and manage climate-related risks that could affect the permanence, integrity and value of Sustainability Credits.

##### Disclaimer.

This tutorial is intended as a workflow example for forestry properties aggregation and does not replace software-specific documentation or technical manuals (e.g., GIS platforms, climate, forest, or hydrological models).\
Furthermore, the methodologies described have been specifically created adapting the standards used in the context of the Appennino Tosco-Emiliano Man and Biosphere UNESCO Reserve and could not be suitable for ecosystems with different characteristics. Input data, analytical steps, and methodological parameters may need to be adapted according to data availability, local conditions, and the specific tools or models used before replicating or applying this workflow.

**Important Notice**\
Please be advised that the Forest Sharing platform permanently **records all information entered by its users.** Consequently, it is not possible to carry out a trial application or test run, since any data submitted will be stored in the system. Registration should therefore be undertaken only by those who genuinely intend to proceed with the management and planning of a forest property. Furthermore, the platform is operational exclusively within Italian national territory. The purpose of this tutorial is to illustrate the operational steps of the platform, so as to provide a clear understanding of its functioning and objectives. Given the specific nature of this workflow and the operational constraints of the Forest Sharing platform, no sample dataset is provided for direct experimentation. However, Annex 1 presents a documented case study with example data and analytical results to support the understanding and transferability of the methodology.

#### CRA objectives.

The main climate and environmental concerns addressed by Innovation Lab 2 are the vulnerability of forest ecosystems to extreme weather events and the progressive loss of their protective functions, particularly in relation to soil erosion, landslides and flood risk.

Land abandonment, fragmented forest ownership and the lack of coordinated forest management limit the implementation of adaptation measures. Sustainable Forest Management (SFM) aims to improve forest resilience, maintain protective functions and preserve ecosystem services, including biodiversity and carbon storage.

In this context, the tutorial focuses on **forest property aggregation as an enabling condition for the implementation of Sustainable Forest Management**.

The Climate Risk Assessment workflow presented in this tutorial aims to:

* Characterise forest properties and identify land fragmentation as a barrier to climate adaptation and Sustainable Forest Management (SFM).
* Assess forest characteristics relevant to management planning, including land use, timber volume and road accessibility.
* Identify opportunities for forest property aggregation through spatial analysis.
* Evaluate the potential for extending coordinated forest management as an enabling condition for improving forest resilience and maintaining protective functions.
* Provide a transferable methodology to support collective forest planning and the implementation of Sustainable Forest Management.

Forestry properties aggregation realised through ForestSharing online platform is the management solution tested by P12-PTE in order to collect and coordinate different small properties and make them accessible to basic forestry planning. These properties are put together in aggregation clusters based on their quantitative and qualitative characteristics and the management intent indicated by the owner. The qualitative analysis made by a forestry technician takes into account: tree species and their characteristics (age, management type e.g. coppice, high stand); the owner intent (what he wants to do with his forest); the historical conditions; presence of protected areas (as Natura2000 sites); presence of species of conservation interest.

**Intended users.**

The outputs are designed for:

* forest managers and landowners, to integrate the CRA outputs into forest management plans;
* authorities and institutions, to guide policy and adaptation strategies;
* certification bodies, to evaluate credit robustness and permanence;
* corporate buyers and investors, to understand climate-related risk linked to the credits purchase;
* local communities and stakeholders, to foster awareness and participation in adaptation;
* all the actors involved in the Sustainability Credits system.

#### Hazards – Forest vulnerability to extreme weather events and loss of protective functions

#### Description and context.

In Lab2, P12-PTE analysed the system of “Forest sharing” (developed by Bluebiloba s.r.l.) online platform for forest properties’ aggregation and tested it in the context of the Sustainability Credits initiative of the Appennino Tosco-Emiliano National Park.\
Forest sharing is an online platform which aims at:

* mapping and geo-localise forest lands;
* aggregating neighbouring and homogeneous properties into wider management units;
* simplifying the shared forestry planning;
* monitoring interventions and forestry operations.\
  Through this platform, for the National Park it is possible to aggregate small landowners to include in the Certification Group: under the coordination of the National Park, identified as “legal subject”, they can access to basic forestry planning for their properties and obtain the double FSC(C180546) and PEFC(18-22-23/03) certifications for the Sustainable Forest Management and the Impacts on Ecosystem Services and, consequently, generate Sustainability Credits.

As described above, **fragmented forest ownership represents a major barrier to the implementation of Sustainable Forest Management (SFM)** and, consequently, to the adoption of measures aimed at improving forest resilience to climate-related hazards and maintaining forest protective functions.

In this context, **forest property aggregation is considered an enabling condition for climate adaptation.** The indicators presented below quantify the potential spatial extent of coordinated forest management as an intermediate step towards the implementation of SFM. They therefore provide an indirect indication of adaptation potential, rather than a direct measure of environmental performance or climate risk reduction.

| **Dimension**                             | **Indicator(s)**                                                | **Unit** | **Purpose**                                                               |
| ----------------------------------------- | --------------------------------------------------------------- | -------- | ------------------------------------------------------------------------- |
| Forest property fragmentation             | Total registered area                                           | ha       | Define the reference area for the aggregation analysis..                  |
| Potential forest property aggregation     | Total area of potentially aggregable clusters                   | ha       | Quantify the area potentially suitable for coordinated forest management. |
| Potential forest property aggregation (%) | Share of registered area within potentially aggregable clusters | %        | Evaluate the potential extent of forest property aggregation.             |

_Table 3 – Key indicators for the comparison between the baseline (Step 3) and the aggregation scenario (Step 4)._

#### Data sources and tools.

| **DATA TYPE**                                                                                                                                                                                                                                                                                                                       | **SOURCE**                                                                                                                                                                                                                       | **ROLE IN WORKFLOW**                                                                                                                                  | **OPEN/EU ALTERNATIVE**                                                                                                                                                                                                                                                      |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Cadastral parcels (cadastral map: sheet, parcel, geometry)                                                                                                                                                                                                                                                                          | [Italian Cadastral Geoportal – Italian Revenue Agency (Agenzia delle Entrate).](https://geoportale.cartografia.agenziaentrate.gov.it/age-inspire/srv/ita/catalog.search;jsessionid=AEE85D6A4949914583AB75058D4FA356.node2#/home) | Step 1: identifies each forest parcel and its legal boundaries, and allows geolocation on the map. Step 2: basis for the contiguous cluster analysis. | INSPIRE-compliant cadastral datasets accessible through the [European Data Porta](https://data.europa.eu/)l Coverage and vector data availability vary by country; parcel geometries can be obtained from the respective national cadastral authorities.                     |
| <p><a href="https://ambiente.regione.emilia-romagna.it/it/parchi-natura2000/foreste/pianificazione-forestale/assestamento-forestale/piani">Forest management plan</a><br><a href="https://ambiente.regione.emilia-romagna.it/it/parchi-natura2000/foreste/pianificazione-forestale/assestamento-forestale/piani">(</a>document)</p> | [Regional database of approved forest management plans – Emilia-Romagna Region.](https://ambiente.regione.emilia-romagna.it/it/parchi-natura2000/foreste/pianificazione-forestale/assestamento-forestale/piani)                  | Forest assessment and historical information on previous cuts                                                                                         | Regional source only, there is no EU-wide dataset.                                                                                                                                                                                                                           |
| Owner declarations (owner details, municipality, hectares, management orientation)                                                                                                                                                                                                                                                  | [HOME - forestsharing.it](https://www.forestsharing.it/)                                                                                                                                                                         | Step 1: registration and owner-stated intent.                                                                                                         | Owner-provided information collected through the Forest Sharing platform.                                                                                                                                                                                                    |
| Timber volume (median m³/ha per parcel)                                                                                                                                                                                                                                                                                             | [Timber volume map developed by the University of Florence (UNIFI) and Bluebiloba, based on the Italian National Forest Inventory (INFC) and satellite data.](https://www.inventarioforestale.org/it/)                           | Step 2: estimate of total volume per management unit.                                                                                                 | No open EU volume map. For forest extent and type, [Copernicus HRL Tree Cover and Forests](https://land.copernicus.eu/en/products/high-resolution-layer-forests-and-tree-cover). It provides Tree Cover Density, Dominant Leaf Type and Forest Type, at 10–100 m resolution. |
| [Land Use Database](https://data.arcadia-adaptation.eu/dataset/land-use-database)                                                                                                                                                                                                                                                   | [**Emilia-Romagna Region**](https://geoportale.regione.emilia-romagna.it/approfondimenti/database-uso-del-suolo) (land use vector coverage) adopting CORINE nomenclature                                                         | Step 2: land-use composition of the registered parcels                                                                                                | [CORINE Land Cover 2018 (Copernicus Land Monitoring Service)](https://land.copernicus.eu/en/products/corine-land-cover/clc2018). The full dataset or an area of interest can be downloaded. Use is free, with attribution to the Copernicus service required.                |
| LiDAR                                                                                                                                                                                                                                                                                                                               | [Regional Geoportal](https://geoportale.regione.emilia-romagna.it/) It provides digital terrain models (e.g. 5 m DTM) and runs a LiDAR acquisition programme, via downloads.                                                     | Optional: detailed terrain and forest assessment where the remote assessment is ambiguous.                                                            | Copernicus DEM - Global and European Digital Elevation Model [(open – raster 30m, 10m for selected users](https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/collections-description/COP-DEM)                                    |

_Table 4 – Data used in the workflow, local sources and open/EU alternatives for replication outside the study area._

| **Tool**                                                                                                                 | **Type**                                        | **Role in this workflow**                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| ------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [QGIS](https://qgis.org/download/)                                                                                       | Desktop GIS                                     | Data prep, mapping, resultsaration, results viewing.                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **Forest Sharing** (Bluebiloba s.r.l., [forestsharing.it](https://www.forestsharing.it))                                 | Online platform for forest property aggregation | Core tool of the workflow. It handles owner registration and the entry of cadastral data, and shows the registered properties on a map. It records the owner-stated management intent, supports the technical assessment and co-validation, and runs the analyses on the registered parcels (timber volume, road accessibility, land use, contiguous clusters). It also aggregates neighbouring properties, simplifies shared forest planning and monitors interventions. |
| [Giannetti et al. (2023) – Forest Sharing® methodology](https://www.mdpi.com/2073-445X/12/3/521)                         | Open-access scientific documentation            | Describes the forest property characterisation and spatial analyses integrated into Forest Sharing. Provides a methodological reference for replicating Steps 1–3 using alternative GIS tools.                                                                                                                                                                                                                                                                            |
| [Secchi et al. (2026) – Spatial network analysis for forest owner aggregation](https://www.mdpi.com/2073-445X/15/8/1497) | Open-access scientific documentation            | Describes spatial aggregation algorithms implemented within Forest Sharing. Provides a methodological reference for independently replicating the cluster analysis presented in Step 4 using cadastral data and GIS-based network analysis.                                                                                                                                                                                                                               |

_Table 5 – Used tools and role in the workflow._

Although the analytical workflow presented in this tutorial is implemented within the Forest Sharing platform, its underlying methodology can be replicated independently in other European regions using local cadastral and forest datasets and open-source GIS tools. The scientific publications referenced in Table 5 provide methodological guidance for reproducing the main spatial analyses, including forest property characterisation and the identification of potential aggregation clusters. The implementation of coordinated forest management would additionally require the involvement of local forest owners and forestry professionals, taking into account the relevant national regulatory and institutional frameworks.

#### Methodology.

The registration to Forest sharing consists of entering the cadastral data and selecting the preferred management method for the forest property. The information provided will be verified by Forest Sharing technicians, who will stabilise if the management type chosen can fit to the property, based on the characteristics of the forest. The subscription to the platform does not imply immediate duty, but it represents the first voluntary step to show interest in aggregating with other forest owners to plan their properties. By creating a new profile account, P12-PTE can collect and coordinate several different small properties that can access basic forestry planning, once a minimum number of landowners and a certain quantity of total forest surface area are reached. Forest sharing represents a suitable tool for the aggregation of small properties to face the high economic expenses required to plan their forests.

The workflow follows four steps. The first two describe how forest properties are registered and analysed in Forest Sharing. Annex 1 shows the baseline and the aggregation potential for a scenario testing.

![](../../.gitbook/assets/er-lab2-forest-sharing_image3.png)

_Figure 2 - The interface of Forest Sharing www.forestsharing.it_

##### Step 1 - Data acquisition and preparation

Registration to Forest Sharing consists of entering the cadastral data and selecting the preferred management method for the forest property. Subscription implies no immediate duty. It is the first voluntary step towards aggregating with other forest owners to plan their properties.

**1. Sign up.** New users create a profile account (Figure 3).

![](../../.gitbook/assets/er-lab2-forest-sharing_image4.png)

_Figure 3 - Sign In and Sign Up Interface for New Users_

\*\*2. Owners self-registration.\
\*\*Owners register their asset using standardised identifying data: administrative unit (municipality), cadastral sheet and parcel number (Figure 4). To avoid excluding owners with incomplete records, the process:

* accepts partial or approximate registration (e.g., general location plus estimated size) as a valid entry point;
* offers an assisted-lookup service, for a nominal fee, to retrieve missing official records on the owner's behalf;
* sets no minimum size or quality threshold for eligibility.

![](../../.gitbook/assets/er-lab2-forest-sharing_image5.png)

_Figure 4 - Interface for registering woodland/forest plot._

**3. Owner-stated intent.**\
Each participant declares a preferred management orientation (up to two choices): productive, protective, public-use, recreational, conservation, or "don't know" (Figure 5). The orientation is expressed by the owner, not imposed top-down, and the options can be combined.\
The available options are listed below:

_Productive compartment_ = identifies all the operations and interventions that lead to the production of wood assortments (timber beams, poles, roundwood for construction, packaging, firewood, pellets, wood chips, charcoal) or secondary forest products (i.e. chestnuts). The interventions aim to maximize production and revenue while complying with the highest standards of sustainable management. Productivity depends on species, silvicultural system (coppice or high forest), treatment, and site fertility. Bluebiloba, through Forest Sharing, handles the authorization procedure and manages relationships with purchasing companies, retaining a share of the revenue as compensation for the service.

_Protective compartment_ = includes activities aimed at maintaining a forest with a protective function. Protective forests defend the territory against landslides, floods, and avalanches. The interventions aim to preserve the standing timber and to promote restoration and prevention measures, including through naturalistic engineering techniques. These activities are carried out only when economic resources are available, including through Rural Development Programs (PSR), European funding, donations, or scientific projects. The owner's compensation takes the form of environmental benefit, while any revenues are retained by Bluebiloba as reimbursement of expenses for managing the service.

_Public-use compartment_ = concerns activities that make the forest usable for hiking, trekking, trail running, and other outdoor activities. It enhances the sensory and scenic aspects of the forest as a place for leisure and entertainment. Interventions are carried out if economic resources are secured, including through RDP funds or donations. The benefit for the owner is having a well-maintained, attractive forest, which can generate indirect advantages (tourism, environmental education). Any revenues from cross-cutting activities are reinvested to improve the forest's usability, net of the fee for the Forest Sharing service.

_Recreational compartment_ = includes activities involving the construction of recreational structures in the forest, such as adventure parks or lift facilities for downhill mountain biking. The structures can be managed directly by the owner or by third parties (associations, cooperatives). Interventions are carried out only if economic resources are available, including through European funds or dedicated projects. Revenues from management belong to the entity administering the structures, while any income from cross-cutting activities is retained by Bluebiloba as reimbursement of expenses for the service.

_Conservation compartment_ = concerns activities for maintaining and enhancing the biodiversity and ecological complexity of the forest. The interventions aim to improve the stability and resilience of the standing timber against extreme events (wind, fires, storms). They are carried out only if economic resources are available, with the possibility of accessing RDP funds, European funding, or scientific projects. The owner's compensation consists of the environmental benefit of a well-preserved forest. Any revenues from sustainable productive activities are retained by Bluebiloba as reimbursement of expenses for management.

_Don’t know_ = option for owners who have not yet decided on the most suitable type of management. It allows for a subsequent assessment of the forest's potential and opportunities for enhancement, with the technical support of Forest Sharing.

![](../../.gitbook/assets/er-lab2-forest-sharing_image6.png)

_Figure 5 - Management selection interface._

**4. Cadastral data.** The owner enters code, sheet, parcel and hectares (Figure 6).

![](../../.gitbook/assets/er-lab2-forest-sharing_image7.png)

_Figure 6 - Interface of cadastral data required with example._

**5. Visualisation.** Registered properties are listed in the menu and, if cadastral documents were attached, shown on a map with their hectares and declared intents (Figures 7–8).

![](../../.gitbook/assets/er-lab2-forest-sharing_image8.png)

_Figure 7 - Visualisation interface of forest properties with examples._

![](../../.gitbook/assets/er-lab2-forest-sharing_image9.png)

_Figure 8 - Interface of map and details of forest properties with examples._

_GIS-based data preparation_\*\*.\*\*

Forest Sharing handles spatial data preparation internally, without requiring GIS skills from the forest owner. For users interested in replicating the methodology independently of the platform, Annex 2 proposes a possible GIS-based data preparation workflow, reconstructed from the available scientific and technical documentation. This alternative workflow has not been tested within the present case study. Users are strongly encouraged to consult the referenced documentation, critically review the proposed operations and test their implementation using locally available datasets.

##### Step 2 - Model or analysis setup

The registered parcels are processed in Forest Sharing, which runs several analyses using pre-processed layers.

1. **Technical assessment and co-validation.** A multidisciplinary team evaluates each asset against objective criteria: type, extent, age and condition, accessibility, and environmental and site conditions. It combines:
   * remote assessment (satellite and remote-sensing data) for broad, low-cost coverage;
   * targeted on-site verification (field visits, drone surveys) for higher-value or ambiguous cases.

The declared intent from Step 1 is then reconciled with the technical assessment through dialogue with the owner, producing a jointly validated management plan.

2. **Gis-based analyses.**

* **Timber volume.** The timber volume map was developed by UNIFI and Bluebiloba from National Forest Inventory and satellite data. The platform extracts the median volume per hectare for each parcel and multiplies it by the parcel area to estimate total volume.
* **Road accessibility.** The distance from each parcel to the nearest road is calculated from OpenStreetMap data. Road conditions cannot be determined, so values are indicative only. Distances are reclassified into seven classes, from class 1 (best) to class 7 (worst): 0–10 m, 10–50 m, 50–150 m, 150–300 m, 300–600 m, 600–1000 m, over 1000 m.
* **Land use.** The land-use composition of the registered parcels is derived from a land-cover classification (Corine-type codes).
* **Contiguous clusters.** A geographic analysis identifies continuous aggregation clusters, to check the criteria required for national calls for proposals under the National Forestry Strategy.

The four spatial analyses described above are integrated into the Forest Sharing platform. To support methodological transferability, Annex 2 proposes a possible alternative implementation using standard GIS tools, based on a review of the available scientific publications and technical documentation. This proposed workflow has not been independently tested or validated within the present case study and should therefore be considered a starting point for further experimentation. Users are strongly encouraged to consult the original references, critically reconstruct the analytical procedures, select appropriate datasets and parameters, and test and verify the resulting analyses in their specific geographical context.

![](../../.gitbook/assets/er-lab2-forest-sharing_image10.jpg)

![](../../.gitbook/assets/er-lab2-forest-sharing_image11.jpg)

_Figure x - Fagus sylvatica with aged coppice management._

![](../../.gitbook/assets/er-lab2-forest-sharing_image12.jpg)

![](../../.gitbook/assets/er-lab2-forest-sharing_image13.jpg)

_Figure x - Fagus sylvatica with high forest management._

Aggregating properties with similar qualitative characteristics is a key step in making forest planning both effective and manageable. The qualitative analysis carried out by the forestry technician (considering species composition, age, management type, owner intent, historical conditions, protected areas and species of conservation interest) makes it possible to identify forest stands that, although physically separate, share the same ecological and management profile. As shown inFigure x, _Fagus sylvatica_ with aged coppice management and Figure x _Fagus sylvatica_ with high forest management, two stands located on non-contiguous cadastral parcels can display the same vegetation structure and be subject to the same declared owner intent. Since these parcels would be managed in the same way, they can be grouped into a single cluster and treated uniformly within the management plan. Clustering thus reduces planning complexity and costs, and ensures consistent silvicultural prescriptions. It also allows small, fragmented properties to be managed as a larger functional unit, which improves the overall coherence and efficiency of forest management.

3. **Access to collective funding.** Participants can jointly access grants, subsidies and EU or regional programmes that small owners typically cannot pursue alone, by aggregating applications or forming consortia through the platform.

Forest Sharing provides various support tools. These include detailed video tutorials that guide users step by step through registration and data entry, as well as an FAQ (Frequently Asked Questions) section that answers the most common questions. The aim of these tools is to make the user experience simpler and more intuitive, reducing any operational difficulties and ensuring correct use of the platform's features.

![](../../.gitbook/assets/er-lab2-forest-sharing_image14.png)

_Figure 9 - FAQ section of Forest Sharing online platform._

**Disclaimer.**

Forest owner aggregation can facilitate access to grants, subsidies and European, national or regional funding programmes that may be difficult for small forest owners to access individually. Although Forest Sharing supports this process, collective applications can also be pursued independently of the platform through forest owner associations, cooperatives, consortia or other forms of collective management, subject to the applicable regulatory framework and funding eligibility criteria. However, the use of Forest Sharing significantly lowers the cost of forest management planning, since grouping similar properties into clusters allows a single management plan to be prepared for many owners. The platform also enables groups, such as the certification group of P12-PTE to access group certification schemes, which would be too costly and complex for individual small owners. Group certification, in turn, opens the way to the subsequent generation of credits, turning aggregated management into a concrete source of additional value for forest owners.

##### Step 3 - Baseline analysis example (ANTE)

The Annex 1 example data characterise the initial situation of the registered properties and define the reference area used by the indicators in Table 3.

* **Total registered area.** Eight management units (A–H), comprising 1,139 cadastral parcels, are registered, with a reported total area of 440.46 ha. Units vary widely in size: A is the largest (253 ha) and H the smallest (1.71 ha). The total registered area represents the reference area for the calculation of the aggregation indicators in Step 4.
* **Total area of potentially aggregable clusters.** Not evaluated in the baseline condition. The indicator is calculated in Step 4.
* **Share of registered area within potentially aggregable clusters.** Not evaluated in the baseline condition. The indicator is calculated in Step 4.

![](../../.gitbook/assets/er-lab2-forest-sharing_image15.png)

_Figure x - Land use of the registered parcels_

#####

##### Step 4 - NbS scenario testing (POST, ex-ante)

This step assesses the potential of forest aggregation as a Nature-based Solution, using the clusters identified in Annex Table 4. The scenario asks which surfaces could move to coordinated management and which are still too fragmented to do so.

* **Cluster 1** (111.24 ha) is the largest continuous block, about 46% of the total in Table 4. It has the greatest potential for shared planning.
* **Clusters 3, 4 and 8** (24.31, 50.87 and 15.61 ha) are mid-sized. Together with Cluster 1, these four clusters cover about 202 ha.
* **Clusters 2, 5, 6 and 7** (4.63, 12.05, 8.26, 9.88 ha) are small, and might need further aggregation with neighbouring owners.
* **Cluster 9** (5.89 ha) is not aggregated and remains isolated.

Based on the cluster areas reported in Annex 1, Table 4, the indicators defined in Table 3 are calculated as follows:

**Total registered area:** 440.06 ha (unchanged from the baseline).

**Total area of potentially aggregable clusters:** the sum of the areas of clusters 1–8 corresponds to 236.85 ha.

**Share of registered area within potentially aggregable clusters:** (236.85 / 440.06) × 100 = 53.8%.

These results are provisional. The detailed calculation procedure and the limitations associated with the available data are described in Annex 2.

The POST scenario represents a hypothetical aggregation scenario based on the spatial analyses of the registered parcels. It is not a direct measure of climate risk reduction.

The indicators in Table 3 quantify the area and the share of registered properties that could potentially be brought under coordinated management, as a precondition for shared planning and the implementation of Sustainable Forest Management (SFM).

The actual effects on forest resilience to extreme weather events, the protective functions of forests and the potential generation and permanence of Sustainability Credits will depend on whether aggregation is realised and on the management interventions subsequently implemented. These effects should be assessed through monitoring after implementation.

#### Bonus section: Sample data and analytical results

A [downloadable data package](https://drive.google.com/file/d/1ZoCT7BfUwr3WnvsF-OB3aq-f9VHJSWWe/view?usp=sharing) is provided to complement the worked example presented in Annex 1. It contains four editable tables in OpenDocument Spreadsheet (ODS) format, together with a README describing their contents and interpretation.

The available tables include:

* Registered management units, number of parcels and registered areas.
* Estimated timber volumes by management unit.
* Land-use composition of the registered properties.
* Areas of potentially aggregable clusters.

These datasets allow users to explore the analytical results and reproduce the calculations of the aggregation indicators defined in Table 3, following the guidance provided in Steps 3 and 4 of Annex 2, once the consistency of the reported totals has been verified.

The package currently contains aggregated tabular results rather than the original geospatial input datasets. Therefore, it does not allow users to reproduce the complete spatial analysis independently.

For further experimentation with the proposed GIS-based workflow, users are encouraged to consult **Annex 2**, the scientific and technical references provided therein, and the data sources listed in Table 4. Cadastral data associated with the participating forest owners are not included for confidentiality reasons.

#### ANNEX 1

This annex presents a **set of example data and analytical results** obtained using the Forest Shring platform, complementing the methodology described in Steps 1–4 of the tutorial.

The tables provide information on the **registered forest properties, their spatial extent, estimated timber volume, land-use composition and potential aggregation into contiguous clusters.** These results support the characterisation of the b**aseline conditions and the assessment of forest property aggregation potential** through the indicators defined in Table 3.

1. **Registration**

|                 |                     |          |
| --------------- | ------------------- | -------- |
| Management unit | N° forestry parcels | Total ha |
| A               | 546                 | 253,0    |
| B               | 268                 | 96,9     |
| C               | 77                  | 37,3     |
| D               | 116                 | 23,9     |
| E               | 26                  | 11,6     |
| F               | 88                  | 11,3     |
| G               | 12                  | 4,35     |
| H               | 6                   | 1,71     |
| Total           | 1139                | 440,06   |

_Table 1 - Management units registered on the platform and total hectares._

2. **Analysis**

The platform allows several types of analysis on the entered parcels, starting from appropriately processed pre-existing layers. In particular, using the timber volume map, developed through joint research by UNIFI and Bluebiloba using National Forest Inventory data and satellite data, it is possible to extract the median volume per hectare for each parcel. This value is then multiplied by the parcel's area to obtain an estimate of the total volume. Table 2 shows the value for each individual management unit.

|                 |                          |                     |                        |
| --------------- | ------------------------ | ------------------- | ---------------------- |
| Management unit | Total timber volume (m³) | Total ha registered | Average volume (m³/ha) |
| A               | 43957                    | 253                 | 173,7                  |
| B               | 13599                    | 96,9                | 140,3                  |
| C               | 5125                     | 37,3                | 137,4                  |
| D               | 2085                     | 23,9                | 87,2                   |
| E               | 1092                     | 11,6                | 94,1                   |
| F               | 825                      | 11,3                | 73,0                   |
| G               | 292                      | 4,35                | 67,1                   |
| H               | 230                      | 1,71                | 134,5                  |
| Total           | 67205                    | 440,06              | 152,7                  |

_Table 2 - Estimated total timber volume per MU, based on the entered parcels, entered hectares, and average value per MU._

Based on OpenStreetMap data, the distance to the nearest road is calculated for each parcel. Road conditions cannot be determined, so the value should be considered indicative only. Accessibility is then classified into seven classes, where class 1 represents the best accessibility and class 7 the worst. The distances are reclassified according to the following intervals:

0–10 m → classe 1

10–50 m → classe 2

50–150 m → classe 3

150–300 m → classe 4

300–600 m → classe 5

600–1000 m → classe 6

over 1000 m → classe 7.

The platform also analyzes land use in the reference region and finds that the entered parcels are predominantly broadleaf forests, which make up 44.1% of the total area (Table 3).

|               |                                                                                        |              |
| ------------- | -------------------------------------------------------------------------------------- | ------------ |
| Land use type | Description                                                                            | % of surface |
| 311           | Broadleaf forests                                                                      | 44,11        |
| 321           | Natural grasslands and pastures                                                        | 18,71        |
| 231           | Permanent meadows                                                                      | 10,21        |
| 333           | Sparsely vegetated areas                                                               | 7,50         |
| 313           | Mixed coniferous and broad-leaved forests                                              | 5,30         |
| 332           | Bare rocks, cliffs, crags and outcrops                                                 | 4,85         |
| 210           | Arable land                                                                            | 3,28         |
| 312           | Coniferous forests                                                                     | 2,26         |
| 324           | Transitional woodland-shrub                                                            | 1,13         |
| 243           | Land principally occupied by agriculture, with significant areas of natural vegetation | 1,05         |
| 122           | Road and rail networks and associated infrastructure                                   | 0,74         |
| 112           | Discontinuous sparse residential fabric                                                | 0,28         |
| 241           | Annual crops associated with permanent crops                                           | 0,20         |
| 322           | Moors and heathland / scrub                                                            | 0,19         |
| 242           | Complex cultivation patterns                                                           | 0,09         |
| 512           | Lagoons                                                                                | 0,04         |
| 141           | Green urban areas                                                                      | 0,02         |
| 223           | Olive groves                                                                           | 0,02         |
| 121           | Industrial, commercial and public/private service areas (power plant, substation)      | 0,01         |
| 111           | Continuous urban fabric                                                                | 0,01         |

_Table 3 - Land use typology for the forestry parcels registered._

Through a geographic analysis, the platform makes it possible to identify continuous aggregation clusters, with the aim of assessing any criteria required to take part in national calls for proposals funded under the National Forestry Strategy.

With the given data, total areas of continuous aggregation clusters are shown in Table 4.

|                  |          |
| ---------------- | -------- |
| Cluster n°       | Hectares |
| 1                | 111.24   |
| 2                | 4.63     |
| 3                | 24.31    |
| 4                | 50.87    |
| 5                | 12.05    |
| 6                | 8.26     |
| 7                | 9.88     |
| 8                | 15.61    |
| 9 not aggregated | 5.89     |

_Table 4 - Total areas of continuous aggregation clusters._

#### ANNEX2 - Replicating the Forest Sharing spatial analyses in a GIS environment, proposed workflow

This annex complements Steps 1–4 of the tutorial. It proposes a possible independent GIS implementation, reconstructed from the available scientific and technical documentation, and illustrates the calculation of the indicators in Table 3 using the example results in Annex 1. The alternative GIS workflow has not been independently tested or validated within Lab 2. Users are strongly encouraged to consult the original references ( see Table 5 ), critically review the proposed operations, adapt the data and parameters, and test and verify the results in their own geographical context.

**Step 1 – Data acquisition and preparation**

**1. Identify cadastral parcels.** Obtain vector parcel boundaries from the relevant cadastral authority and prepare a registration table with municipality, sheet and parcel identifiers (or the national equivalent). In QGIS, construct a common text key, preserving leading zeros, and use Join attributes by field value to match records to polygons. Review unmatched or ambiguous records; approximate registrations cannot enter parcel-level analysis until boundaries are resolved.

**2. Associate owner and management information.** Assign a stable parcel ID and a pseudonymous owner ID; attach declared management preferences and management-unit ID where available. Check duplicates and co-ownership separately to avoid double-counting area. Keep personal information outside the analytical dataset. Unresolved ownership must be flagged rather than interpreted as shared ownership.

**3. Harmonise and validate geometry.** Use Reproject layer to transform vector datasets into a suitable local projected Coordinate Reference System (CRS) in metres. Choose a locally appropriate CRS for other regions. Run Check validity and Fix geometries, retain non-empty polygonal features, and inspect duplicates and overlaps before analysis. Keep multipart parcels linked to their original IDs.

**4. Calculate area and representative locations.** Use Field calculator with area($geometry) / 10000 in a projected CRS with metre units to obtain planar hectares. Generate Point on surface for the point-based aggregation method, retaining the parcel ID. Generate a separate Centroids layer if required for road accessibility. Do not substitute the two point types without documenting the change.

**5. Prepare thematic data.** Acquire the growing stock volume raster, land-cover map and road network described in Table 4. Check units, dates, class codes, resolution, coverage and missing values. Reproject or align layers as needed; preserve categorical values with nearest-neighbour resampling. Select relevant road types and retain roads beyond parcel boundaries to avoid biased nearest-distance calculations.

**Output.** A validated parcel polygon layer, associated registration attributes and optional point layers, plus prepared thematic inputs. Store the layers in a GeoPackage and retain raster files and metadata separately. Record data sources, CRS, area definition and unresolved records.

![](../../.gitbook/assets/er-lab2-forest-sharing_image16.png)

**Technical references:** [Forest Sharing – How it works](https://www.forestsharing.it/come-funziona/) | [Secchi et al. (2026), §2.1](https://doi.org/10.3390/land15081497) | [QGIS – Vector general](https://docs.qgis.org/3.44/en/docs/user_manual/processing_algs/qgis/vectorgeneral.html) | [QGIS – Vector geometry](https://docs.qgis.org/3.44/en/docs/user_manual/processing_algs/qgis/vectorgeometry.html) | [QGIS – Field calculator](https://docs.qgis.org/3.44/en/docs/user_manual/working_with_vector/field_calculator.html)

**Step 2 – Spatial analyses**

1\. Timber volume

**Inputs.** Cadastral polygons and a growing stock volume (GSV) raster in m³/ha, such as the inventory- and satellite-derived map described in Step 2.

**GIS procedure.** Run QGIS Zonal statistics with the parcel layer as zones and the GSV raster as input. Select the median statistic. Calculate area in hectares and multiply the median by the reference area: V = median(GSV) × A. Preserve missing values and check valid raster coverage; use the same forest or parcel area definition as the case study.

**Output.** Median GSV (m³/ha) and estimated standing timber volume (m³) per parcel; sum volumes by management unit if required.

![](../../.gitbook/assets/er-lab2-forest-sharing_image17.png)

Figure A2.1 – Raster-based timber volume estimation (original schematic).

**Methodological note.** The 2023 publication describes an analogous zonal approach using mean GEDI biomass density (Mg/ha), not the median GSV estimator in this tutorial. Biomass is not interchangeable with timber volume.

**Technical references:** [Giannetti et al. (2023), §2.2.2](https://www.mdpi.com/2073-445X/12/3/521) | [QGIS – Zonal statistics](https://doc.qgis.org/3.44/en/docs/user_manual/processing_algs/qgis/rasteranalysis.html#zonal-statistics)

2\. Road accessibility

**Inputs.** Cadastral polygons and an OpenStreetMap road network in vector line format. Select road types consistently with the intended management operations.

**GIS procedure.** Generate parcel centroids (as described by Giannetti et al., 2023). Run Shortest line between features from the centroid layer to the road layer, selecting the nearest point on the destination feature and one neighbour. Retain the distance in metres, join it back by parcel ID and classify it as follows:

Class 1: 0–10 m; 2: >10–50 m; 3: >50–150 m; 4: >150–300 m; 5: >300–600 m; 6: >600–1,000 m; 7: >1,000 m. This boundary convention avoids overlapping classes.

![](../../.gitbook/assets/er-lab2-forest-sharing_image18.png)

Figure A2.2 – Straight-line distance to the road network (original schematic).

**Output and limitations.** Distance and accessibility class per parcel. This indicator measures geometric proximity, not travel distance, road condition, slope or operational feasibility. Confirm the distance origin and road filters used in the Lab 2 example.

**Technical references:** [Giannetti et al. (2023), §§2.1.2, 2.2.2](https://www.mdpi.com/2073-445X/12/3/521) | [OpenStreetMap](https://www.openstreetmap.org/) | [QGIS – Shortest line](https://doc.qgis.org/3.44/en/docs/user_manual/processing_algs/qgis/vectoranalysis.html#shortest-line-between-features)

3\. Land use

**Inputs and procedure.** Overlay the parcel polygons with a compatible land-cover dataset. The 2023 study used Italian CORINE Land Cover Level IV. For a vector map, use Intersection, recalculate fragment areas and aggregate by parcel ID and land-cover code. For a categorical raster, use Zonal histogram and convert counts into approximate areas using pixel area in a suitable projected CRS.

![](../../.gitbook/assets/er-lab2-forest-sharing_image19.png)

Figure A2.3 – Land-cover composition within a parcel (original schematic).

**Output.** Area by class (ha) and share (%) = class area / analysed area × 100. Report unmapped areas separately and use a consistent denominator. Verify the actual map and classification level used in Lab 2.

**Technical references:** [Giannetti et al. (2023), §2.1.4](https://www.mdpi.com/2073-445X/12/3/521) | [QGIS – Intersection](https://doc.qgis.org/3.44/en/docs/user_manual/processing_algs/qgis/vectoroverlay.html#intersection) | [QGIS – Zonal histogram](https://doc.qgis.org/3.44/en/docs/user_manual/processing_algs/qgis/rasteranalysis.html#zonal-histogram)

4\. Contiguous clusters

**Inputs.** Validated parcel polygons, unique parcel IDs, owner IDs where available, and a defined area basis (registered or forest-only area).

**GIS procedure.** Represent parcels as nodes of an undirected graph and define edges using one of the spatial relationship models described by Secchi et al. (2026): strict topological adjacency, minimum polygon-to-polygon distance, or distance between internal representative points. For strict adjacency, identify touching parcels through a spatial join and specify whether point-only contacts are accepted. For proximity, retain pairs within a selected distance threshold. In QGIS, internal points can be generated using Point on surface; spatial pair generation and graph processing can also be implemented in Python.

![](../../.gitbook/assets/er-lab2-forest-sharing_image20.png)

Figure A2.4 – Parcel groups represented as connected graph components (original schematic).

**Cluster identification.** Find the connected components of the graph (e.g. NetworkX connected\_components), including isolated nodes. Assign each parcel a cluster ID, aggregate area and parcel counts, count distinct owners and map the resulting groups. Where polygons overlap, resolve duplication before summing areas. Apply explicit eligibility criteria and retain excluded or isolated parcels in the output.

**Parameter selection.** Secchi et al. tested distance thresholds of 50–1,000 m and used an eligibility threshold of at least 30 ha of forest and two owners. These are research parameters, not established settings for the Lab 2 case. Select locally relevant criteria and test sensitivity to distance and area thresholds.

**Output and interpretation.** A map and summary table of candidate clusters, their areas, parcel counts and ownership composition. Calculate the share of registered area within eligible clusters using a consistent denominator. This is an ex ante screening of aggregation potential, not a direct estimate of climate risk reduction or proof of owner agreement.

**Technical references:** [Secchi et al. (2026)](https://www.mdpi.com/2073-445X/15/8/1497) | [QGIS – Vector analysis](https://doc.qgis.org/3.44/en/docs/user_manual/processing_algs/qgis/vectoranalysis.html) | [NetworkX – Connected components](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.components.connected_components.html)

**Step 3 – Baseline analysis (ANTE)**

The baseline establishes the reference area and characterises the registered properties. The first indicator in Table 3 is the total registered area; timber volume, land use and road accessibility are supporting variables for forest management planning, rather than direct indicators of aggregation potential.

1\. Total registered area (ha)

Use the validated parcel layer from Step 1. Retain unique parcel IDs, resolve duplicate or overlapping geometries, and calculate the area in hectares in a suitable projected CRS. Aggregate the area by management unit, then across the registered parcels (QGIS Field calculator and Statistics by categories).

A\_tot = Σ A\_i, for i = 1,…,N, where A\_i is the area of registered parcel i (ha) and N is the number of unique registered parcels. Use the full registered area, including non-forest land, consistently in both numerator and denominator unless a forest-only analysis is explicitly defined.

The case study includes 1,139 registered parcels distributed across eight management units. For consistency with Step 3 of the main tutorial, a total registered area of 440.06 ha is provisionally adopted as the reference area for the calculation of the aggregation indicators. This value should be confirmed against the management-unit areas reported in Annex 1.

2\. Baseline interpretation

The initial registration of separate management units does not establish that no coordinated management exists. The area and share of potentially aggregable clusters are not separately evaluated for the ANTE condition in the available example. Report them as not evaluated (NE), rather than assuming zero. An actual before/after comparison would require evidence of the initial and proposed management arrangements under a common definition.

3\. Supporting calculations

Summarise parcel timber volumes by management unit, calculate land-cover shares and tabulate the number or area of parcels by road-accessibility class using the outputs of Step 2. These descriptive statistics help assess the suitability of subsequent management interventions; they do not enter the aggregation-rate formula directly.

**Step 4 – NbS scenario testing (POST, ex ante)**

Use the cluster IDs derived from the fourth spatial analysis in Step 2. Select candidate clusters using explicitly documented connectivity and eligibility criteria. This is a hypothetical coordinated-management scenario on the existing parcel geometry, not evidence of completed aggregation or a simulated reduction in climate risk.

1\. Total area of potentially aggregable clusters (ha)

Join cluster IDs and eligibility flags to the parcel layer, retain eligible clusters and sum the non-duplicated parcel areas by cluster. In QGIS, use Statistics by categories or Aggregate; Dissolve by cluster ID can support mapping and area checks. Where proximity rather than strict adjacency is used, do not include the intervening gaps in the area calculation.

A\_agg = Σ A\_cluster,j, for j = 1,…,M, where M is the number of eligible candidate clusters. Annex 1, Table 4 lists clusters 1–8 as potentially aggregable:

A\_agg = 111.24 + 4.63 + 24.31 + 50.87 + 12.05 + 8.26 + 9.88 + 15.61 = 236.85 ha.

2\. Share of registered area within potentially aggregable clusters (%)

I\_agg = 100 × A\_agg / A\_tot = 100 × 236.85 / 440.06 = 53.82% (approximately 53.8%).

The denominator must refer to the same registered parcel population and area definition as the numerator. The result remains provisional pending confirmation of the reference area, cluster eligibility and area balance.

3\. Area balance and verification

Annex 1 reports a further 5.89 ha as isolated (cluster 9). The listed clusters account for 242.74 ha; therefore, 440.06 − 242.74 = 197.32 ha remain unaccounted for in the cluster table.

Further clarification is required to establish whether these areas were excluded from the aggregation analysis, did not meet the eligibility criteria, or were not included in the reported results.

The exact connectivity criteria, distance thresholds (if applicable), minimum area and ownership requirements used in Lab 2 should also be confirmed. The thresholds reported in the scientific literature are not assumed to apply to this case study.

Summary of indicators and interpretation

The table below links the three updated indicators in Table 3 to the calculation steps and the available example results. All figures are provisional and based on the reported Annex 1 values.

|                                                                 |          |                   |                           |
| --------------------------------------------------------------- | -------- | ----------------- | ------------------------- |
| **Indicator**                                                   | **Unit** | **Step 3 – ANTE** | **Step 4 – POST ex ante** |
| Total registered area                                           | ha       | 440.06\*          | 440.06\* (unchanged)      |
| Total area of potentially aggregable clusters                   | ha       | NE                | 236.85\*                  |
| Share of registered area within potentially aggregable clusters | %        | NE                | 53.8\*                    |

\* Provisional example values; NE = not evaluated. The unchanged reference area is not a measure of realised management. No change from zero is inferred.

Role of the indicators

The aggregation analysis is an intermediate step towards coordinated forest planning. It identifies areas where joint management could become more feasible, potentially enabling collective funding, certification and sustainability credits. The actual implementation of sustainable forest management and its environmental benefits require owner agreement, management plans, interventions and subsequent monitoring. These indicators quantify potential implementation, not climate-risk reduction.

Recommended GIS outputs for independent testing

Retain the validated parcel dataset, the cluster ID and eligibility fields, a map of candidate and isolated parcels, a complete area-balance table and the three indicator values. Document the source data, area basis, graph parameters, eligibility rules and any excluded records. Compare alternative parameter settings and verify the results against the original documentation before applying the workflow operationally.

**Technical references:** [Forest Sharing – How it works](https://www.forestsharing.it/come-funziona/) | [QGIS Processing Toolbox](https://doc.qgis.org/3.44/en/docs/user_manual/processing_algs/index.html)

[Giannetti et al. (2023)](https://www.mdpi.com/2073-445X/12/3/521) | [Secchi et al. (2026)](https://www.mdpi.com/2073-445X/15/8/1497)
