## GIS & BIM Integration for AEC Projects

Building Information Modeling (BIM) is a digital representation of physical and functional characteristics of places, aiding decision-making throughout the construction project's lifecycle. Integration between BIM, Computer-Aided Design (CAD), and Geographic Information Systems (GIS) in the Architecture, Engineering, and Construction (AEC) industry is vital.

* Design phase: integrating BIM, CAD, and GIS allows for holistic consideration of natural and built environments, enhancing decision-making. For instance, analysing shadow patterns using spatial data can optimize building orientation for improved energy efficiency.

* Construction phase: leveraging drone imagery aids in real-time data capture can be used for proactive issue resolution and resource optimisation.

* Operational phase: the digital twin provided by BIM and GIS supports efficient asset management, enabling predictive maintenance and facility optimisation.

Ultimately, the integrated BIM, CAD, and GIS approach delivers a digital twin, empowering smart asset management and ensuring sustainable infrastructure development. Click [here](https://www.esri.com/arcgis-blog/products/arcgis-pro/aec/gis-bim-the-benefits-of-integration/) to know more.

In this guide you will learn fundamental concepts to get started with BIM and GIS Integration & Solutions for AEC Projects. The content used here is part of [Esri MOOC Transform AEC Projects with GIS and BIM (2024)](https://www.esri.com/training/catalog/6257059de00e450c2a24e4e7/transform-aec-projects-with-gis-and-bim/) and other supplementary sources (see full sources in the end of this page). 

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/99e157ed-ad95-4312-a991-cdcf06a6468f)
> _Source:_ https://esriaustralia.com.au/digital-twins


## Georeferencing a BIM file in ArcGIS Pro

Georeferencing BIM data ensures its accurate placement on Earth within GIS software like ArcGIS Pro. Typically, AEC projects utilise a Local Coordinate system, often depicted by Cartesian coordinates (X, Y, Z) with a defined origin point. While Autodesk’s Revit files may contain geographic coordinates, they may alternatively rely solely on these local coordinate systems. In instances where geographic coordinates are absent, manual georeferencing to a recognised geospatial coordinate system becomes necessary for proper integration with GIS. Thus, ensuring BIM data is georeferenced to its correct location on Earth is vital for seamless integration and accurate spatial analysis.

ArcGIS Pro supports BIM design files from Industry Foundation Classes .ifc and Autodesk Revit (.rvt) files as ArcGIS BIM file workspaces.

ArcGIS Pro interprets BIM files as an ArcGIS workspace comprising feature classes, termed a _BIM file workspace_. The BIM file workspace is structured into feature datasets denoted by traditional construction disciplines, such as architectural, structural, electrical, mechanical, piping, and more. The complete BIM file workspace, or specific feature classes within it, can be integrated into an ArcGIS Pro map or scene. These feature classes are subsequently represented as individual feature layers.

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/b5b561d1-9090-489f-bdf7-21caa31f0b32)

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/d5694a05-7375-45c4-992b-b7bccbde8261)

To Georefrence a BIM file using ArcGIS Pro, two Revit files containing the building models will be used. The goal is to georeference them within their intended sites. To achieve this, it will be used a high-resolution 3D mesh of the urban area and surroundings.

* Create a local scene in ArcGIS Pro and add the highly detailed _3D mesh layer_ of the city center. This scene will show how these newly planned buildings will fit into the existing urban landscape.

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/c5a637f0-cdbe-41e5-873b-a6e53a943def)

* Check Scene coordinate system and use the same coordinate system to geolocate the building models.

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/36c16725-1969-404a-b0b2-14052276fba7)

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/58393cf6-6020-48c9-aa6e-9887aa0d495e)

* Open BIM file coordinate system properties to check if the file has no spatial reference system.

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/21acad8f-b7c5-4df1-97e2-9c8f07ba3d04)

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/fa29dcdb-f704-4a7f-b8f0-ba4c286b0de2)

* For geolocation, the building model requires coordinate system details and coordinate transformation information.
* Within Revit files, there exists a parameter named Geospatial Location. However, this information alone is insufficient for establishing the BIM model's geospatial position in ArcGIS Pro.
* Geospatial location information can be inspected from the BIM File Properties and aids in determining the BIM model's general location.
* It was observed that the Spatial Reference is set to Unknown Coordinate System, indicating a lack of defined geospatial coordinate system.
* Although it's possible to create BIM data with x,y coordinates corresponding to a defined geospatial coordinate system, a PRJ file containing Esri coordinate system definition is necessary for correct positioning in ArcGIS Pro, which is currently absent.
* The World File Transformation is set to No World File Transformation, confirming the absence of location information associated with the data.
* These values indicate the tower model lacks the necessary information for geolocation.
* Now that it's confirmed there's no spatial information linked to this BIM file, the next step is to apply location information to initiate the georeferencing process.
* In the File Properties dialog box, click the Validate Position tab.

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/78127e9e-62d4-4847-9ec1-c16a1d9f28b6)

