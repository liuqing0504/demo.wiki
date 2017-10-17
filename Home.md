

#1.Deployment document

***
need download:
       config: https://accenturecio08.visualstudio.com/BRIASolDel_7438/CDC%20Liquid_4/_git/Accenture.com_Analytics_Project?path=%2Fliu_qing%2Fconfig   
       job_properties:https://accenturecio08.visualstudio.com/BRIASolDel_7438/CDC%20Liquid_4/_git/Accenture.com_Analytics_Project?path=%2Fliu_qing%2Fjobproperies

shell:https://accenturecio08.visualstudio.com/BRIASolDel_7438/CDC%20Liquid_4/_git/Accenture.com_Analytics_Project?path=%2Fliu_qing%2Fshell%2Fintegration_production

talendjob:https://accenturecio08.visualstudio.com/BRIASolDel_7438/CDC%20Liquid_4/_git/Accenture.com_Analytics_Project?path=%2Fliu_qing%2Ftalend_job_New
Files to use:
* CpiPlatform-1.0-SNAPSHOT    /home/ngap.app.acndotcom/project           sftp service
* AdobeDataClear.sh ， adobe_config_DV_90days.sh ，social_mediaDataToSource.sh   /home/ngap.app.acndotcom/spark          
  sftp service
* CpiProject.sql ，dropDatabases.sql  /home/ngap.app.acndotcom/script    sftp service
* sql.properties    /home/ngap.app.acndotcom/adobe/appconf/       TAC serivce
* job.properties     two file，acndotcom22_adobe_dataClear Deposit hdfs: /data/raw/acndotcom/adobedataclear/
                             acndotcom22_adobe_config_firstTime Deposit hdfs: /data/raw/acndotcom/adobe_config/ 


#2.Environmental operation

***
* sftp service:  1. cd  /home/ngap.app.acndotcom/script
                 2. source globleConfig.sh
                 3. $hive -f dropDatabases.sql
                 4. $hive -f CpiProject.sql      ### Build table operation


#3.job Execution sequence

***
* acndotcom22_adobedata  Need to param startTime and endTime，The range of time is the range of adobe raw data，for example :startTime=2016-09-01 endTime=2017-06-30
check:hadoop fs -ls /data/raw/cio/acndotcom/adobe  ,Is the time and date correct?

* acndotcom22_costauto not need param
check:select count(1) from acndotcom_7438_cost.display_impression_cost;
     select count(1) from acndotcom_7438_cost.productivity_cost;

* acndotcom22_socialMedia_auto not need param
check:show partitions acndotcom_7438_cost.Facebook_Organic;
     show partitions acndotcom_7438_cost.Twitter_Organic;

* acndotcom22_adobe_dataClear not need param，If you need to run different times, you need to modify /data/raw/acndotcom/adobedataclear/job.properties 
check:show partitions acndotcom_7438_middle.adobe_data_basic;

* acndotcom22_adobe_firstTime not need param，startTime and endTime，for for example:startTime=2016-09-01 endTime=2017-06-30
check:show partitions acndotcom_7438_middle.url_time;select count(*) from acndotcom_7438_middle.url_time;

* acndotcom22_socialMedia_firstTime,not need param
check:show partitions acndotcom_7438_middle.merged_datasource_firstTime; select count(*) from acndotcom_7438_middle.merged_datasource_firstTime;

* acndotcom22_adobe_config_firstTime,not need param，If you need to run different times, you need to modify /data/raw/acndotcom/adobe_config/job.properties
check:show partitions acndotcom_7438_middle.adobe_firstTime_data;show partitions acndotcom_7438_config.basic_firstTime_config

* acndotcom22_meger_database_firstTime_90New ,startTime=2016-09-01，
check :show partitions acndotcom_7438_final.data_visualization_firstTime;select count(1) from acndotcom_7438_final.data_visualization_firstTime;
select count(1) from  acndotcom_7438_final.page_titles_final_first;





  
                  


