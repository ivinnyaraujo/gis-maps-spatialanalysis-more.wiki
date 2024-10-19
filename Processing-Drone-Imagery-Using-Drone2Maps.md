Aerial imagery are images obtained from airborne crafts, delivering a comprehensive aerial perspective across various scales and scopes. These images hold significant value for spatial-temporal analysis. It stands as one of the earliest methodologies for acquiring geospatial data. Over time, the traditional employment of balloons and kites has given way to more sophisticated means, such as planes, drones, and other camera systems, facilitating data collection.

There are numerous advantages in using aerial photography. Its capacity to capture details over extensive areas, coupled with its time and cost efficiency, renders it invaluable across a diverse range of industries. The resultant imagery and associated geospatial data find applications in fields such as construction, insurance, real estate, agriculture, urban planning, environmental studies, and more.

In Architecture, Engineering and Construction projects, drone imagery can be a quick snapshot in time to evaluate different conditions on site, such as change in ground conditions and the impact caused by extreme weather events. They are also a system of record to identify environment and build changes, support asset management, and assessing urban plan compliance requirements.

# Basic Data Capture Requirements

When acquiring imagery data with drones, each image must be tagged with GPS coordinates, and there should be an overlap of approximately 70% or more between successive images.

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/2e288cd9-e1a0-431e-8940-dbf07378f00b)
>_Source: Esri MOOC - Transform AEC Projects with GIS and BIM (2024)._

# NADIR & Low and High Oblique Angle Imagery

• For flights aimed to produce 2D maps, the camera is vertically oriented (90 degrees) - **_NADIR Imagery_**.

• For flights intended to generate 3D products, the camera angle varies: low (0-30 degrees) or high (30-90 degrees) - **_Oblique Angle Imagery_**. _Low oblique angle imagery_ captures a wider view of the surroundings with the horizon visible, whereas _high oblique angle imagery_ focuses on specific objects or features, with less emphasis on the horizon. See in the table below a few application of when using each case.

| Low Oblique Angle Imagery      | High Oblique Angle Imagery |
| :---        |    :----   |
| Capturing panoramic vistas of coastal landscapes for tourism promotion.      | Highlighting architectural details of historic buildings for preservation documentation.       |
| Assessing the impact of urban development projects on surrounding natural environments.   | Surveying archaeological sites to document specific features or excavation areas.        |
| Documenting large-scale infrastructure projects such as highways or bridges to evaluate construction progress.      | Assessing damage to individual structures or landmarks after natural disasters or emergencies.       |
|    | Capturing high-resolution imagery suitable for generating detailed and accurate point cloud datasets in aerial photogrammetry applications.       |

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/cb99fa28-89dd-4c20-bfe1-b5ccf2cbfb7c)

>_Source: Esri MOOC - Transform AEC Projects with GIS and BIM (2024)._

# ArcGIS Drone Solutions

Esri contains two software solutions to support drone programs: **_Drone2Map_** and _**Site Scan for ArcGIS**_:
* Drone2Map is a desktop application primarily focuses on processing drone imagery to create 2D and 3D maps, models, and analysis. It offers capabilities such as orthomosaic creation, terrain modeling, and volumetric analysis. 
* Site Scan for ArcGIS, on the other hand, is a cloud-based end-to-end reality mapping that not only includes drone image processing but also offers mission planning, flight control, and data management features. It provides end-to-end drone mapping solutions tailored for various industries such as construction, infrastructure, and environmental monitoring.

These products are part of the ArcGIS Reality family, which is a suite of photogrammetry software products designed to enable reality capture workflows that allow the creation of accurate digital representations of the world. These digital representations can be layered with geospatial data, that enriches reality with geographical context (click [here](https://www.esri.com/arcgis-blog/products/arcgis/imagery/introducing-arcgis-reality/) to know more).

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/ace23652-7e5a-491f-b0f6-ffa8e151187f)
>_Area Survey Flight Mode in Site Scan for ArcGIS: specify the region of interest and flight altitude, and Site Scan will automatically generate the flight lines necessary to map the designated area.
Source: Esri MOOC - Transform AEC Projects with GIS and BIM (2024)._

# Processing Drone Imagery with ArcGIS Drone2Map

In this article we will briefly cover how to process drone imagery using ArcGIS Drone2Map.
1. Open Drone2Map and start a 2D Template.
2. Load the drone images to the project and after that click in the _Create_ button.

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/685da7a2-bd68-4b74-a496-0f18d0a7a7ad)
>_Create a new project in ArcGIS Drone2Map and Load Drone Image._

