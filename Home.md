Detailed documentation can be found http://predictionio.incubator.apache.org/index.html

PredictionIO is a platform to provide machine learning as service. It contains several components such as `Event Store`, `Training Platform`, `Model Storage` and `Prediction Platform`.

![PredictionIO Architect](http://predictionio.incubator.apache.org/images/0.8-engine-data-pipeline-49b451b4.png)

In Pond environment, we use PostgreSql as events storage, because HBase doesn't support the request `get the latest record for a kind of events`. This request is very useful for ETL jobs.

A PreictionIO server is typically running on Linux server. For office local development environment, we need to manually deploy the server onto the server 192.168.50.118. Please follow the steps below.

**Install PostgreSQL**
Please follow the instruction https://wiki.postgresql.org/wiki/YUM_Installation

**Install Other HBase, ElasticSerach and Spark**

1. SSH into 192.168.50.118
2. Execute `bash -c "$(curl -s https://raw.githubusercontent.com/actionml/PredictionIO/develop/bin/install.sh)"`
3. This command creates a folder `/var/PredictionIO` and downloads all the required components into `/var/PredictionIO/vendors` folder

**Build PredictionIO Assembly Jar from Pond Repository**

1. Connect to 192.168.50.118 winscp
2. Copy all the files under repository `PredictionIO` to folder `/var/PredictionIO.src/` on the remote server.
3. SSH into 192.168.50.118
4. Navigate to `/var/PredictionIO.src/`
5. Execute `bash make-distribution.sh`
6. Make 


AWS environment deployment is done by TeamCity and Chef Recipe. The cookbook is located at `Deployment/chef-repo/cookbooks/app_n4l_portal_recommendation`. 