* Since this scene utilizes the National Dutch coordinate system _RD New_, the same coordinate system will be assigned to the tower model. In the File Properties dialog box, under No Coordinate System Assigned, click Assign Coordinate System.

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/1a2e1a85-791b-4235-af14-36a8bd1598b4)

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/efa1175d-6cac-4adb-a2a5-8d5611b64035)

* A coordinate system has been assigned to the Revit file, but this alone might not provide adequate information for ArcGIS Pro to precisely position the model in its intended location.
* To approximate the model's final location, you can input a street address or another identifiable location, such as a city.
* In the File Properties dialog box, navigate to _The Extent Of The Model Is Not Within The Coordinate System's Area Of Use_ then select _Suggest Location_. In the subsequent Suggest Location dialog box, enter _Utrecht_ into the Search field.

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/7c0e0734-f61a-4c09-82ec-468218d3a13f)

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/6e563143-6360-4b79-bcc9-55de7c434b76)

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/9a9f78de-634b-4c81-9e5d-4fb4ea11fadf)

* Click on _Transform To Suggested Location_. You will find two options available for this action. You can select either one; both will execute the same function and apply the necessary transformation to your data.

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/63dd541b-1f19-4d04-88bd-69d093ed278c)

The File Properties dialog box should match the following graphic:

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/c585426b-35c6-4556-a0be-2344dd656c2e)

_It is important to ensure that the 3D scene and the digital model share the same coordinate system to prevent the need for on-the-fly data reprojection, which could otherwise slow down the scene display._

* Add the model to the scene to refine its geolocation (tip: add one single category for easier manipulation).

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/f91defcb-db5e-4b23-a3df-0bf18058e5e7)

* Relocate the building model to its intended position.

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/1a13853e-049c-4ddf-8468-e6f1b0d4d1ca)

* In the Contents pane, make sure the _Floors_ layer is chosen. Then, on the _BIM Data tab_, within the Alignment group, click on _Georeference_. From the _Georeference_ tab, in the _Prepare group_, click _Move_.

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/bdfbdeee-e3c7-4213-b569-9b7c34df31a7)

* Upon entering _Move_ mode in the scene, the building becomes cyan, and multi-axis direction arrows become visible.
* The blue and red arrows facilitate movement in the x and y (planar) directions along the scene's surface, while the green arrow facilitates vertical movement relative to the surface.
* When hovering over the blue arrow, observe the change in cursor shape. These arrows enable movement of the model along a single axis at a time.
* As the cursor moves over an arrow, the non-active arrows become transparent.
* Due to the restriction of moving the building along one axis at a time, multiple adjustments are necessary to accurately position it near its planned location, as depicted in the following graphic.

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/6c8ed736-abe0-4770-817b-d3ebb79a1fdd)

* Rotate the building model to align with the planned location. In the Georeference tab, in the Prepare group, click _Rotate_.

![rotate_building](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/53eecddb-4255-44e3-87af-baffd461d9b7)

* Adjust the model to match the correct height and width dimensions. Considering the planned building's height relative to the tower crane, scale the model accordingly to ensure accuracy. From the Georeference tab, in the Prepare group, click _Scale_.

* Each time a move, rotate, or scale operation is performed from the Georeference tab and the results are saved, the four points describing the coordinate transformation are overwritten.

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/7743efd1-83e4-49a4-b15b-6c6e5fdf6c45)

* Now that the geolocation information for the BIM has been updated, the architectural feature dataset tier map will be added to provide a more precise representation of the building model beyond just the floors layer. Since the coordinate reference system file (PRJ) and the 3D world file (WLD3) are linked to the entire BIM file rather than individual layers, any component of the Revit file—be it a single BIM feature dataset or the entire Revit file—will ensure the building model is geolocated accurately within the correct space.

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/0b4d3b7e-27fc-485f-9f47-c635809971dc)

* With the building model now accurately positioned and scaled to match its intended location, the next step involves generating a universal projection file. This file will serve as a template for aligning another building model that is to be added to the Utrecht scene.
* In the Contents pane, right-click Utrecht Scene and choose _Properties_ > _Coordinate Systems tab_ > Under _layers_ right-click _RD New_ > _Save As Projection File_ > save as a PRJ file in the same folder as the BIM files.

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/f0b21f69-c73e-4065-a82e-29e5afde5453)