3. The initial view will display the locations of the images overlaid on a basemap, as each image is associated with a GPS point.
4. In _Manager_, enable all 2D and 3D products to be created in the project.

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/d6abb3be-35ce-4a9a-b2fd-7cd65b8558e2)
>_Location point of each drone image over the basemap imagery. In Manage, enable products to be created_.

5. It is advisable to employ ground control points (GCPs) to guarantee the precision of the outputs. In this material, GCPs will be added using the imagery basemap.

>For enhanced accuracy, it is recommended to utilise high-precision GPS. GCPs (x,y,z) may consist of either permanent ground features or temporary markers positioned prior to the drone flight.

6. Turn imagery basemap on > Click on _Control Manager_ on the ribbon > find a unique feature on the map > Click on _Add Control From Map_ > click on the basemap to select the GCP.


>_It is recommended to create three or more GCPs in different areas of the covered area to generate accurate results._

>_GCPs are essential for refining survey accuracy, using GPS data to enhance spatial representations, especially in photogrammetry. They are crucial for precise mapping. Checkpoints, however, are optional and serve to verify survey accuracy against real-world data. Unlike GCPs, they're not integral to the survey process but provide a way to double-check accuracy by comparing model output to known coordinates collected on-site._

7. In _Control Manager_, click on _Show Link Image Editor_. Here the selected GCP on the basemap will be linked to the equivalent CGP on the drones images in at least 3 images. The software will automatically find the tie point that connects these images to each other. However, control points are required to connect these images to the ground coordinates.

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/4fe1f065-2b2a-4018-beb3-185c57e01e51)

8. After all GCPs are in place, click in _Start_ to run processing. When this step is complete, the output will be generated (2D and/or 3D products).

![image](https://github.com/ivinnyaraujo/3D-Models-BIM-Digital-Twins/assets/93143603/4e887e15-1675-4e0d-bb6e-171b1f6c741f)

![image](https://github.com/ivinnyaraujo/3d-bim-digitaltwins-drones/assets/93143603/909f9b49-435c-48db-b610-6df4851f6be2)
>3D point cloud output.

![image](https://github.com/ivinnyaraujo/3d-bim-digitaltwins-drones/assets/93143603/527b2fa2-6ac8-4b25-bdb5-80ba3be81c57)
>3D mesh product.

# Results

8. After the processing is complete, an output report is generated and saved in the project folder. It can be also visualised from the ribbon, at _Report_ option ([Drone2Map Training Processing Report.pdf](https://github.com/ivinnyaraujo/3d-bim-digitaltwins-drones/files/14548046/Drone2Map.Training.Processing.Report.pdf)).

![image](https://github.com/ivinnyaraujo/3d-bim-digitaltwins-drones/assets/93143603/6608064d-eff8-444d-97a3-b4b2d81bb8f9)
> It is recommended to analyse the processing report to look for warnings or errors. Specific items to look for in the processing report: 
> (1) quantity of images calibrated and processed; 
> (2) mean projection error (measured in pixels); 
> (3) check points, which provides a measure of the accuracy of the project.


9. Click in _Link Views_ to simultaneously visualise 2D and 3D maps. 

![image](https://github.com/ivinnyaraujo/3d-bim-digitaltwins-drones/assets/93143603/3333088b-d74c-43c9-bf2f-05a3fa8a5bcc)

10. After the 2D/3D outputs are generated, within _Drone2Map_ itself, other analysis can be done, such as calculate the volume of stockpiles.

![image](https://github.com/ivinnyaraujo/3d-bim-digitaltwins-drones/assets/93143603/e9742fa4-f906-4f6f-ab62-bb1f9749ac4a)

11. The project can be opened in ArcGIS Pro for further analysis and processing.

![image](https://github.com/ivinnyaraujo/3d-bim-digitaltwins-drones/assets/93143603/071a3b7d-43e9-43d6-987d-a33e8d3985f5)

# Share Outputs to ArcGIS Online/Enterprise

12. The outputs can be published to ArcGIS Online/Enterprise by going to the share tab. It allows these items to be shared through web maps, scenes, dashboard, experience builder and more.

![image](https://github.com/ivinnyaraujo/3d-bim-digitaltwins-drones/assets/93143603/7930916d-627c-45c6-b580-3cf5bdecf037)

13. See below 👇 the YouTube overview of the _Building Digital Twin_ displayed using _ArcGIS Online Scene Viewer_, including shadow and weather simulation.

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/u43Ij6DZ3vk/0.jpg)](https://www.youtube.com/watch?v=u43Ij6DZ3vk)




Sources:
- Esri MOOC - Transform AEC Projects with GIS and BIM (2024)
- [Near Maps - The Difference Between Aerial and Satellite Imagery](https://www.nearmap.com/us/en/aerial-view-blog/aerial-maps-versus-satellite-maps?utm_source=google&utm_medium=organic)