# Continuous Delivery or Deployment for student projects
In the following, we explain which deployment strategy we use to publish/deploy student projects within a course.
The difference between both methods is a tradeoff of flexibility for the participants and guidance/monitoring of the supervisors.

While Continuous Delivery enables the supervisors to check and evaluate the deployment before publishing it, it also suffers in flexibility for the students because they have to wait for the clearance of a supervisor to test their deployment.
On the other side, Continuous Deployment provides a maximum of flexibility for the students, due to the reason that every deployment will be automatically integrated and published, but the supervisors can not inspect the deployment before publishing. 

## Decision
We will use continuous deployment in the course "FAE". We want that students can test their new deployment right after committing changes to the services. Furthermore, the supervisors' afford lowers because they don't have to check every single deployment. If there is something wrong with a deployment, the supervisors still have the ability to remove a previous deployment or to shut down the entire service.

### Usage of Continuous Deployment within the Student Projects.
For each student project, a predefined job in Jenkins is created. 
These jobs are connected to the GitHub repository and watching for actions on the repository.
Under the hood, a webhook is used to notify the Jenkins server. This webhook needs to be created in the GitHub repository, pointing to the following URL: https://build.archi-lab.io/github-webhook/

Each project contains a pipeline definition. This definition has specific stages:
 - Checkout project
 - Static code analysis
 - Autonomous code testing
 - Code packaging
 - Deployment

Due to the reason that we are using continuous deployment, it is important to have strict ruleset for each of these steps.
The most error must be caught, before the deployment of any new commit.
For further information about the creation of a pipeline see: https://github.com/Archi-Lab/archilab-jenkins