> _To be identified as a universal projection file, it should be named esri_cad.prj and located in the same folder as other CAD or BIM files. When managing several CAD or BIM files covering the same area and stored together, employing a single universal projection file is more straightforward than managing individual coordinate system files for each file._

* Go to BIM Folder >  right-click _Blg_3.rvt _> choose Properties

* Under File Properties > click in _Reload The File Into ArcGIS Pro button_ > reload the File into ArcGIS Pro button to update the Revit file information > save project.

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/af35be17-043a-4747-b4d7-0d159d8b971e)

## Create Building Scene Layers

BIM Feature Datasets are composite layers that organises the BIM file workspace according to datasets, encompassing disciplines such as Architectural, Structural, Piping, Mechanical, and Electrical (within each discipline, the data is even further broken down by category).

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/0a1994bf-8ee2-46aa-bc85-f10574e8edf9)
>_BIM Feature Dataset Structure_

Within each dataset, there is a layer representing the BIM File [Multipatch](https://support.esri.com/en-us/gis-dictionary/multipatch) feature class. Converting a BIM file into a geodatabase serves various purposes including spatial analysis, data integration, geospatial visualisation, data management, and interoperability. Geodatabases offer enhanced visualisation options, enabling building data to be observed within its geographical context.

Building Scene Layers (BSL) are specialised data layers utilised in GIS 3D mapping applications to depict intricate building structures and features within a digital setting. BSL enables the storage, distribution, analysis, editing, updating, and configuration of 3D content in ArcGIS Online/Enterprise. Not only do they maintain data currency throughout the project's lifecycle, but they also provide project information accessibility to stakeholders, providing more real-world context with the natural environment. These stakeholders may possess varying levels of permission to interact with data within a shared repository, facilitating effective data management. Click [here](https://pro.arcgis.com/en/pro-app/latest/help/mapping/layer-properties/building-scene-layer-in-arcgis-pro.htm#ESRI_SECTION1_96CDAC4438D0461186A4BC30D1CCB36C) to read more.

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/80718a50-46c6-4060-a868-f9e98fcb1ea6)
>_Source: Esri MOOC – Transform ARC Projects with GIS and BIM_

One of the major advantages of integrating BIM with GIS is the linkage between these two environments. Through a connection to the Autodesk cloud environment, data can be directly accessed in ArcGIS Pro, ensuring access to the latest BIM data. Within the GIS framework, this data can be visualised alongside other contextual environmental information, aiding the project team in making informed decisions throughout the project lifecycle.

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/df37ad31-5988-490e-9073-d2197605e8ac)
>_BIM Cloud Connection in ArcGIS Pro._


To disseminate this data to the broader project team, a Building Scene Layer Package (.slpk file) is generated, which is a compressed file that contains all BIM data, which is stored as a cache for sharing. This will facilitate various geoprocessing workflows, data customisation, and sharing capabilities.

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/7c0a12da-c881-46a9-91a8-185998f81eae)
>_Creating a Building Scene Layer (note that the building scene layer might not be automatically added to the map)._

Using the BSL, features of the project can be emphasised using the Building Filter function, which allows specifying layers or features that are going to be displayed in the model. This helps to highlight and symbolise desired elements of interest in different phases of the project to project stakeholders. 

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/d391e966-e228-4c50-9f13-ca524400239d)
>_Define and apply building filters in ArcGIS Pro._

Once the Building Scene Layer is configured in ArcGIS Pro, it can be published to ArcGIS Online/Enterprise to enable accessibility for other project members and utilise additional functionalities. These functionalities include visualising the project within its contextual built and natural environment, altering the basemap, simulating shadows and weather at various times of the day. Furthermore, it permits the use of Building Explorer tools, facilitating the viewing of a building model floor by floor.

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/470dee0f-fa12-4878-8b3b-b1dae390cc2c)
>_Source: Esri MOOC – Transform ARC Projects with GIS and BIM_


## Why Use Drone Imagery in AEC Projects?
Drone imagery serves as a valuable tool for all project stakeholders, enabling them to track project progress over time, manage assets effectively, and make informed decisions based on near real-time site condition information. The ability to visualise progress within its natural and build environment empowers project specialists to gain additional insights.
In addition to its broader utility, drone imagery's application in AEC projects spans various contexts. One such example is the creation of digital models for open pits. By leveraging drone technology, precise measurements of distance, area, and volume become achievable with efficient timeframe.

