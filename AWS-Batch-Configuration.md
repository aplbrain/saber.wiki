Below are a set of instructions to quickly set up a AWS Batch to work with saber's conduit tool. 
>You must have already cloned the saber repository to follow the steps described here. [see here].(https://github.com/aplbrain/saber/wiki/Local-Setup)

## AWS Batch general configuration. 
Before stepping through these instructions you must have an AWS account with administrative privileges. If you are not the admin of your AWS account, please see [here](#Iam-User-Not-Admin) the resource you need permissions to perform the tasks here.  

1. Download the file located at [https://github.com/aplbrain/saber/blob/master/conduit/config/saberAirflowGeneral.json](https://github.com/aplbrain/saber/blob/master/conduit/config/saberAirflowGeneral.json)
2. On your AWS Console open the [Cloudformation Service](https://console.aws.amazon.com/cloudformation/home?region=us-east-1#/stacks?filter=active)
3. Click on `Create Stack`
4. On the _Choose Template_ screen select `Upload a template to Amazon S3` option and upload the [saberConduitAirflow.json](https://github.com/aplbrain/saber-private/blob/conduit_saber/conduit/conduit_docker/config/saberConduitAirflow.json) file, then click `Next`.
5. On _Specify Details_ fill in the form with your desired Stack name, subnet ID and VPC ID then click `Next`.
   - To obtain your VPC ID travel to the [VPC Dashboard](https://console.aws.amazon.com/vpc/home?region=us-east-1#vpcs:sort=VpcId) and copy the VPC ID of your desired VPC (may be default) 
   - To choose a subnet ID travel to the [Subnets section](https://console.aws.amazon.com/vpc/home?region=us-east-1#subnets:sort=State) and copy the id of a subnet that belongs to the VPC ID you specified.
6. On the _Options_ window simply click `Next`.
7. Check off the acknowledgment box in the _Review_ screen. 
8. Click `Create`.

This will build all the resources necessary to run conduit airflow with the AWS Batch Backend with a general queue service name.

### AWS Batch specific queues. 
We recommend, as instructed above, to use the template file found [here](https://github.com/aplbrain/saber-private/blob/master/conduit/config/saberAirflowGeneral.json)
This template will create two batch job-queues along with two separate compute environments. 
- The [saber-job-queue](https://github.com/aplbrain/saber-private/blob/27a1c70b17284714d755f7c36f0cea9da3f36ae2/conduit/config/saberAirflowGeneral.json#L177) should be used for less intensive processes as it will use a general saber compute environment that makes use of the optimal instance for a specific job. 
- The [saber-gpu-job-queue](https://github.com/aplbrain/saber-private/blob/27a1c70b17284714d755f7c36f0cea9da3f36ae2/conduit/config/saberAirflowGeneral.json#L161) makes use of gpu enabled Ec2 instances on AWS and thus should be used cautiously to avoid high costs. 
You can read more about instance types [here](https://aws.amazon.com/ec2/instance-types/).

You will be able to choose which queue to send jobs to through your workflow.cwl and job.yml's as described here:
[Writing your own workflows](https://github.com/aplbrain/saber-private/wiki/Writing-your-own-workflows). Note that AWS only charges you for what you use, so simply having a job-queue or compute environment idle, does not have any extra costs.

We have also included an xbrain specific template file [here](https://github.com/aplbrain/saber-private/blob/master/conduit/config/saberAirflowXbrain.json)
To add more queues and monitor jobs you can go to the [Batch Dashboard](https://console.aws.amazon.com/batch/home?region=us-east-1#/dashboard)

### IAM User (Not Admin)
If you're an IAM user with non admin privileges please ask your admin to grant you access to the following resources:
 - Virtual Private Cloud (VPC)
 - Elastic Compute Cloud (EC2)  
 - Managed File Storage for EC2 (EFS)
 - Elastic Container Service (ECS)
 - Elastic Container Repositories (ECR)
 - Key Management Service (KMS)
 - AWS Batch 
 - Cloudformation
 - Simple Storage Service (S3)

Associated Policies attached to IAM User:
 -  AmazonElasticFileSystemFullAccess
 -  AmazonVPCFullAccess
 -  CloudformationFullAccess
 -  AmazonEC2ContainerRegistryFullAccess
 -  AWSBatchFullAccess
 -  AmazonEC2ContainerServiceFullAccess