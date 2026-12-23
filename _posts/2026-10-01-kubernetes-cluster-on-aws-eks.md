---
layout: post
title: "Kubernetes Cluster on AWS EKS using eksctl"
author: pratyush
categories: [ Tutorial ]
image: assets/images/eksctl.webp
description: "Deploy a 2-Node Kubernetes Cluster on AWS EKS using eksctl"
comments: true
---

Amazon Elastic Kubernetes Service (EKS) makes it easy to run Kubernetes workloads without managing the Kubernetes control plane yourself. Here we will use the command line tool `eksctl`, which is the official Go-based command-line tool for Amazon Elastic Kubernetes Service (Amazon EKS). It simplifies creating, scaling, and managing Kubernetes clusters on AWS by automating infrastructure tasks like VPCs, IAM roles, and CloudFormation stacks.

## Step 1. Prerequisites
You need to make sure that the below tools and utilities are installed in your laptop. I am using AWS Cloudshell where AWS CLI and `kubectl` is preinstalled. I just needed to install `eksctl`.

1. Install AWS CLI
2. Install `kubectl`
3. Install `eksctl`
4. Create an IAM user and assign required policy
5. Generate Access key
6. Configure the IAM user to AWS CLI

### 1. Install AWS CLI
The AWS Command Line Interface (AWS CLI) is an open-source tool from Amazon Web Services that lets you manage and interact with AWS cloud services using text commands in your computer's terminal. Instead of clicking through the browser-based AWS Management Console, you can run commands directly from your shell to control your cloud resources.

```
# install cli
brew install awscli
```

### 2. Install Kubectl
`kubectl` is the official command-line tool for talking to a Kubernetes cluster's control plane through the Kubernetes API. You use it to deploy apps, inspect cluster state, change configurations, and troubleshoot running workloads.

```
brew install kubectl
```

### 3. Install eksctl
`eksctl` is the official Go-based command-line tool for creating and managing Amazon EKS (Elastic Kubernetes Service) clusters on AWS. Under the hood, it generates and submits AWS CloudFormation stacks so you can spin up a working cluster (including VPC networking, IAM roles, and node groups) from a single command or a YAML config file.
```
curl --silent --location "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp

mkdir -p ~/.local/bin

mv /tmp/eksctl ~/.local/bin

# check if eksctl is installed
eksctl version
0.231.0
```

### 4. Create an IAM user and assign required policy
Create a user called `eksctl-user`. There's no single AWS-managed policy that covers `eksctl`, below are the minimum two AWS-managed policies plus two custom ones.

**AWS managed policies**
1. `AmazonEC2FullAccess`: VPC, subnets, security groups, NAT gateway, launch templates, and EC2 nodes.
2. `AWSCloudFormationFullAccess`: eksctl creates the cluster and node group as CloudFormation stacks.
3. Create an inline policy EksFullAccess
```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "eks:*",
      "Resource": "*"
    },
    {
      "Action": [
        "ssm:GetParameter",
        "ssm:GetParameters"
      ],
      "Resource": [
        "arn:aws:ssm:*:<account_id>:parameter/aws/*",
        "arn:aws:ssm:*::parameter/aws/*"
      ],
      "Effect": "Allow"
    },
    {
      "Action": [
        "kms:CreateGrant",
        "kms:DescribeKey"
      ],
      "Resource": "*",
      "Effect": "Allow"
    },
    {
      "Action": [
        "logs:PutRetentionPolicy"
      ],
      "Resource": "*",
      "Effect": "Allow"
    }
  ]
}
```
4. Create an inline policy IamLimitedAccess
```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "iam:CreateInstanceProfile",
        "iam:DeleteInstanceProfile",
        "iam:GetInstanceProfile",
        "iam:RemoveRoleFromInstanceProfile",
        "iam:AddRoleToInstanceProfile",
        "iam:ListInstanceProfilesForRole",
        "iam:CreateRole",
        "iam:DeleteRole",
        "iam:GetRole",
        "iam:TagRole",
        "iam:UntagRole",
        "iam:AttachRolePolicy",
        "iam:DetachRolePolicy",
        "iam:PutRolePolicy",
        "iam:GetRolePolicy",
        "iam:DeleteRolePolicy",
        "iam:ListAttachedRolePolicies",
        "iam:CreateServiceLinkedRole",
        "iam:PassRole",
        "iam:GetOpenIDConnectProvider",
        "iam:CreateOpenIDConnectProvider",
        "iam:DeleteOpenIDConnectProvider",
        "iam:TagOpenIDConnectProvider",
        "iam:ListOpenIDConnectProviders"
      ],
      "Resource": "*"
    }
  ]
}
```

