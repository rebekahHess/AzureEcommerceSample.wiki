## Overview
The Data Management interface is an interactive GUI to allow management of data across the entire e-commerce pipeline. The interface is made up of two components.

**Components**:
+ [Event Simulator](#eventsimulator): Simulates usage of e-commerce website by generating both click and purchase events and sending it through event hubs into the data pipeline.
+ [Recommendations Manager](#recommendationsmanager): Manages back-end processes to generate product recommendations.

Flowchart (components highlighted in blue):
![](./Images/DataManagementInterface.png)

## EventSimulator
The event simulator allows you to generate simulated data quickly for your website.
You can specify how many events per second you send as well as what type of
events you send to the event hub.

![](./Images/EventSimulatorSettings.png)
![](./Images/EventSimulatorSending.png)

## Recommendations Manager
The Recommendations Manager allows you to manage the entire recommendations pipeline. It uses the Recommendations Manager API. Click [here](https://github.com/arjunn11/RecommendationsScript/) for the GitHub repo containing all API classes.

### Prepare Training Data:
- Export product data from the [Products DB](https://github.com/rebekahHess/AzureEcommerceSample/wiki/Azure-SQL-Databases,-Tables-&-Schemas#productcontext) into catalog.csv file.
- Export purchase data from [dbo.PurchaseDataRaw](https://github.com/rebekahHess/AzureEcommerceSample/wiki/Azure-SQL-Databases,-Tables-&-Schemas#purchasedataraw). into usage.csv file.
- Remove all current purchase data from [dbo.PurchaseDataRaw](https://github.com/rebekahHess/AzureEcommerceSample/wiki/Azure-SQL-Databases,-Tables-&-Schemas#purchasedataraw).

### Manage Machine Learning Model:
```CSharp
//---Machine Learning Model Scripts---
Console.WriteLine("Enter 5 to create a new model, upload data, and train model.");
Console.WriteLine("Enter 6 to print all current models.");
Console.WriteLine("Enter 7 to delete all current models.");
Console.WriteLine("Enter 8 to delete a model by modelid.");
Console.WriteLine("Enter 9 to print all builds for a model.");
```
### Get Recommendations from ML Model:
```CSharp
//---Get Recommendations from Machine Learning Model---
Console.WriteLine("Enter 10 to generate & store batch recommendations for all products.");
Console.WriteLine("Enter 11 to get recommendations for a single product.");
```

### Upload New Data & Retrain ML Model:
```CSharp
//---Retrain Machine Learning Model with New Data---
Console.WriteLine("Enter 12 to upload a new usage file and retrain ML model.");
Console.WriteLine("Enter 13 to add new items to catalog and publish to ML model.");
```