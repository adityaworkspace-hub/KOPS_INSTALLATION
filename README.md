# Kubernetes Cluster Deployment on AWS Using kOps

![AWS](https://img.shields.io/badge/AWS-Cloud-orange)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-blue)
![kOps](https://img.shields.io/badge/kOps-Cluster%20Management-purple)
![EC2](https://img.shields.io/badge/EC2-Deployed-success)
![NLB](https://img.shields.io/badge/Network%20Load%20Balancer-Configured-blue)
![Auto
Scaling](https://img.shields.io/badge/Auto%20Scaling-Configured-blue)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-orange)
![DevOps](https://img.shields.io/badge/DevOps-Lab-blue)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

# Kubernetes Cluster Deployment on AWS Using kOps

## Project Overview

This project demonstrates how to create, configure, validate, and delete
a Kubernetes cluster on AWS using kOps (Kubernetes Operations).

The cluster was deployed using Amazon EC2 instances and consists of one
control-plane node and two worker nodes.

The infrastructure and tools used include:

-   Amazon EC2
-   Kubernetes control plane and worker nodes
-   AWS Network Load Balancer (NLB)
-   AWS Auto Scaling Groups
-   Amazon S3 for kOps cluster state storage
-   AWS IAM
-   AWS CLI
-   kOps
-   kubectl
-   Ubuntu Linux
-   SSH

The objectives are to:

-   Install and configure kOps and kubectl.
-   Configure AWS access for kOps.
-   Create an S3 bucket for cluster state storage.
-   Generate SSH authentication keys.
-   Create a Kubernetes cluster using kOps.
-   Configure control-plane and worker instance groups.
-   Provision and verify AWS infrastructure.
-   Validate the Kubernetes cluster and nodes.
-   Establish SSH access to cluster instances.
-   Delete the cluster using kOps.

## Architecture and Cluster Configuration

The cluster contains one control-plane node and two worker nodes. The
control plane manages the cluster, while the worker nodes run
application workloads.

  Component           Configuration
  ------------------- -------------------------
  Control plane       1 EC2 instance
  Worker nodes        2 EC2 instances
  Instance type       c7i-flex.large
  Operating system    Ubuntu Server 24.04 LTS
  AWS Region          eu-west-1
  Availability Zone   eu-west-1a
  Cluster name        aditya.k8s.local
  Cluster manager     kOps

The AWS Network Load Balancer provides an endpoint for the Kubernetes
API. Amazon S3 stores the kOps cluster configuration and state.

## Services and Tools Used

-   Amazon EC2
-   Amazon VPC
-   AWS Network Load Balancer
-   AWS Auto Scaling Groups
-   AWS IAM
-   Amazon S3
-   AWS CLI
-   Kubernetes
-   kOps
-   kubectl
-   Ubuntu Linux
-   SSH

## Prerequisites

1.  Linux machine (Ubuntu).
2.  AWS account.
3.  AWS CLI installed and configured.
4.  kOps binary.
5.  kubectl binary.
6.  IAM permissions required by kOps.
7.  S3 bucket for cluster state storage.
8.  SSH key pair.

## Installation and Configuration

### Step 1 - Install kOps Binary

Download the kOps binary from the official kOps GitHub releases:

``` bash
curl -Lo kops https://github.com/kubernetes/kops/releases/download/$(curl -s https://api.github.com/repos/kubernetes/kops/releases/latest | grep tag_name | cut -d '"' -f 4)/kops-linux-amd64
```

Make the binary executable and move it into the system path:

``` bash
chmod +x ./kops
sudo mv ./kops /usr/local/bin/
```

Verify the installation:

``` bash
kops version
```

### Step 2 - Install kubectl Binary

Download kubectl:

``` bash
curl -Lo kubectl https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl
```

Make the binary executable and move it into the system path:

``` bash
chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin/
```

Verify the installation:

``` bash
kubectl version --client
```

## AWS IAM Configuration

### Step 3 - Create an IAM User for kOps

Create a dedicated IAM user for kOps to access AWS resources. The
original lab procedure lists these AWS managed policies:

-   AmazonEC2FullAccess
-   AmazonRoute53FullAccess
-   AmazonS3FullAccess
-   IAMFullAccess
-   AmazonVPCFullAccess

These are broad permissions used in this lab procedure. For production
environments, use appropriately scoped least-privilege permissions.

The original procedure creates an IAM group and attaches the policies:

``` bash
aws iam create-group --group-name kops

aws iam attach-group-policy \
  --policy-arn arn:aws:iam::aws:policy/AmazonEC2FullAccess \
  --group-name kops

aws iam attach-group-policy \
  --policy-arn arn:aws:iam::aws:policy/AmazonRoute53FullAccess \
  --group-name kops

aws iam attach-group-policy \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3FullAccess \
  --group-name kops

aws iam attach-group-policy \
  --policy-arn arn:aws:iam::aws:policy/IAMFullAccess \
  --group-name kops

aws iam attach-group-policy \
  --policy-arn arn:aws:iam::aws:policy/AmazonVPCFullAccess \
  --group-name kops
```

Create the IAM user, add it to the group, and create an access key:

``` bash
aws iam create-user --user-name kops
aws iam add-user-to-group --user-name kops --group-name kops
aws iam create-access-key --user-name kops
```

Keep the access key ID and secret access key secure. Never commit
credentials to GitHub.

### Step 4 - Configure AWS CLI

Configure the AWS CLI with the IAM user's credentials:

``` bash
aws configure
```

Verify the IAM users:

``` bash
aws iam list-users
```

Export the credentials as environment variables for kOps:

``` bash
export AWS_ACCESS_KEY_ID=$(aws configure get aws_access_key_id)
export AWS_SECRET_ACCESS_KEY=$(aws configure get aws_secret_access_key)
```

Do not place actual credentials in this README or in source control.

## S3 Cluster State Storage

### Step 5 - Create an S3 Bucket

Create an S3 bucket to store the Kubernetes cluster state. Use your own
globally unique bucket name:

``` bash
aws s3 mb s3://YOUR-UNIQUE-BUCKET-NAME --region eu-west-1
```

Enable bucket versioning:

``` bash
aws s3api put-bucket-versioning \
  --bucket YOUR-UNIQUE-BUCKET-NAME \
  --versioning-configuration Status=Enabled
```

The S3 bucket stores the kOps cluster configuration and state.

## SSH Authentication

### Step 6 - Generate an SSH Key Pair

Generate an SSH key pair for instance authentication:

``` bash
ssh-keygen
```

Keep the private key secure. Do not upload the private key to GitHub.

## Cluster Creation

### Step 7 - Configure Environment Variables

Set the cluster name:

``` bash
export NAME=aditya.k8s.local
```

Set the S3 state store, replacing the placeholder with your bucket name:

``` bash
export KOPS_STATE_STORE=s3://YOUR-UNIQUE-BUCKET-NAME
```

The `.k8s.local` suffix is used for a gossip-based cluster name in this
lab.

### Step 8 - Create the Kubernetes Cluster

Create the cluster in Availability Zone `eu-west-1a`:

``` bash
kops create cluster --zones eu-west-1a ${NAME}
```

For a cluster using multiple Availability Zones, specify the zones as a
comma-separated list.

### Step 9 - View Cluster Details

``` bash
kops get cluster
```

### Step 10 - Edit Cluster Configuration

``` bash
kops edit cluster ${NAME}
```

### Step 11 - Edit the Worker Instance Group

``` bash
kops edit ig --name=${NAME} nodes-eu-west-1a
```

The worker instance group used in this deployment is configured for two
worker instances.

### Step 12 - Edit the Control-Plane Instance Group

``` bash
kops edit ig --name=${NAME} control-plane-eu-west-1a
```

The control-plane instance group used in this deployment is configured
for one control-plane instance.

### Step 13 - Apply the Cluster Configuration

Apply the configuration and provision the AWS infrastructure:

``` bash
kops update cluster --name ${NAME} --yes
```

![Cluster Creation](images/cluster
creation.png)

The deployment provisions the AWS resources required by the cluster,
including EC2 instances, networking, load balancing, and Auto Scaling
Groups.

## AWS Infrastructure Verification

### Step 14 - Verify EC2 Instances

List EC2 instances in the AWS Ireland region:

``` bash
aws ec2 describe-instances --region eu-west-1
```

![EC2 Instances](images/ec2.png)

The cluster uses one control-plane instance and two worker-node
instances.

### Step 15 - Verify the Network Load Balancer

List load balancers:

``` bash
aws elbv2 describe-load-balancers --region eu-west-1
```

Display the load balancer name, type, state, and DNS name:

``` bash
aws elbv2 describe-load-balancers \
  --region eu-west-1 \
  --query 'LoadBalancers[*].[LoadBalancerName,Type,State.Code,DNSName]' \
  --output table
```

![Network Load Balancer](images/loadbalancers.png)

The cluster's Kubernetes API endpoint uses an AWS Network Load Balancer.

### Step 16 - Verify Auto Scaling Groups

List Auto Scaling Groups:

``` bash
aws autoscaling describe-auto-scaling-groups --region eu-west-1
```

Display group names and capacity settings:

``` bash
aws autoscaling describe-auto-scaling-groups \
  --region eu-west-1 \
  --query 'AutoScalingGroups[*].[AutoScalingGroupName,MinSize,MaxSize,DesiredCapacity]' \
  --output table
```

![Auto Scaling Groups](images/autoscaling.png)

The configured instance group capacities are:

  Instance group     Minimum   Maximum   Desired
  ---------------- --------- --------- ---------
  Control plane            1         1         1
  Worker nodes             2         2         2

These settings maintain the configured instance counts. They do not, by
themselves, establish CPU-based dynamic scaling policies.

### Step 17 - Verify IAM Users

``` bash
aws iam list-users
```

![IAM Users](images/iamusers.png)

### Step 18 - Verify the S3 Bucket

``` bash
aws s3 ls
```

![S3 Bucket](images/s3.png)

The S3 bucket is used as the kOps cluster state store.

## Kubernetes Cluster Validation

### Step 19 - Validate the Cluster

Validate the Kubernetes cluster and wait for it to become ready:

``` bash
kops validate cluster --wait 10m
```

![Cluster Validation](images/clustervalidation.png)

The validation output confirmed that all three nodes were ready:

``` text
INSTANCE GROUPS

NAME                            ROLE            MACHINETYPE     MIN     MAX     SUBNETS
control-plane-eu-west-1a        ControlPlane    c7i-flex.large  1       1       eu-west-1a
nodes-eu-west-1a                Node            c7i-flex.large  2       2       eu-west-1a

NODE STATUS

NAME                    ROLE            READY
i-05128cd862eed0844     node            True
i-0646f698323e5fe72     node            True
i-0f4440542e0f9995d     control-plane   True

Your cluster aditya.k8s.local is ready
```

### Step 20 - List Kubernetes Nodes and Labels

``` bash
kubectl get nodes --show-labels
```

This command displays the Kubernetes nodes and their assigned labels.

### Step 21 - Display Cluster Information

``` bash
kubectl cluster-info
```

This command displays information about the Kubernetes control plane and
cluster services.

## SSH Connection to Cluster Instances

### Step 22 - Establish an SSH Connection

SSH can be used to access cluster EC2 instances for system-level
inspection and troubleshooting.

Example:

``` bash
ssh -i ~/.ssh/id_rsa admin@PUBLIC_IP
```

Replace `PUBLIC_IP` with the reachable public IP address of the target
instance and use the correct SSH username and key for that instance.

If the instances do not have public IP addresses, use an approved
bastion host or another permitted private access method.

## Cluster Deletion

### Step 23 - Delete the Kubernetes Cluster

After completing the lab, delete the kOps-managed cluster:

``` bash
kops delete cluster --name aditya.k8s.local --yes
```

![Cluster Deletion](images/clusterdeletion.png)

This command deletes the cluster and its kOps-managed dependencies.
Depending on the resources created for the cluster, these can include:

-   Control-plane EC2 instances
-   Worker EC2 instances
-   Elastic Load Balancers
-   Auto Scaling Groups
-   Security groups
-   IAM resources created for the cluster
-   Route 53 records, if configured
-   VPC components created for the cluster, such as internet gateways
    and route tables

Important cleanup notes:

-   Confirm the cluster name before running the deletion command.
-   Back up any required workload data and configuration first.
-   The S3 state-store bucket may remain after cluster deletion. Check
    it separately and delete it only if it is no longer needed.
-   Resources created outside kOps management may need to be removed
    manually.
-   Check the AWS Billing dashboard after deletion for any remaining
    billable resources.

## Learning Outcomes

-   Installed and configured kOps on Ubuntu Linux.
-   Installed and configured kubectl.
-   Configured AWS CLI access.
-   Created an IAM user and group for kOps.
-   Configured IAM permissions for AWS infrastructure management.
-   Created an S3 bucket for Kubernetes state storage.
-   Enabled S3 bucket versioning.
-   Generated SSH authentication keys.
-   Created a Kubernetes cluster using kOps.
-   Configured control-plane and worker instance groups.
-   Provisioned Kubernetes infrastructure on AWS.
-   Verified the Network Load Balancer.
-   Verified Auto Scaling Groups and instance capacities.
-   Validated Kubernetes cluster health.
-   Listed Kubernetes nodes and labels.
-   Established SSH access to EC2 instances.
-   Deleted the Kubernetes cluster using kOps.

## Project Status

The Kubernetes cluster was successfully deployed and validated on AWS.

The validation confirmed:

-   1 control-plane node in Ready state.
-   2 worker nodes in Ready state.
-   3 out of 3 nodes reported Ready.

## Author

**ADITYA MANIVANNAN**

AWS Cloud \| DevOps