### 5. Generate Access key
Generate required Access key and AWS Secret for the user `eksctl-user` using the AWS Web Console.

### 6.Configure the IAM user to AWS CLI
```
aws configure

AWS Access Key ID: YOUR_ACCESS_KEY
AWS Secret Access Key: YOUR_SECRET_KEY
Default region name: us-east-1
Default output format: json

# check user configuration
aws sts get-caller-identity
{
    "UserId": "YOUR_IAM_USER_ID",
    "Account": "YOUR_IAM_ACCOUNT_ID",
    "Arn": "arn:aws:iam::YOUR_IAM_ACCOUNT_ID:user/eksctl-user"
}
```

## Step 2. Create the EKS cluster
This command creates the EKS control plane, VPC networking, IAM resources, and the two EC2 worker nodes.
```
eksctl create cluster \
--name cluster-nginx \
--nodegroup-name nodegroup-nginx \
--region ap-southeast-2 \
--node-type t2.medium \
--nodes 2

2026-11-12 10:53:51 [ℹ]  eksctl version 0.231.0
2026-11-12 10:53:51 [ℹ]  using region ap-southeast-2
2026-11-12 10:53:52 [ℹ]  setting availability zones to [ap-southeast-2b ap-southeast-2a ap-southeast-2c]
2026-11-12 10:53:52 [ℹ]  subnets for ap-southeast-2b - public:192.168.0.0/19 private:192.168.96.0/19
2026-11-12 10:53:52 [ℹ]  subnets for ap-southeast-2a - public:192.168.32.0/19 private:192.168.128.0/19
2026-11-12 10:53:52 [ℹ]  subnets for ap-southeast-2c - public:192.168.64.0/19 private:192.168.160.0/19
2026-11-12 10:53:52 [ℹ]  nodegroup "nodegroup-nginx" will use "" [AmazonLinux2023/1.34]
2026-11-12 10:53:52 [!]  Auto Mode will be enabled by default in an upcoming release of eksctl. This means managed node groups and managed networking add-ons will no longer be created by default. To maintain current behavior, explicitly set 'autoModeConfig.enabled: false' in your cluster configuration. Learn more: https://eksctl.io/usage/auto-mode/
2026-11-12 10:53:52 [ℹ]  using Kubernetes version 1.34
2026-11-12 10:53:52 [ℹ]  creating EKS cluster "cluster-nginx" in "ap-southeast-2" region with managed nodes
2026-11-12 10:53:52 [ℹ]  will create 2 separate CloudFormation stacks for cluster itself and the initial managed nodegroup
2026-11-12 10:53:52 [ℹ]  if you encounter any issues, check CloudFormation console or try 'eksctl utils describe-stacks --region=ap-southeast-2 --cluster=cluster-nginx'
2026-11-12 10:53:52 [ℹ]  Kubernetes API endpoint access will use default of {publicAccess=true, privateAccess=false} for cluster "cluster-nginx" in "ap-southeast-2"
2026-11-12 10:53:52 [ℹ]  CloudWatch logging will not be enabled for cluster "cluster-nginx" in "ap-southeast-2"
2026-11-12 10:53:52 [ℹ]  you can enable it with 'eksctl utils update-cluster-logging --enable-types={SPECIFY-YOUR-LOG-TYPES-HERE (e.g. all)} --region=ap-southeast-2 --cluster=cluster-nginx'
2026-11-12 10:53:52 [ℹ]  default addons metrics-server, vpc-cni, kube-proxy, coredns were not specified, will install them as EKS addons
2026-11-12 10:53:52 [ℹ]  
2 sequential tasks: { create cluster control plane "cluster-nginx", 
    2 sequential sub-tasks: { 
        2 sequential sub-tasks: { 
            1 task: { create addons },
            wait for control plane to become ready,
        },
        create managed nodegroup "nodegroup-nginx",
    } 
}
2026-11-12 10:53:52 [ℹ]  building cluster stack "eksctl-cluster-nginx-cluster"
2026-11-12 10:53:52 [ℹ]  deploying stack "eksctl-cluster-nginx-cluster"
2026-11-12 10:54:22 [ℹ]  waiting for CloudFormation stack "eksctl-cluster-nginx-cluster"
2026-11-12 10:54:52 [ℹ]  waiting for CloudFormation stack "eksctl-cluster-nginx-cluster"
2026-11-12 10:55:52 [ℹ]  waiting for CloudFormation stack "eksctl-cluster-nginx-cluster"
2026-11-12 10:56:52 [ℹ]  waiting for CloudFormation stack "eksctl-cluster-nginx-cluster"
2026-11-12 10:57:52 [ℹ]  waiting for CloudFormation stack "eksctl-cluster-nginx-cluster"
2026-11-12 10:58:52 [ℹ]  waiting for CloudFormation stack "eksctl-cluster-nginx-cluster"
2026-11-12 10:59:52 [ℹ]  waiting for CloudFormation stack "eksctl-cluster-nginx-cluster"
2026-11-12 11:00:52 [ℹ]  waiting for CloudFormation stack "eksctl-cluster-nginx-cluster"
2026-11-12 11:01:52 [ℹ]  waiting for CloudFormation stack "eksctl-cluster-nginx-cluster"
2026-11-12 11:01:53 [!]  recommended policies were found for "vpc-cni" addon, but since OIDC is disabled on the cluster, eksctl cannot configure the requested permissions; the recommended way to provide IAM permissions for "vpc-cni" addon is via pod identity associations; after addon creation is completed, add all recommended policies to the config file, under `addon.PodIdentityAssociations`, and run `eksctl update addon`
2026-11-12 11:01:53 [ℹ]  creating addon: vpc-cni
2026-11-12 11:01:53 [ℹ]  successfully created addon: vpc-cni
2026-11-12 11:01:53 [ℹ]  creating addon: kube-proxy
2026-11-12 11:01:54 [ℹ]  successfully created addon: kube-proxy
2026-11-12 11:01:54 [ℹ]  creating addon: coredns
2026-11-12 11:01:54 [ℹ]  successfully created addon: coredns
2026-11-12 11:03:54 [ℹ]  building managed nodegroup stack "eksctl-cluster-nginx-nodegroup-nodegroup-nginx"
2026-11-12 11:03:55 [ℹ]  deploying stack "eksctl-cluster-nginx-nodegroup-nodegroup-nginx"
2026-11-12 11:03:55 [ℹ]  waiting for CloudFormation stack "eksctl-cluster-nginx-nodegroup-nodegroup-nginx"
2026-11-12 11:04:25 [ℹ]  waiting for CloudFormation stack "eksctl-cluster-nginx-nodegroup-nodegroup-nginx"
2026-11-12 11:05:07 [ℹ]  waiting for CloudFormation stack "eksctl-cluster-nginx-nodegroup-nodegroup-nginx"
2026-11-12 11:06:26 [ℹ]  waiting for CloudFormation stack "eksctl-cluster-nginx-nodegroup-nodegroup-nginx"
2026-11-12 11:06:26 [ℹ]  waiting for the control plane to become ready
2026-11-12 11:06:27 [✔]  saved kubeconfig as "/home/cloudshell-user/.kube/config"
2026-11-12 11:06:27 [ℹ]  no tasks
2026-11-12 11:06:27 [✔]  all EKS cluster resources for "cluster-nginx" have been created
2026-11-12 11:06:27 [ℹ]  nodegroup "nodegroup-nginx" has 2 node(s)
2026-11-12 11:06:27 [ℹ]  node "ip-192-168-14-184.ap-southeast-2.compute.internal" is ready
2026-11-12 11:06:27 [ℹ]  node "ip-192-168-58-197.ap-southeast-2.compute.internal" is ready
2026-11-12 11:06:27 [ℹ]  waiting for at least 2 node(s) to become ready in "nodegroup-nginx"
2026-11-12 11:06:27 [ℹ]  nodegroup "nodegroup-nginx" has 2 node(s)
2026-11-12 11:06:27 [ℹ]  node "ip-192-168-14-184.ap-southeast-2.compute.internal" is ready
2026-11-12 11:06:27 [ℹ]  node "ip-192-168-58-197.ap-southeast-2.compute.internal" is ready
2026-11-12 11:06:27 [✔]  created 1 managed nodegroup(s) in cluster "cluster-nginx"
2026-11-12 11:06:27 [ℹ]  creating addon: metrics-server
2026-11-12 11:06:27 [ℹ]  successfully created addon: metrics-server
2026-11-12 11:06:28 [ℹ]  kubectl command should work with "/home/cloudshell-user/.kube/config", try 'kubectl get nodes'
2026-11-12 11:06:28 [✔]  EKS cluster "cluster-nginx" in "ap-southeast-2" region is ready
```

