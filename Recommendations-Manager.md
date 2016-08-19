Flowchart (components highlighted in blue):
![](./Images/DataManagementInterface.png)

The Recommendations Manager allows you to manage the entire recommendations pipeline. It contains the [Recommendations Manager API] (https://github.com/arjunn11/RecommendationsScript/blob/master/RecommendationsManager.cs) and a [console interface](#console-interface) to interact with it.

##Recommendations Backend Overview
After purchase data is sent through [Event Hubs and Stream Analytics](https://github.com/rebekahHess/AzureEcommerceSample/wiki/Event-Hubs-&-Stream-Analytics), and stored in [dbo.PurchaseDataRaw] (https://github.com/rebekahHess/AzureEcommerceSample/wiki/Azure-SQL-Databases,-Tables-&-Schemas#purchasedataraw), the backend system uses it to generate recommendations.

1. Product data is exported from the [Products DB](https://github.com/rebekahHess/AzureEcommerceSample/wiki/Azure-SQL-Databases,-Tables-&-Schemas#productcontext) into a file called [catalog.csv](https://github.com/arjunn11/RecommendationsScript/blob/master/Resources/catalog.csv).

2. All purchase data is exported from [dbo.PurchaseDataRaw](https://github.com/rebekahHess/AzureEcommerceSample/wiki/Azure-SQL-Databases,-Tables-&-Schemas#purchasedataraw). into a file called [usage.csv]((https://github.com/arjunn11/RecommendationsScript/blob/master/Resources/usage.csv)).

 A CSV file called [catalog.csv] is generated to 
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