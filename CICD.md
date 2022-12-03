This is home page for CICD

## Local dev deploy Workflow
1. Clone repo
2. Run make fetch env files 
3. Run make fetch last PG backup file from S3 bucket
4. Run make dcup_db 
5. Run make list_tables - to confirm DB was imported
6. Run make dcup remaining containers - wait 5 min email arrives

## Local pytest workflow
1. I have bash scripts + 1 python script to test modules
2. For module_1 sraper testing need to set up mocktests
3. For module_2 data_formater - need input file from scraped module
4. For module_3 ...

## Github deploy to EC2 instance for github actions
1. step pull code
2. step run pytests
3. step build 3 containers and push to ECR
4. step ssh to EC2 vm stop and delete containers
5. step to deploy need run only compose file + env file + database.ini files





