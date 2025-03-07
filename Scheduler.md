A scheduler automates the execution of tasks at predefined times or intervals. It is used to schedule recurring jobs, such as backups, report generation, or script execution, without manual intervention. Schedulers ensure that tasks run reliably and on time, improving efficiency and reducing the risk of human error in time-sensitive processes.

This project also uses schedulers to automatically execute tasks at a specific time.

## Sensor Status Update

This scheduler is run every three hours to update the status of the sensors. It retrieves all sensors, checks whether their last data received from the TTN and stored in the database is older than 72 hours and flags the sensor as ‘offline’ if it was inactive during this period.

## Watering Plan Status Update

This scheduler runs once every day to update the status of watering plans. It retrieves all watering plans with the status »active«, »planned«, or »unknown« and checks if the planned execution date is outdated (older than 24 hours). If so, the watering plan was not executed correctly, and its status is updated to »not completed«.

## Watering Status Update of trees and tree clusters

These schedulers are run once every day to update the watering status of trees and tree clusters. For trees, the scheduler retrieves all trees and checks if their watering status is »just watered«. If a tree’s last watering date is older than 24 hours, it updates the watering status. If the tree has a sensor, it calculates the current watering status using the sensor data; otherwise, it sets the status to »unknown«.

The same process is applied to tree clusters. For tree clusters, all trees within the cluster are checked. If a tree has a sensor, the »worst« watering status among all the trees in the cluster is applied to the cluster. If none of the trees have a sensor, the cluster's watering status is set to »unknown«.

The status »just watered« is set for all linked tree clusters and their trees whenever a watering plan is marked as completed. This status is used to give the sensors time to recalculate and send new values, ensuring that the watering status isn’t still showing as »very dry« immediately after watering. By temporarily setting the »just watered« status, the system is allowed to adjust and provide more accurate, updated feedback.