### Check Cluster info
```
eksctl get cluster
NAME            REGION          EKSCTL CREATED
cluster-nginx   ap-southeast-2  True
```

### Check Kubernetes Nodes
```
kubectl get nodes -o wide
NAME                                                STATUS   ROLES    AGE   VERSION                INTERNAL-IP      EXTERNAL-IP      OS-IMAGE                        KERNEL-VERSION                     CONTAINER-RUNTIME
ip-192-168-14-184.ap-southeast-2.compute.internal   Ready    <none>   17m   v1.34.12-eks-8418f54   192.168.14.184   3.25.180.97      Amazon Linux 2023.12.20261102   6.12.113-138.209.amzn2023.x86_64   containerd://2.3.7+unknown
ip-192-168-58-197.ap-southeast-2.compute.internal   Ready    <none>   17m   v1.34.12-eks-8418f54   192.168.58.197   32.236.192.143   Amazon Linux 2023.12.20261102   6.12.113-138.209.amzn2023.x86_64   containerd://2.3.7+unknown
```

![Cluster Overview](/assets/images/cluster-overview.png)

![Cluster Resources](/assets/images/cluster-resources.png)

![Cluster Compute](/assets/images/cluster-compute.png)

![Cluster Networking](/assets/images/cluster-networking.png)

