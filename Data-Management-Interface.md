## Overview
The Data Management interface is an interactive GUI to allow management of data across the entire e-commerce pipeline. The interface is made up of two components.

**Components**:
+ [Event Simulator](#eventsimulator): Simulates usage of e-commerce website by generating both click and purchase events and sending it through event hubs into the data pipeline.
+ [Recommendations Manager](#recommendationsmanager): Manages each stage of process to generate product recommendations.

Flowchart (components highlighted in blue):
![](./Images/DataManagementInterface.png)

## EventSimulator
The event simulator allows you to generate simulated data quickly for your website.
You can specify how many events per second you send as well as what type of
events you send to the event hub.

![](./Images/EventSimulatorSettings.png)
![](./Images/EventSimulatorSending.png)

## Recommendations Manager
The recommendations manager allows you to manage the entire recommendations pipeline, starting with the raw data, up to caching recommendations in SQL for the website. It uses the [RecommendationsManager API](https://github.com/arjunn11/RecommendationsScript/)

### Manage Training Data:
- Export product data from ProductContext SQL DB into catalog.csv file.
- Export purchase data into usage.csv file.
    + Formats and inserts new purchase data from Recommendations.dbo.PurchaseDataRaw into a CSV file.
- Remove all current purchase data.
    + Deletes all data currently in Recommendations.dbo.PurchaseDataRaw.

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