[Overview](#recommendations-backend-overview)

[Recommendations Manager](#recommendations-manager)

[Console App](#console-app)

[Cloud Service: Retraining Machine Learning Model](#cloud-service-retraining-machine-learning-model)

Flowchart (components highlighted in blue):
![](./Images/DataManagementInterface.png)

##Recommendations Backend Overview
After purchase data is sent through [Event Hubs and Stream Analytics](https://github.com/rebekahHess/AzureEcommerceSample/wiki/Event-Hubs-&-Stream-Analytics), and stored in [dbo.PurchaseDataRaw] (https://github.com/rebekahHess/AzureEcommerceSample/wiki/Azure-SQL-Databases,-Tables-&-Schemas#purchasedataraw), the backend system uses it to generate recommendations. The [Cognitive Services Recommendations API](https://www.microsoft.com/cognitive-services/en-us/recommendations-api) is used for working with machine learning models.

###Prepare Training Data
+ Two files, usage.csv and catalog.csv, are required to create and train a machine learning model. Both files must be formatted according to the [documentation](https://azure.microsoft.com/en-us/documentation/articles/cognitive-services-recommendations-collecting-data/). The Recommendations Manager and Cloud Service automatically generate properly formatted CSV files.

+ Product data is exported from the [Products DB](https://github.com/rebekahHess/AzureEcommerceSample/wiki/Azure-SQL-Databases,-Tables-&-Schemas#productcontext) into a file called [catalog.csv](https://github.com/arjunn11/RecommendationsScript/blob/master/Resources/catalog.csv).

+ All purchase data is exported from [dbo.PurchaseDataRaw](https://github.com/rebekahHess/AzureEcommerceSample/wiki/Azure-SQL-Databases,-Tables-&-Schemas#purchasedataraw). into a file called [usage.csv](https://github.com/arjunn11/RecommendationsScript/blob/master/Resources/usage.csv).

###Azure Machine Learning
+ A machine learning model is created using the [Cognitive Services Recommendations API](https://www.microsoft.com/cognitive-services/en-us/recommendations-api). 
+ The usage.csv and catalog.csv files are uploaded to the model and a Recommendations build is generated. Multiple builds can be generated to get different types of recommendations from the model. The documentation [here](https://azure.microsoft.com/en-us/documentation/articles/cognitive-services-recommendations-buildtypes/) goes over the different builds.

    *NOTE: If planning to generate multiple builds, the Recommendations Manager and Cloud Service code must be updated as    they currently work with only 1 build. Make sure to remove the code to delete old builds in the RetrainModel() method of [RecommendationsManager.cs](https://github.com/arjunn11/RecommendationsScript/blob/master/RecommendationsManager.cs) and the [Cloud Service](https://github.com/arjunn11/EcommerceRecommendationsBackend).

+ The Recommendations Manager should allow you to perform most necessary operations to interact with the Recommendations API, but if other operations are needed, look at the [API Reference](https://westus.dev.cognitive.microsoft.com/docs/services/Recommendations.V4.0/operations/56f30d77eda5650db055a3db)

##Recommendations Manager

The Recommendations Manager allows you to manage the entire recommendations pipeline step-by-step. It contains the [Recommendations Manager API] (https://github.com/arjunn11/RecommendationsScript/blob/master/RecommendationsManager.cs) and a [console interface](#console-interface) to interact with it.

##Console Interface
[Code](https://github.com/arjunn11/RecommendationsScript/blob/master/ConsoleApp.cs)
### Prepare Training Data:
- Export product data into catalog.csv.
- Export purchase data into usage.csv.
- Delete all current purchase data.

### Manage Machine Learning Model
- Create a new machine learning model, upload training data (usage + catalog files), and train model.
- Print all current models.
- Delete all current models.
- Delete a model by modelId.
- Print all builds for a model.

### Get Recommendations from ML Model:
- Generate and store batch recommendations for all products.
- Get recommendations for a single product by ProductId.

### Upload New Data & Retrain ML Model:
- Upload a new usage file and retrain ML model.
- Add new products to catalog and publish to ML model.

## Cloud Service: Retraining Machine Learning Model

This a worker role that is deployed as a cloud service on Azure to recurrently aggregate new purchase data, retrain the machine learning model, and cache new recommendations for all products.