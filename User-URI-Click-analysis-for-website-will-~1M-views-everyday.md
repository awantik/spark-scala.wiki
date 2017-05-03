## Part I
### High Level Design
* Kafka gets URI/product from web server & streams it to our Product ( Spark running on Lambda Architecture )
* The Streaming Spark Module gets URI's & show live analysis for each URI/product.
* The Batch Spark Module will show daily, weekly, monthly or yearly product analysis.

#### Narasimha
* Subscribe to Kafka & get data. Buffer for 50 MB, then put it in HIVE using spark.
* Show daily, weekly & yearly analysis.

#### Arijit
* Subscribe to Kafka & get data. Do live analysis for each URI/product
* Use structured streaming for this

#### Ankit
* Make kafka avilable.
* Design client parts for both stream & batch.

  
