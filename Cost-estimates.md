## SKU recommendations

The recommended SKUs for a production environment are:
* App Service: Standard (S1)
* SQL database: Standard (S0)

## Estimated cost

**IMPORTANT:** This is only an estimate, based on the recommendation above. Your actual costs may vary.

Prices were taken from the [Pricing calculator](https://azure.com/e/4e704982e54746a6b037e4ffc0abfbb6) on 16 April 2021, for the Australia Southeast region.

Use the Azure Pricing Calculator to model different service tiers and usage patterns.

Resource                                    | Tier | Load | Monthly price
---                                         | ---  | ---  | --- 
Storage account                             |  S   | < 1GB data, 1 000 000 operations | A$0.09
Bot Channels Registration                   | F0   | N/A  | Free
App Service Plan                            | S1   | 730 hours | A$126.29
App Service                                 | -    |      | (charged to App Service Plan)
Function App                                | -    |      | (charged to App Service Plan)
SQL database                                | S0   | 10 DTU, Size up to 250GB | A$22.23
Application Insights                        | -    | < 5GB data | (free up to 5 GB)
**Total**                                   |      |      | **A$148.60**
