In this guide, I'll walk you through the process of merging the analytical strength of ArcGIS with the data processing and visualisation capabilities of Power BI, forming a robust solution for deeper insights. This resource aims to equip you with the fundamental knowledge and skills required to integrate ArcGIS for Power BI into your workflows seamlessly.

>_Disclaimer: Dummy dataset was used for training purposes only._

# Advantages of Integrating ArcGIS and Power BI

Combining the spatial analysis prowess of ArcGIS with the robust data analysis capabilities of Power BI yields a comprehensive analytical solution, leveraging both spatial and non-spatial data to unlock deeper insights. By integrating these two platforms, users can harness the full potential of geographic information systems (GIS) alongside advanced tabular data processing, visualisation, and big data handling. This integration enables seamless exploration, analysis, and visualization of complex datasets, empowering users to derive actionable insights from both spatial and non-spatial dimensions of their data.

Spatial analysis enriches decision-making by visually mapping relevant locations, uncovering relationships, and identifying patterns, thereby facilitating informed actions. By leveraging spatial qualities in data analysis, you can pinpoint locations in relation to critical variables and overlay demographic layers like income, population, or weather - available for free with ArcGIS. Accurate mapping ensures precise spatial analysis, instilling confidence in decision-making processes. For instance, in water operations, spatial insights can aid in identifying areas prone to water scarcity or pollution, optimising resource allocation. Similarly, in financial analysis, spatial analysis can reveal regional economic trends, guiding strategic decisions.

