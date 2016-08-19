## Overview
The Data Management interface is an interactive GUI to allow management of data across the entire e-commerce pipeline. The interface is made up of two components.

**Components**:
+ [Recommendations Manager](#recommendations-manager): Manages back-end processes to generate product recommendations.
+ [Event Simulator](#event-simulator): Simulates usage of e-commerce website by generating both click and purchase events and sending it through event hubs into the data pipeline.

Flowchart (components highlighted in blue):
![](./Images/DataManagementInterface.png)

## Recommendations Manager
The Recommendations Manager allows you to manage the entire recommendations pipeline. It uses the Recommendations Manager API. Click [here](https://github.com/arjunn11/RecommendationsScript/) for the GitHub repo containing all API classes.

### Prepare Training Data:
- Export product data from the [Products DB](https://github.com/rebekahHess/AzureEcommerceSample/wiki/Azure-SQL-Databases,-Tables-&-Schemas#productcontext) into catalog.csv file.
- Export purchase data from [dbo.PurchaseDataRaw](https://github.com/rebekahHess/AzureEcommerceSample/wiki/Azure-SQL-Databases,-Tables-&-Schemas#purchasedataraw). into usage.csv file.
- Remove all current purchase data from [dbo.PurchaseDataRaw](https://github.com/rebekahHess/AzureEcommerceSample/wiki/Azure-SQL-Databases,-Tables-&-Schemas#purchasedataraw).

### Manage Machine Learning Model
- Create a new machine learning model, upload training data (usage + catalog files), and train model.
- Print all current models.
- Delete all current models.
- Delete a model by modelId.
- Print all builds for a model.

### Get Recommendations from ML Model:
- Generate and [store](https://github.com/rebekahHess/AzureEcommerceSample/wiki/Azure-SQL-Databases,-Tables-&-Schemas#itemrecommendations) batch recommendations for all products.
- Get recommendations for a single product by ProductId.

### Upload New Data & Retrain ML Model:
- Upload a new usage file and retrain ML model.
- Add new products to catalog and publish to ML model.

## Event Simulator
The event simulator allows you to generate simulated data quickly for your website.
You can specify how many events per second you send as well as what type of
events you send to the event hub.

![](./Images/EventSimulatorSettings.png)
![](./Images/EventSimulatorSending.png)