![Cluster Adons](/assets/images/cluster-adons.png)

![Cluster Capabilities](/assets/images/cluster-capabilities.png)

## Step 3. Create the Nginx Deployment
Create a file nginx-deployment.yaml and issue the command `kubectl apply -f nginx-deployment.yaml`.
```
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx-deployment

spec:
  replicas: 2

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
```

## Step 4. Create the LoadBalancer Service
Create a file nginx-service.yaml and issue the command `kubectl apply -f nginx-service.yaml`.
```
apiVersion: v1
kind: Service

metadata:
  name: nginx-service

spec:
  type: LoadBalancer

  selector:
    app: nginx

  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

### Check Kubernetes Resources
```
kubectl get pods -o wide
NAME                                READY   STATUS    RESTARTS   AGE   IP               NODE                                               NOMINATED NODE   READINESS GATES
nginx-deployment-6f9664446b-bbqw4   1/1     Running   0          13m   192.168.72.232   ip-192-168-71-17.ap-southeast-2.compute.internal   <none>           <none>
nginx-deployment-6f9664446b-ph5qc   1/1     Running   0          13m   192.168.74.16    ip-192-168-71-17.ap-southeast-2.compute.internal   <none>           <none>

kubectl get svc -o wide
NAME            TYPE           CLUSTER-IP       EXTERNAL-IP                                                                    PORT(S)        AGE   SELECTOR
kubernetes      ClusterIP      10.100.0.1       <none>                                                                         443/TCP        42m   <none>
nginx-service   LoadBalancer   10.100.209.157   af5a88ebbb59b43fa9ad6eb662fd285a-2118475416.ap-southeast-2.elb.amazonaws.com   80:31163/TCP   56s   app=nginx
```

## Step 5. Access the Nginx application
```
http://af5a88ebbb59b43fa9ad6eb662fd285a-2118475416.ap-southeast-2.elb.amazonaws.com/
```
![Nginx App](/assets/images/nginx-app.png)

## Step 6. Clean up AWS resources
The EKS control planes, EC2 instances and load balancers incur charges, so remove the EKS cluster and associated resources provisioned by `eksctl`.
```
eksctl delete cluster \
--name cluster-nginx

