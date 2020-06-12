## Building Blocks

The building blocks section of this README constitutes of the dataset, technologies, platform, third party libraries and a high-level process flow diagram.

### Source Dataset

For this paper the source are the 3 datasets as mentioned blow from Azure Open Datasets (docs.microsoft.com, n.d.) which are hosted in the Azure Blob storage (storage/blobs/, n.d.) which provides a scalable, cost-efficient object storage in the cloud.

#### A. Chicago Safety Data  
Source: https://azure.microsoft.com/en-us/services/open-datasets/catalog/chicago-safety-data/

311 service requests from the city of Chicago, including historical sanitation code complaints, potholes reported, and streetlight issues. All open sanitation code complaints made to 311 and all requests completed since January 1, 2011. This dataset is orginally sourced from city of Chicago government (data.cityofchicago.org, n.d.).

![Chicago_data_str](https://github.com/microsoft/A-TALE-OF-THREE-CITIES/blob/master/images/Chicago_data_str.jpg)

#### B. Boston Safety Data  
Source: https://azure.microsoft.com/en-us/services/open-datasets/catalog/boston-safety-data/

This Dataset contains 311 calls reported to the city of Boston. This dataset contains historical records accumulated from 2011 to the present. This dataset is originially sourced from city of Boston government (data.boston.gov, n.d.). Reference Open Data Commons Public Domain Dedication and License (ODC PDDL) for the license of using this dataset.

![Boston_data_str](https://github.com/microsoft/A-TALE-OF-THREE-CITIES/blob/master/images/Boston_data_str.jpg)

#### C. NewYork City Safety Data  
Source: https://azure.microsoft.com/en-us/services/open-datasets/catalog/new-york-city-safety-data/

This dataset contains historical records of New York City 311 service requests accumulated from 2010 to the present. This dataset is origninally sourced from New York City government (data.cityofnewyork.us, n.d.).

![NewYorkCity_data_str](https://github.com/microsoft/A-TALE-OF-THREE-CITIES/blob/master/images/NewYorkCity_data_str.jpg)

#### Data Volume
![Data_Volume](https://github.com/microsoft/A-TALE-OF-THREE-CITIES/blob/master/images/Data_Volume.jpg)

### Technology and Platform

#### Azure Databricks
Azure Databricks is an Apache Spark-based analytics platform optimized for the Microsoft Azure cloud services platform. Azure Databricks is integrated with Azure to provide one-click setup, streamlined workflows, and an interactive workspace that enables collaboration between data scientists, data engineers, and business analysts (azure.microsoft.com, n.d.) .

#### SparkR
An R package that provides a light-weight frontend to use Apache Spark from R (spark.apache.org, n.d.) Provides a distributed DataFrame implementation that supports operations like selection, filtering, aggregation etc. (like R data frames, dplyr). Supports distributed machine learning using Spark MLlib. R programs can connect to a Spark cluster from RStudio, R shell, Rscript or other R IDEs.

#### SparkSQL
Spark SQL (spark.apache.org, n.d.) is a Spark module for structured data processing. Unlike the basic Spark RDD API, the interfaces provided by Spark SQL provide Spark with more information about the structure of both the data and the computation being performed. Internally, Spark SQL uses this extra information to perform extra optimizations. There are several ways to interact with Spark SQL including SQL and the Dataset API. When computing a result, the same execution engine is used, independent of which API/language you are using to express the computation.

#### Azure Blob Storage
Azure Blob Storage helps you create data lakes for your analytics needs and provides storage to build powerful cloud-native and mobile apps. Optimize costs with tiered storage for your long-term data, and flexibly scale up for high-performance computing and machine learning workloads (docs.microsoft.com, n.d.).

#### Azure Key Vault
Azure Key Vault Safeguard cryptographic keys and other secrets used by cloud apps and services. Secure key management is essential to protect data in the cloud.  Azure Key Vault is used to to encrypt keys and small secrets like passwords that use keys stored in hardware security modules (HSMs). https://docs.microsoft.com/en-us/azure/key-vault/general/overview


#### Libraries and Plugins
ggplot2, htmltools, htmlwidgets, leaflet with ESRI plugin, magrittr, 
fpp2, forecast, ggfortify , R base packages, tidyverse , anomalize