
## ProductContext
The tables in ProductContext are automatically generated when the website is first built, after a connection string is provided in the Web.config file. The Categories table is used to display the categories bar on the website, and the Products table is used to display all products on the e-commerce site.
### Categories Table Definition
![](./Images/Categories.PNG)
### Products Table Definition
![](./Images/Products.PNG)
## RecTest
This database should be automatically deployed in the ARM template included with this project.
### Purchases Table Definition
![](./Images/Purchases.PNG)
The Count field in this table is used to determine top sellers to display on the home page, indicating number of times purchased. This field is automatically updated with each purchase that occurs on the site.
## Recommendations
This database should be automatically deployed in the ARM template included with this project.
Recommendations stores a variety of tables required for the back-end recommendations system (used by the [Recommendations Manager)](https://github.com/rebekahHess/AzureEcommerceSample/wiki/Data-Management-Interface#recommendationsmanager) and [Cloud Service](https://github.com/rebekahHess/AzureEcommerceSample/wiki/Cloud-Service).
### PurchaseDataRaw
This stores all of the raw data for purchases that are generated on the website or by the event simulator. Data is deleted once it is uploaded to the machine learning model.

```SQL
CREATE TABLE [dbo].[PurchaseDataRaw] (
    [UniqueId]  INT           IDENTITY (1, 1) NOT NULL,
    [OrderId]   INT           NOT NULL,
    [UserId]    NVARCHAR (50) NOT NULL,
    [ProductId] NVARCHAR (50) NOT NULL,
    [Price]     INT           NOT NULL,
    [Quantity]  INT           NOT NULL,
    [Time]      DATETIME      NOT NULL,
    PRIMARY KEY CLUSTERED ([UniqueId] ASC)
);
```
### PurchaseDataCache
Stores historical purchase data for [PowerBI dashboard](https://github.com/rebekahHess/AzureEcommerceSample/wiki/PowerBI). Same schema as PurchaseDataRaw.
### ItemRecommendations
Caches recommendations for all items in product catalog. 

```SQL
CREATE TABLE [dbo].[ItemRecommendations] (
    [ProductId] NVARCHAR (50) NOT NULL,
    [RecOne]    NVARCHAR (50) NULL,
    [RecTwo]    NVARCHAR (50) NULL,
    [RecThree]  NVARCHAR (50) NULL,
    PRIMARY KEY CLUSTERED ([ProductId] ASC)
);

```