2026-11-11 12:12:11 [ℹ]  deleting EKS cluster "cluster-nginx"
2026-11-11 12:12:11 [ℹ]  will drain 0 unmanaged nodegroup(s) in cluster "cluster-nginx"
2026-11-11 12:12:11 [ℹ]  deleted 0 Fargate profile(s)
2026-11-11 12:12:11 [✔]  kubeconfig has been updated
2026-11-11 12:12:11 [ℹ]  cleaning up AWS load balancers created by Kubernetes objects of Kind Service, Ingress, or Gateway
2026-11-11 12:12:12 [ℹ]  
2 sequential tasks: { delete nodegroup "nodegroup-nginx", delete cluster control plane "cluster-nginx" [async] 
}
2026-11-11 12:12:12 [ℹ]  will delete stack "eksctl-cluster-nginx-nodegroup-nodegroup-nginx"
2026-11-11 12:12:12 [ℹ]  waiting for stack "eksctl-cluster-nginx-nodegroup-nodegroup-nginx" to get deleted
2026-11-11 12:12:12 [ℹ]  waiting for CloudFormation stack "eksctl-cluster-nginx-nodegroup-nodegroup-nginx"
2026-11-11 12:12:42 [ℹ]  waiting for CloudFormation stack "eksctl-cluster-nginx-nodegroup-nodegroup-nginx"
2026-11-11 12:13:37 [ℹ]  waiting for CloudFormation stack "eksctl-cluster-nginx-nodegroup-nodegroup-nginx"
2026-11-11 12:14:07 [ℹ]  waiting for CloudFormation stack "eksctl-cluster-nginx-nodegroup-nodegroup-nginx"
2026-11-11 12:15:13 [ℹ]  waiting for CloudFormation stack "eksctl-cluster-nginx-nodegroup-nodegroup-nginx"
2026-11-11 12:16:39 [ℹ]  waiting for CloudFormation stack "eksctl-cluster-nginx-nodegroup-nodegroup-nginx"
2026-11-11 12:18:24 [ℹ]  waiting for CloudFormation stack "eksctl-cluster-nginx-nodegroup-nodegroup-nginx"
2026-11-11 12:22:02 [ℹ]  will delete stack "eksctl-cluster-nginx-cluster"
2026-11-11 12:22:02 [✔]  all cluster resources were deleted
```

> We have successfully created a two-node Kubernetes cluster on AWS EKS using eksctl and deployed a two-replica Nginx application. We also exposed the application externally using a Kubernetes LoadBalancer Service, allowing us to access Nginx through an AWS-provisioned load balancer.