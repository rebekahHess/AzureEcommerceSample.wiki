[Overview](#recommendations-backend-overview)

[Recommendations Manager](#recommendations-manager)

[Console App](#console-app)

[Cloud Service: Retraining Machine Learning Model](#cloud-service-retraining-machine-learning-model)

Flowchart (components highlighted in blue):
![](./Images/DataManagementInterface.png)

##Recommendations Backend Overview
After purchase data is sent through [Event Hubs and Stream Analytics](https://github.com/rebekahHess/AzureEcommerceSample/wiki/Event-Hubs-&-Stream-Analytics), and stored in [dbo.PurchaseDataRaw] (https://github.com/rebekahHess/AzureEcommerceSample/wiki/Azure-SQL-Databases,-Tables-&-Schemas#purchasedataraw), the backend system uses it to generate recommendations. The [Cognitive Services Recommendations API](https://www.microsoft.com/cognitive-services/en-us/recommendations-api) is used for working with machine learning models.

###Prepare Training Data
+ Two files, usage.csv and catalog.csv, are required to create and train a machine learning model ([schema](https://azure.microsoft.com/en-us/documentation/articles/cognitive-services-recommendations-collecting-data/)).

+ Product data is exported from the [Products Database](https://github.com/rebekahHess/AzureEcommerceSample/wiki/Azure-SQL-Databases,-Tables-&-Schemas#productcontext) into [catalog.csv](https://github.com/arjunn11/RecommendationsScript/blob/master/Resources/catalog.csv).

+ All purchase data is exported from [dbo.PurchaseDataRaw](https://github.com/rebekahHess/AzureEcommerceSample/wiki/Azure-SQL-Databases,-Tables-&-Schemas#purchasedataraw). into [usage.csv](https://github.com/arjunn11/RecommendationsScript/blob/master/Resources/usage.csv).

###Azure Machine Learning
+ A machine learning model is created using the [Cognitive Services Recommendations API](https://www.microsoft.com/cognitive-services/en-us/recommendations-api). 
+ The usage.csv and catalog.csv files are uploaded to the model and a Recommendations build is generated. The API lets you generate two different types of builds: Recommendations or Frequently Bought Together (FBT). The documentation [here](https://azure.microsoft.com/en-us/documentation/articles/cognitive-services-recommendations-buildtypes/) goes over the different builds and recommendations. The current system is built to use the Recommendations build and generate item-to-item recommendations. You can customize the code to generate user-to-item recommendations for the Recommendations build, and add an FBT build to also get FBT recommendations.

    *NOTE: If planning to generate multiple builds, the Recommendations Manager and Cloud Service code must be updated as    they currently work with only the Recommendations build. Make sure to remove the code to delete old builds in the RetrainModel() method of [RecommendationsManager.cs](https://github.com/arjunn11/RecommendationsScript/blob/master/RecommendationsManager.cs) and the [Cloud Service](https://github.com/arjunn11/EcommerceRecommendationsBackend). Also make sure to update the [batch recommendations process](#generating-product-recommendations).

+ The Recommendations Manager should allow you to perform most necessary operations to interact with the Recommendations API, but if other operations are needed, look at the [API Reference](https://westus.dev.cognitive.microsoft.com/docs/services/Recommendations.V4.0/operations/56f30d77eda5650db055a3db).

###Generating Product Recommendations
+ Once the machine learning model has been created, recommendations are generated for all products in the catalog. Given your product catalog might be immense, the recommendations are generated in batches of 10,000 via the Recommendations API, and uploaded to the [ItemRecommendations](https://github.com/rebekahHess/AzureEcommerceSample/wiki/Azure-SQL-Databases,-Tables-&-Schemas#itemrecommendations) SQL table. 
+ The batch recommendations process is detailed [here](https://azure.microsoft.com/en-us/documentation/articles/cognitive-services-recommendations-batch-scoring/). 
+ The input file is automatically generated using the content in the [Products Database](https://github.com/rebekahHess/AzureEcommerceSample/wiki/Azure-SQL-Databases,-Tables-&-Schemas#productcontext). Everything is managed in the BatchRecommendationsManager() method in both the Recommendations Manager and Cloud Service.

    *If planning to also generate user-to-item recommendations for your Recommendations build, and/or generate FBT recommendations, you will need to add code to generate batch recommendations for these, as well as add additional SQL tables in the [Recommendations Database](https://github.com/rebekahHess/AzureEcommerceSample/wiki/Azure-SQL-Databases,-Tables-&-Schemas#recommendations) to cache these recommendations.

### Retraining the ML Model
+ If new products have been added, or new purchase data is available, the model can be retrained. The Cloud Service automatically aggregates new data from [PurchaseDataRaw](https://github.com/rebekahHess/AzureEcommerceSample/wiki/Azure-SQL-Databases,-Tables-&-Schemas#purchasedataraw), retrains the current ML model, and generates batch recommendations. The Recommendations Manager provides functionality to manually upload new usage or catalog data, retrain the model, and generate new batch recommendations. New products must be manually uploaded using the Recommendations Manager and isn't done automatically in the Cloud Service.

##Recommendations Manager
[Code](https://github.com/arjunn11/RecommendationsScript/blob/master/RecommendationsManager.cs)

The Recommendations Manager allows you to manage the entire recommendations pipeline step-by-step and interact with the Cognitive Service Recommendations API. A [console interface](#console-interface) is provided to interact with it.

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

### Administrative Tasks
- Set buildId for session.
- Set modelId for session.
- Set buildId, modelId and accountKey in SQL for the worker role.

## Cloud Service: Retraining Machine Learning Model
[Code](https://github.com/arjunn11/EcommerceRecommendationsBackend)

This a worker role that is deployed as a cloud service on Azure to recurrently aggregate new purchase data, retrain the machine learning model, and cache new recommendations for all products. ***Make sure to set (and/or update) the buildId, modelId and accountKey in SQL using the Recommendation Manager.