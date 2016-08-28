# Project Overview
This project was created by [Arjun Narayan](https://www.github.com/arjunn11), Jon Seaman, and Rebekah Hess for the Summer 2016 Explore Internship at Microsoft on the Azure Service Bus team.

AzureEcommerceSample is an end-to-end e-commerce analytics platform that generates product recommendations using machine learning and provides the site owner with PowerBI dashboards to visualize purchase and click data from the website.

The goal is to provide owners of e-commerce website with a template demonstrating how they can use various Azure services to build a full-stack analytics platform for their website. This repo can be used as a code sample for how to implement and use different Azure services together, or can be easily [built and deployed](#getting-started-and-setup).

# Getting Started and Setup
## Prerequisites
### Website
 * [Node.js](https://nodejs.org/en/download/) - Make sure node and npm are available in path.
 * [Visual Studio 2015](https://www.visualstudio.com/)

## Building
 1. Install prerequisites
 1. Clone repo 
 2. Run `\Scripts\configure.ps1` - This will download submodules and typescript.
 3. Open `\WingtipToys\WingtipToys.sln`
 4. Build Solution

## Deploying to Azure

1. Install [Azure Powershell](https://github.com/Azure/azure-powershell)
1. Run `Scripts\deploy.ps1`
   * This will deploy the sql server, sql databases, the stream analytics job with
   outputs connected as well as the storage. It will not set up database schemas
   or connect an event hub to the stream analytics input.
2. Setup Stream analytics event hub input.
   * The input name for the event hub should be `EventInput`.
3. Setup Cognitive services account in the Azure portal and select the Recommendations API.
4. Setup the database tables using the [schemas](https://github.com/rebekahHess/AzureEcommerceSample/wiki/Azure-SQL-Databases,-Tables-&-Schemas).
5. Optional: Best Buy Data


# Project Components

**Front-end:**
+ [Website](https://github.com/rebekahHess/AzureEcommerceSample/wiki/Website)
+ [PowerBI](https://github.com/rebekahHess/AzureEcommerceSample/wiki/PowerBI)

**Back-end:**
+ [Event Hubs & Stream Analytics](https://github.com/rebekahHess/AzureEcommerceSample/wiki/Event-Hubs-&-Stream-Analytics)
+ [Recommendations Backend](https://github.com/rebekahHess/AzureEcommerceSample/wiki/Recommendations-Backend)

**Simulation/Testing:**
+ [Event Simulator](https://github.com/rebekahHess/AzureEcommerceSample/wiki/Event-Simulator)

**Databases:**
+ [Databases](https://github.com/rebekahHess/AzureEcommerceSample/wiki/Azure-SQL-Databases,-Tables-&-Schemas)

[![https://gyazo.com/6c7f3717f58b3b79f344ffbc93c03757](https://i.gyazo.com/6c7f3717f58b3b79f344ffbc93c03757.png)](https://gyazo.com/6c7f3717f58b3b79f344ffbc93c03757)
