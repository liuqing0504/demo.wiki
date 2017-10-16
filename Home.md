

#1.部署文档

***
需要下载:
       config: https://accenturecio08.visualstudio.com/BRIASolDel_7438/CDC%20Liquid_4/_git/Accenture.com_Analytics_Project?path=%2Fliu_qing%2Fconfig   
       job_properties:https://accenturecio08.visualstudio.com/BRIASolDel_7438/CDC%20Liquid_4/_git/Accenture.com_Analytics_Project?path=%2Fliu_qing%2Fjobproperies

shell:https://accenturecio08.visualstudio.com/BRIASolDel_7438/CDC%20Liquid_4/_git/Accenture.com_Analytics_Project?path=%2Fliu_qing%2Fshell%2Fintegration_production

talendjob:https://accenturecio08.visualstudio.com/BRIASolDel_7438/CDC%20Liquid_4/_git/Accenture.com_Analytics_Project?path=%2Fliu_qing%2Ftalend_job_New
需要用到的文件:
* CpiPlatform-1.0-SNAPSHOT    /home/ngap.app.acndotcom/project       sftp service
* AdobeDataClear.sh ， adobe_config_DV_90days.sh ，social_mediaDataToSource.sh   /home/ngap.app.acndotcom/spark          sftp service
* CpiProject.sql ，dropDatabases.sql  /home/ngap.app.acndotcom/script  sftp service
* sql.properties    /home/ngap.app.acndotcom/adobe/appconf/    TAC serivce
* job.properties     有两个，acndotcom22_adobe_dataClear 中存放在 hdfs: /data/raw/acndotcom/adobedataclear/
                             acndotcom22_adobe_config_firstTime 中存放在 hdfs: /data/raw/acndotcom/adobe_config/ 


#2.环境运行

***
* sftp service:  1. cd  /home/ngap.app.acndotcom/script
                 2. source globleConfig.sh
                 3. $hive -f dropDatabases.sql
                 4. $hive -f CpiProject.sql      ### 建表操作


#3.job 执行顺序

***
* acndotcom22_adobedata  需要传递startTime 和endTime，时间的范围就是adobe原始数据的范围，例如:startTime=2016-09-01 endTime=2017-06-30
检测:hadoop fs -ls /data/raw/cio/acndotcom/adobe  ,观察时间和日期是否正确

* acndotcom22_costauto 不需要传递参数
检测:select count(*) from acndotcom_7438_cost.display_impression_cost;
     select count(*) from acndotcom_7438_cost.productivity_cost;

* acndotcom22_socialMedia_auto 不需要传递参数
检测:show partitions acndotcom_7438_cost.Facebook_Organic;
     show partitions acndotcom_7438_cost.Twitter_Organic;

* acndotcom22_adobe_dataClear 不需要传递参数，如果需要跑不同时间，需要修改/data/raw/acndotcom/adobedataclear/job.properties，配置文件中的shell命令。
检测:show partitions acndotcom_7438_middle.adobe_data_basic;

* acndotcom22_adobe_firstTime 需要传递参数，startTime 和endTime，例如:startTime=2016-09-01 endTime=2017-06-30
检测:show partitions acndotcom_7438_middle.url_time;select count(*) from acndotcom_7438_middle.url_time;

* acndotcom22_socialMedia_firstTime,不需要传递参数
检测:show partitions acndotcom_7438_middle.merged_datasource_firstTime; select count(*) from acndotcom_7438_middle.merged_datasource_firstTime;

* acndotcom22_adobe_config_firstTime,不需要传递参数，如果需要跑不同时间，需要修改/data/raw/acndotcom/adobe_config/job.properties，配置文件中的shell命令。
检测:show partitions acndotcom_7438_middle.adobe_firstTime_data;show partitions acndotcom_7438_config.basic_firstTime_config

* acndotcom22_meger_database_firstTime_90New ,startTime=2016-09-01，如果没特殊要求，时间可以不用传递
检测:show partitions acndotcom_7438_final.data_visualization_firstTime;select count(1) from acndotcom_7438_final.data_visualization_firstTime;
select count(1) from  acndotcom_7438_final.page_titles_final_first;





  
                  