![arcgis for power bi_source_esri](https://github.com/ivinnyaraujo/maps-spatialanalysis-remotesensing-dataanalytics-powerbi-more/assets/93143603/6fb70255-eb3b-4bbf-a038-31d5185d1c68)
>_Source: [ArcGIS Blog](https://www.esri.com/arcgis-blog/products/power-bi/analytics/massive-performance-improvements-just-arrived-in-arcgis-maps-for-power-bi/)_.

# Basic & Advanced Capabilities

ArcGIS for Power BI is included with Power BI and does not need to be added or installed. It offers two levels of access:
* **Standard user access**: provides basic functionality, such as spatial analysis and map visualisation capabilities within Power BI, including access to ArcGIS content and demographic layers. _**No ArcGIS license is required.**_
* **Access with an ArcGIS account**: access to advanced features and content from ArcGIS and your organisation. This includes access to proprietary datasets specific to your organisation (such as asset locations or customer demographics), specialised spatial analysis tools, and additional mapping functionalities unavailable to standard users. Moreover, users can leverage ArcGIS's extensive library of maps, layers, and basemaps to create more customised and visually appealing visualisations. _**ArcGIS license is required.**_

## Standard User Access
* Open Power BI > Visualisations > _Select ArcGIS Maps for Power Bi_

* An initial view with the message _Sign In to ArcGIS_ will appear. To use ArcGIS-free functionalities, drag and drop the Latitude and Longitude information into the visualisation tab

![image](https://github.com/ivinnyaraujo/maps-spatialanalysis-remotesensing-dataanalytics-powerbi-more/assets/93143603/3d0fa458-312c-4a00-a754-fa7c09699398)
> _ArcGIS Maps for PowerBI: drag and drop Latitude and Longitude values to start using ArcGIS-free functionalities._

### Key Map Tools

![image](https://github.com/ivinnyaraujo/maps-spatialanalysis-remotesensing-dataanalytics-powerbi-more/assets/93143603/63338384-4372-447d-8203-16060100b85d)

> _Map tools details and widget configuration in Power BI_.

### Search for an Address or Place
![Search and address or place](https://github.com/ivinnyaraujo/maps-spatialanalysis-remotesensing-dataanalytics-powerbi-more/assets/93143603/07251a0e-834a-462a-9f86-0e826b4913a7)

### Change Map Symbology
![Change map symbology](https://github.com/ivinnyaraujo/maps-spatialanalysis-remotesensing-dataanalytics-powerbi-more/assets/93143603/b357df29-30ae-4822-b0c3-6348a50532c0)

### Add Label
![Add Label](https://github.com/ivinnyaraujo/maps-spatialanalysis-remotesensing-dataanalytics-powerbi-more/assets/93143603/690f8640-add8-4000-afc8-be0f75bda706)

### Add Attributes to Map Pop-Ups
![Add Attributes to Map Pop-Ups](https://github.com/ivinnyaraujo/maps-spatialanalysis-remotesensing-dataanalytics-powerbi-more/assets/93143603/c0e81f9b-f56e-45ca-b3ac-05a4ab0e793f)

### Create Clusters
![Clustering](https://github.com/ivinnyaraujo/maps-spatialanalysis-remotesensing-dataanalytics-powerbi-more/assets/93143603/06534941-385b-4917-93e1-338ec002e473)

### Add Contextual Layers From ArcGIS Living Atlas (Open Data)
![Add Contextual Layers From ArcGIS Living Atlas](https://github.com/ivinnyaraujo/maps-spatialanalysis-remotesensing-dataanalytics-powerbi-more/assets/93143603/79af9289-5fc0-4d8f-9769-9c2804a93bfb)

> _Without an ArcGIS account, users are limited in their ability to customise these contextual layers. Features like layer filters and symbology options remain unavailable_.

### Buffer and Drive Time Analysis
![Buffer and drive time analysis](https://github.com/ivinnyaraujo/maps-spatialanalysis-remotesensing-dataanalytics-powerbi-more/assets/93143603/67ffc799-a210-4d35-9647-dbbb885ae8cd)

### Add Time Slide Bar for Spatial-Temporal Analysis
![Time Slide Bar](https://github.com/ivinnyaraujo/maps-spatialanalysis-remotesensing-dataanalytics-powerbi-more/assets/93143603/aa6989bc-90d5-429c-95f4-f7cbd0fff388)
> _Note that we can filter locations on the map from Power BI visuals_.

### Layer Join - Link Between Spatial and Non-Spatial Datasets
The _Layer Join_ functionality in ArcGIS for Power BI creates a link between the dataset analysed and an ArcGIS reference layer. This allows the map to interact with other visuals in the report. When you select locations on the joined reference layer on the map, other visuals on the report update automatically if they contain attribute values that match those on the reference layer. However, if there are no matches, no results will be found.

To use _Layer Join_, ensure that the ArcGIS reference layer has attributes that align with the Power BI dataset. While the attribute names don't need to match exactly, they must share the same data type.

Each GIS layer added to the map can have its own _Layer Join_ applied to different attributes in the tabular data. For example, if both Suburb and County layers are added to the map, and the non-spatial dataset contains values for both attributes, two separate _Layer Joins_ can be created. This enables the data to be filtered based on either suburb or county name, thus enhancing spatial analysis capabilities.

![Layer Join](https://github.com/ivinnyaraujo/maps-spatialanalysis-remotesensing-dataanalytics-powerbi-more/assets/93143603/a82865ad-0dc8-4309-8056-980f5cd2c054)
>_See how to create a layer join between spatial and non-spatial datasets using ArcGIS for Power BI. Know more at [ArcGIS for Microsoft 365 - Join Layers](https://doc.arcgis.com/en/microsoft-365/latest/power-bi/join-layers.htm#:~:text=to%20view%20the%20context%20menu%20and%20click%20Join%20layer.,updated%20with%20the%20new%20values.)_.



## Access with an ArcGIS Account

Leveraging your ArcGIS account in Power BI provides access to advanced features and capabilities that elevate your data visualisations and spatial analytics. Here is what you can achieve:

* **Access Premium Basemaps**: Utilise high-quality basemaps, including imagery, streets, and topographic maps, to enhance the context of your spatial data.

* **Use Private Data**: Incorporate private or proprietary data hosted in your ArcGIS Online or ArcGIS Enterprise account directly into your Power BI reports.

* **Perform Advanced Spatial Analysis**: Execute sophisticated spatial analyses like drive-time areas, routing, and spatial joins to derive deeper insights from your data.

* **Publish and Share Maps Securely**: Share interactive maps and insights securely within your organisation, adhering to your data governance and security policies.

* **Customisation and Styling**: Apply custom styles and symbology to your maps to match your organisation's branding and visualisation standards.

![image](https://github.com/ivinnyaraujo/maps-spatialanalysis-remotesensing-dataanalytics-powerbi-more/assets/93143603/c86cadc6-62d1-4a45-89a7-f66dd8dfbf49)
> _Login to ArcGIS Online or Enterprise to unlock the advanced features of ArcGIS for Power BI_.


![image](https://github.com/ivinnyaraujo/maps-spatialanalysis-remotesensing-dataanalytics-powerbi-more/assets/93143603/d90fe73e-6ead-4548-b85b-fa4e58ac8cbb)
> _Advanced Buffer/Drive time options when using ArcGIS Login_.


To incorporate ArcGIS content into your dashboard, the dashboard creator must have an ArcGIS creator account with the appropriate role. However, once the dashboard is published to Power BI Services, users can access resources using their organisation email. Power BI dashboard users will encounter the following message:

![image](https://github.com/ivinnyaraujo/maps-spatialanalysis-remotesensing-dataanalytics-powerbi-more/assets/93143603/0855e5b9-666e-451e-84dd-f0a75ec82779)

Select 'Connect to ArcGIS' > Choose 'Organization Login' > Enter your organizational email > Access resources shared with you.


### Allow Power BI to Connect to Your ArcGIS Portal

To securely enable Power BI to connect to your ArcGIS Enterprise portal, administrators need to adjust the Allow Origins settings. This configuration allows organisation members to sign in to ArcGIS Enterprise from the Power BI service by permitting specific domains, such as Power BI, to interact with your ArcGIS Portal. This approach helps mitigate the risk of malicious commands from unknown applications.

To configure your ArcGIS Enterprise portal, navigate to your ArcGIS Enterprise portal's security settings to authorise the appropriate list of origins to configure ArcGIS for Power BI. This ensures that Power BI can securely log in and interact with your ArcGIS Enterprise, facilitating seamless data integration.

For full details, see:

* [Configure ArcGIS for Power BI](https://doc.arcgis.com/en/microsoft-365/latest/power-bi/configure.htm)
* [Restrict Cross-Domain Requests to Your Portal](https://enterprise.arcgis.com/en/portal/11.2/administer/windows/restrict-cross-domain-requests-to-your-portal.htm)

### Sharing ArcGIS-Integrated Power BI Dashboards within Your Organisation

When you publish a Power BI dashboard containing an ArcGIS for Power BI map to Power BI Service and share it with your whole organisation, the map resources will generally be available to users within your organisation, provided the following conditions are met:

* **ArcGIS Layer Sharing**: The layers used in the ArcGIS map must be shared with your whole organisation in ArcGIS Online or ArcGIS Enterprise. Ensure that the sharing settings for these layers allow access to everyone in your organisation.

* **Power BI Pro Licence**: Both you (the publisher) and the users accessing the dashboard must have a Power BI Pro licence, or the workspace must be in a Power BI Premium capacity.

* **ArcGIS Login**: Users will need to log in to ArcGIS for Power BI using their ArcGIS organisational accounts to access the map layers shared within your organisation. Inform users that they need to log in to ArcGIS for Power BI with their organisational ArcGIS accounts to view the shared layers. If the layers are shared publicly, users won't need to log in.

* **Data Permissions**: Ensure that all underlying data sources used in the dashboard, including the ArcGIS map, have the appropriate permissions set so that users can access them without additional barriers.

By following these steps, you can ensure that your Power BI dashboard, including the ArcGIS for Power BI map with layers shared with your whole organisation, will be accessible to users when published to Power BI Service.

### Steps to Reauthenticate ArcGIS for Power BI and Switch Between ArcGIS Online and Enterprise

* **Add a New Page**: Add a new page to your Power BI report.
* **Insert ArcGIS for Power BI Visual**: On the new page, insert the ArcGIS for Power BI visual.
* **Sign In**: Sign in with your ArcGIS credentials.
* **Switch Back to Original Report Page**: After signing in, switch back to your original report page. Your credentials should be carried over.
* **Check Profile**: Verify your account information in the profile. It should now be updated, and you should be able to see Enterprise content.
* **Account Information**: Note that the profile only displays account information.
* **Sign In or Switch Accounts**: To sign in or switch accounts, you will need to use a new ArcGIS for Power BI visual.









# Recommended Resources
- [Get started with ArcGIS for Power BI](https://doc.arcgis.com/en/microsoft-365/latest/power-bi/get-started-with-arcgis-for-power-bi.htm#:~:text=You%20can%20use%20ArcGIS%20for,to%20activate%20the%20map%20visual.)

- [Power BI and Esri ArcGIS](https://powerbi.microsoft.com/en-us/power-bi-esri-arcgis/)

- [ArcGIS Living Atlas of the World](https://livingatlas.arcgis.com/en/home/)

- [Sign in to an ArcGIS account](https://doc.arcgis.com/en/microsoft-365/latest/get-started/sign-in.htm)

- [Configure ArcGIS for Power BI](https://doc.arcgis.com/en/microsoft-365/latest/power-bi/configure.htm)

- [Create ArcGIS maps in Power BI](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualizations-arcgis)

- [Sharing reports in Power BI using ArcGIS for Power BI](https://www.esri.com/arcgis-blog/products/power-bi/sharing-collaboration/sharing-reports-in-power-bi-using-arcgis-for-power-bi/)

- [No location? No problem! Join layers in ArcGIS for Power BI](https://www.esri.com/arcgis-blog/products/power-bi/data-management/no-location-no-problem-join-layers-in-arcgis-for-power-bi/)