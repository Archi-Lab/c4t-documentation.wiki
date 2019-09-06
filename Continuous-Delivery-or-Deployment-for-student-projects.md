# Continuous Delivery or Deployment for student projects
In the following, we explain which deployment strategy we use to publish/deploy student projects within a course.
The difference between both methods is a tradeoff of flexibility for the participants and guidance/monitoring of the supervisors.

While Continuous Delivery enables the supervisors to check and evaluate the deployment before publishing it, it also suffers in flexibility for the students because they have to wait for the clearance of a supervisor to test their deployment.
On the other side, Continuous Deployment provides a maximum of flexibility for the students, due to the reason that every deployment will be automatically integrated and published, but the supervisors can not inspect the deployment before publishing. 

## Decision
We will use continuous deployment in the course "FAE". We want that students can test their new deployment right after committing changes to the services. Furthermore, the supervisors' afford lowers because they don't have to check every single deployment. If there is something wrong with a deployment, the supervisors still have the ability to remove a previous deployment or to shut down the entire service.