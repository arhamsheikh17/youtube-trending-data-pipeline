Bronze Bucket Name - yt-data-pipeline-bronze-layer-bucket-north-virginia
Silver Bucket Name - yt-data-pipeline-silver-layer-bucket-north-virginia
Gold Bucket Name -  yt-data-pipeline-gold-layer-bucket-north-virginia

Script Bucket - yt-data-pipeline-script-bucket-north-virginia

SNS ARN - arn:aws:sns:us-east-1:989864147584:yt-data-pipeline-alerts-sns:5c3a1323-e342-4d84-a53a-e738eb38ffec

Glue Bronze - yt_pipeline_bronze_dev
Glue Silver - yt_pipeline_silver_dev
Glue Gold -  yt_pipeline_gold_dev


--bronze_database  yt_data-pipeline-bronze-db
--bronze_table raw_statistics
--silver_bucket yt-data-pipeline-silver-layer-bucket-north-virginia
--silver_database yt-data-pipeline-silver-db
--silver_table clean_statistics

--silver_database yt-data-pipeline-silver-db
--gold_bucket yt-data-pipeline-gold-layer-bucket-north-virginia
--gold_database yt-data-pipeline-gold-db

step_function_name
   -- yt-data-pipeline-step-function,
   -- It's configuration is available in pipeline_orchestation.json(make sure to change functionName, resourcess,ARN, gluejobs_name,databases,bucket's_name according to your naming conventions)