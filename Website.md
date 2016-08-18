# Overview
The example web application is an e-commerce site displaying technology products from various major categories. The events tracked on the website include Click Events and Purchase Events.

![](./Images/HomePage.PNG)
## Database Set-up
1. Create empty Azure SQL Databases using the Azure portal with names `DefaultConnection`, `ProductContext`, and `RecTest`. The `Recommendations` database is used for output of the Azure ML Model and can also be initialized here as an empty database.
2.  Modify the Web.config file to contain the following lines of code: 

        <configuration>
            <connectionStrings>
                <add name="DefaultConnection" connectionString="" providerName="System.Data.SqlClient" />
                <add name="ProductContext" connectionString="" providerName="System.Data.SqlClient" />
                <add name="RecTest" connectionString="" providerName="System.Data.SqlClient" />
                <add name="Recommendations" connectionString="" providerName="System.Data.SqlClient" />
            </connectionStrings>
        </configuration>
    The connection strings can also be saved on the Azure portal under Application Settings for the web application. If this method is used, the connection strings do not need to be included in the Web.config file.
3. Fill in the connectionString field with the connection string of the corresponding database, found on the Azure portal.

`DefaultConnection` and `ProductContext` are initialized with the correct tables and schema when the website is first built. The Products table under `ProductContext` is used to store information on all products displayed on the site and can be modified by the website owner. `RecTest` is updated upon each purchase and contains counts of purchased products, used to display top sellers on the Home Page.
## Modifying Home Page Recommendations
Within `ProductContext` is a Categories table used to store information on the types of products in the Products table. The category bar on the website pulls information from this table. In addition, the home page displays top sellers for certain major categories using JavaScript in the `Default.aspx` file. These categories can be changed by altering the headings and using different CategoryId's from the Category table as input to the displayCategory JavaScript function.
## Product Page Recommendations
The Recommendations database should be used to store product-specific recommendations, determined as ouput of the Azure ML model.

![](./Images/Recommendation.PNG)