Monitoring construction through the integration between GIS, BIM, and drone imagery creates a productive feedback loop. This loop enables executives to adjust the project vision based on the latest developments and incorporate those updates back into daily site work. The same pattern can be repeated during the maintenance and operational stages of the project.

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/92cbe4c2-533a-403c-8fa2-4b24557fce7d)
>_The La Cima subdivision development construction web map, featuring weekly updates of drone imagery, is readily accessible to decision-makers. It offers comprehensive tracking and analytical functions throughout the entirety of the project's duration. Source: [How GIS and Drone Imagery Boosted Construction Management Efficiency at La Cima](https://www.esri.com/en-us/lg/industry/aec/stories/la-cima-case-study)_

Drone imagery can be a quick snapshot in time to evaluate different conditions on site, such as change in ground conditions and the impact caused by extreme weather events. They are also a system of record to identify environment and build changes, supporting asset management of open spaces and assessing urban plan compliance requirements.

Click [here](https://github.com/ivinnyaraujo/3d-bim-digitaltwins-drones/wiki/Processing-Drone-Imagery-Using-Drone2Maps) to know more about processing drone imagery using Drone2Maps.

## Sharing Project Data

There are innumerous benefits of sharing data through GIS and BIM integration during the whole AEC projects lifecycle:
* Create rich and interactive web apps, allowing project stakeholders with multiple backgrounds to access integrate datasets and make better decisions
* Data can be shared in any step of the project life-cycle, which will allow the project to be overlayed with other geographic information (natural and build environment), such as floodplain areas, soil types, parcels, etc. E.g  In the planning and design phase, site alternatives can be shared using a secure web map, empowering smart decisions and accelerate projects.

![image](https://github.com/ivinnyaraujo/3d-bim-digitaltwins-drones/assets/93143603/8bcd75b7-e737-4289-9fb1-774c2387483d)
> _Site alternatives shared with project stakeholders during the planning and design phase. Source: Esri MOOC – Transform ARC Projects with GIS and BIM (2024)_

* Data can be shared through ArcGIS Dashboard, Experience Builder and other solutions. These solutions can display real-time field data capture using tools like quick capture, survey123, or field maps.

![image](https://github.com/ivinnyaraujo/3d-bim-digitaltwins-drones/assets/93143603/23a3896d-267c-435b-b098-0719088a0cae)
> _Source: Esri MOOC – Transform ARC Projects with GIS and BIM (2024)_

* ArcGIS Story Maps can also be used to update external stakeholders with project progress. This solution can include multiple embedded solutions and contextual information, which creates an interactive narrative to users. For large projects, ArcGIS Hub can be a more suitable solution. e.g Local government wanting to publicly share project progress about the construction of public facilities, such as a stadium. Click [here](https://storymaps.arcgis.com/stories/d1f0b7f6464b4a22b383e49dc83772e1) to see one example.

* Once the physical project is delivered, the digital product will be UpToDate and can be shared as a final product to support asset management.

## Spatial Analysis using BIM Data

GIS and BIM products integrated and shared with stakeholders using ArcGIS Online/Enterprise will allow the project team to use a range of functionalities. See below a few applied examples.

* Measurement tools can be used, such as measure the distance between 2 points, calculate areas, and generate elevation profiles.

![image](https://github.com/ivinnyaraujo/3d-bim-digitaltwins-drones/assets/93143603/18df8866-751b-4fff-830e-3650ffb01583)

* Represent point cloud data according to its elevation values.

![image](https://github.com/ivinnyaraujo/3d-bim-digitaltwins-drones/assets/93143603/d6ad5d90-3eff-40f4-9923-f6e1cbd38799)
> _Display Point Cloud data by elevation._

* Analyse sunlight exposure and shadows during different seasons of the year, supporting landscape and energy projects.

![image](https://github.com/ivinnyaraujo/3d-bim-digitaltwins-drones/assets/93143603/23ad2133-637c-43b9-94bc-03e6eaca3880)


Sources:
- Esri MOOC - Transform AEC Projects with GIS and BIM (2024)
- [ArcGIS Pro - Introduction to BIM Data](https://pro.arcgis.com/en/pro-app/latest/help/data/revit/what-is-bim-data-.htm)
- [Make sense of your BIM data by leveraging the Building layer](https://www.esri.com/arcgis-blog/products/arcgis-pro/3d-gis/make-sense-of-your-bim-data-by-leveraging-the-building-layer/)