# AWS design exercises, August 2025

Three small AWS designs from when I was learning cloud architecture. They are study work, not running products.

| Folder | What is there | What is not |
|---|---|---|
| [Health_Metrics_Tracker](Health_Metrics_Tracker) | Diagram, write-up and a CloudFormation template for a daily health data pipeline | The Lambda functions in the template are placeholders: they do not call Garmin, Withings or MyFitnessPal |
| [Receipts_Processor](Receipts_Processor) | Lambda code that reads receipts with Textract, stores them in DynamoDB and sends an email, from a Tech With Lucy tutorial | Infrastructure code |
| [Sea_Temperature](Sea_Temperature) | Diagram and write-up of a load-balanced web app across three zones | Code |
