# Disco

To be able to discover where our process might have further improvement potential, we decided for preparing process mining with Disco. The representations below should be considered as preparation for later monitoring. Today's results should be taken with caution, as the underlying data does not represent real-world data and are limited to two process instances. 

We gathered the data via the following link: https://drugtracker.herokuapp.com/rest/history/activity-instance. Next, the data was transformed into an [Excel-File](https://github.com/DigiBP/Team-Chillon-Castle/blob/master/Project%20Artifacts/Chillon_DrugTracker_Eventlog_16.12.xlsx), modified, and finally uploaded to Disco/Tableau. 

## Absolute Frequency

* Left picture: Activities & Path set to 0%
* Right picture: Activities & Path set to 100%

The only difference between the two images is that the right one includes the service tasks "Send Pharmacy Mail" and "Send ePharmacy Mail". This difference represents also the only deviation from Camunda. But overall we can say, that the process seems to follow the general path of Camunda (but keep in mind, only 2 instances).

<img src="https://user-images.githubusercontent.com/67758661/102398314-67671d80-3fdf-11eb-8849-ebb479fa8502.jpg" width="345"/> <img src="https://user-images.githubusercontent.com/67758661/102398354-76e66680-3fdf-11eb-97da-29ae2b0406ac.jpg" width="425"/> 

## Total Duration (Performance)

* Left picture: Activities & Path set to 0%
* Right picture: Activities & Path set to 100%

The key insight here is that external services, which require the extra involvement of a person outside the system, need a lot of time (Pharmacy & Patient Confirmation). These should be definitely considered for further automation/improvements.

<img src="https://user-images.githubusercontent.com/67758661/102398940-3a673a80-3fe0-11eb-87f0-ec57fae41490.jpg" width="345"/> <img src="https://user-images.githubusercontent.com/67758661/102398977-46eb9300-3fe0-11eb-9d34-a1d8af74984f.jpg" width="425"/> 

# Tableau Dashboard

With Tableau, the Chillon DrugTracker Team can gain insight into the process by tracking KPI's which fulfill the business needs. 
In the following, an example of such a dashboard is given.  

From the process log file, the following variables are used to set up the dashboard: 
* activityName
* activityType
* processInstanceId
* startTime
* endTime
* durationInMillis
* completeScope

For the time being, we would track the following KPIs: 
1. Number of Activities performed by Name and Type 
2. Number of Process Instances per Month 
3. Average Duration in Millis per ActivityName
4. Number of Completed Process Instances (Note: The visualization is the focus for this point. The calculation is not yet optimal)

<img width="1073" alt="Bildschirmfoto 2020-12-16 um 22 00 02" src="https://user-images.githubusercontent.com/67758661/102405928-1b6da600-3fea-11eb-8a25-ed8c6a7d9405.png">
