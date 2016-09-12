Detailed documentation can be found http://predictionio.incubator.apache.org/index.html

PredictionIO is a platform to provide machine learning as service. It contains several components such as `Event Store`, `Training Platform`, `Model Storage` and `Prediction Platform`.

![PredictionIO Architect](http://predictionio.incubator.apache.org/images/0.8-engine-data-pipeline-49b451b4.png)

In Pond environment, we use PostgreSql as events storage, because HBase doesn't support the request `get the latest record for a kind for events `