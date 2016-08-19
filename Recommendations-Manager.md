Flowchart (components highlighted in blue):
![](./Images/DataManagementInterface.png)

The Recommendations Manager allows you to manage the entire recommendations pipeline. It contains the [Recommendations Manager API] (https://github.com/arjunn11/RecommendationsScript/blob/master/RecommendationsManager.cs) and a [console interface](#console-interface) to interfact with it.

##Recommendations Backend Overview

##Console Interface
[Code](https://github.com/arjunn11/RecommendationsScript/blob/master/ConsoleApp.cs)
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
- Generate and store batch recommendations for all products.
- Get recommendations for a single product by ProductId.

### Upload New Data & Retrain ML Model:
- Upload a new usage file and retrain ML model.
- Add new products to catalog and publish to ML model.