# AWS CI/CD Pipeline Project

## 1. Project Overview

This project demonstrates how to build a CI/CD pipeline using AWS Developer Tools.

The objective is to automate the process of taking application source code from a repository, building it, and deploying it to an Amazon EC2 instance.

### AWS Services Used

1. **AWS CodeCommit** – Source code management.
2. **AWS CodeBuild** – Application build and testing.
3. **AWS CodeDeploy** – Application deployment.
4. **AWS CodePipeline** – End-to-end workflow automation.
5. **Amazon EC2** – Application hosting.
6. **Amazon S3** – Stores build artifacts.

**AWS Region:** US East (Ohio) – `us-east-2`

## 2. Architecture

```text
             Developer
                 |
                 v
          AWS CodeCommit
           Source Code
                 |
                 v
           AWS CodeBuild
          Build and Test
                 |
                 v
           Amazon S3
          Build Artifact
                 |
                 v
           AWS CodeDeploy
           Deployment
                 |
                 v
             Amazon EC2
          Apache Web Server
                 |
                 v
           Live Web Application
```

AWS CodePipeline will later coordinate these stages automatically.

## 3. Step 1 – Create CodeCommit Repository

Created an AWS CodeCommit repository.

| Configuration | Value |
|---|---|
| Repository name | `aws-cicd-demo` |
| Description | My first AWS CI/CD project |
| Region | `us-east-2` |
| Branch | `main` |

The repository stores the application source code and deployment configuration files.

### Project Structure

```text
aws-cicd-demo/
│
├── index.html
├── buildspec.yml
├── appspec.yml
│
└── scripts/
    ├── install.sh
    └── start.sh
```

### index.html

The HTML file contains the sample website that will be deployed to EC2.

```html
<!DOCTYPE html>
<html>
<head>
    <title>AWS CI/CD Demo</title>
</head>

<body>
    <h1>Welcome to AWS CI/CD Demo!</h1>

    <h2>Application deployed successfully.</h2>

    <p>This application is deployed using:</p>

    <ul>
        <li>AWS CodeCommit</li>
        <li>AWS CodeBuild</li>
        <li>AWS CodeDeploy</li>
        <li>AWS CodePipeline</li>
    </ul>

    <p>Version: 1.0</p>
</body>
</html>
```

### buildspec.yml

This file defines the commands executed by CodeBuild.

```yaml
version: 0.2

phases:
  install:
    commands:
      - echo "Installing dependencies"

  pre_build:
    commands:
      - echo "Preparing application"

  build:
    commands:
      - echo "Building application"
      - echo "Build successful"

  post_build:
    commands:
      - echo "Build completed successfully"

artifacts:
  files:
    - index.html
    - appspec.yml
    - scripts/**/*
```

### appspec.yml

This file defines the deployment instructions for CodeDeploy.

```yaml
version: 0.0

os: linux

files:
  - source: /
    destination: /var/www/html

hooks:
  AfterInstall:
    - location: scripts/install.sh
      timeout: 120
      runas: root

  ApplicationStart:
    - location: scripts/start.sh
      timeout: 60
      runas: root
```

### scripts/install.sh

```bash
#!/bin/bash

dnf install -y httpd

echo "Apache installation completed"
```

### scripts/start.sh

```bash
#!/bin/bash

systemctl enable httpd
systemctl restart httpd

echo "Apache server started"
```

## 4. Step 2 – Create CodeBuild Project

Created a CodeBuild project connected to the CodeCommit repository.

| Configuration | Value |
|---|---|
| Project name | `aws-cicd-build` |
| Source provider | AWS CodeCommit |
| Repository | `aws-cicd-demo` |
| Branch | `main` |
| Build specification | `buildspec.yml` |
| Environment | Managed Linux build environment |
| Service role | `codebuild-aws-cicd-role` |

### Build Process

CodeBuild performs the following operations:

1. Downloads source code from CodeCommit.
2. Reads `buildspec.yml`.
3. Executes the configured build commands.
4. Collects the application files as artifacts.
5. Stores the build output in Amazon S3.

### Expected Build Phases

- INSTALL
- PRE_BUILD
- BUILD
- POST_BUILD

The standalone build was configured to produce an S3 artifact for the deployment stage.

## 5. Step 3 – Launch EC2 Instance

Created an EC2 instance to host the application.

| Configuration | Value |
|---|---|
| Instance name | `aws-cicd-web-server` |
| AMI | Amazon Linux 2023 |
| Instance type | `t3.micro` |
| Region | `us-east-2` |
| Web server | Apache HTTP Server |

### Security Group Configuration

| Type | Port | Source |
|---|---:|---|
| SSH | 22 | My IP |
| HTTP | 80 | Anywhere IPv4 |

HTTP access allows users to access the deployed website through a browser.

### EC2 IAM Role

Created an EC2 instance role named:

`EC2-CodeDeploy-Role`

The role was intended to provide access to the deployment artifacts in S3.

## 6. Step 4 – Install CodeDeploy Agent

Connected to the EC2 instance using EC2 Instance Connect.

Updated the packages:

```bash
sudo dnf update -y
```

Installed prerequisites:

```bash
sudo dnf install ruby wget -y
```

Downloaded the CodeDeploy installer for the Ohio region:

```bash
cd /home/ec2-user

wget https://aws-codedeploy-us-east-2.s3.us-east-2.amazonaws.com/latest/install
```

Installed the agent:

```bash
chmod +x ./install

sudo ./install auto
```

Enabled and started the service:

```bash
sudo systemctl enable codedeploy-agent

sudo systemctl start codedeploy-agent
```

Verified the service:

```bash
sudo systemctl status codedeploy-agent
```

Expected status:

```text
Active: active (running)
```

## 7. Step 5 – Create CodeDeploy IAM Role

Created an IAM service role for CodeDeploy.

| Configuration | Value |
|---|---|
| Trusted entity | AWS service |
| Service | CodeDeploy |
| Role name | `CodeDeploy-Service-Role` |
| Managed policy | `AWSCodeDeployRole` |

This role allows CodeDeploy to perform deployment operations on supported compute targets.

**Important:** The CodeDeploy service role and the EC2 instance profile are separate IAM roles.

## 8. Step 6 – Create CodeDeploy Application

Created a CodeDeploy application.

| Configuration | Value |
|---|---|
| Application name | `aws-cicd-demo` |
| Compute platform | EC2/On-premises |
| Region | `us-east-2` |

## 9. Step 7 – Create Deployment Group

Created a deployment group inside the CodeDeploy application.

| Configuration | Value |
|---|---|
| Application | `aws-cicd-demo` |
| Deployment group | `aws-cicd-demo-dg` |
| Service role | `CodeDeploy-Service-Role` |
| Deployment type | In-place |
| Environment | Amazon EC2 instances |
| Instance selection | EC2 tags |
| Tag key | `Name` |
| Tag value | `aws-cicd-web-server` |
| Deployment configuration | `CodeDeployDefault.AllAtOnce` |
| Load balancing | Disabled |

The deployment group identifies the EC2 instance that will receive the application.

## 10. Current Project Progress

| Component | Progress |
|---|---|
| CodeCommit repository | Created |
| Application source files | Prepared |
| CodeBuild project | Created |
| EC2 instance | Created |
| CodeDeploy agent | Installation configured |
| CodeDeploy IAM role | Created |
| CodeDeploy application | Created |
| CodeDeploy deployment group | Created |
| Manual deployment test | Pending verification |
| CodePipeline | Not yet configured |

## 11. Remaining Steps

### Step 8 – Test Manual CodeDeploy Deployment

1. Locate the successful CodeBuild artifact in S3.
2. Open CodeDeploy.
3. Select `aws-cicd-demo`.
4. Open `aws-cicd-demo-dg`.
5. Click Create deployment.
6. Select the S3 artifact ZIP file.
7. Start the deployment.
8. Monitor the deployment status.

Expected result: Deployment status should show `Succeeded`.

### Step 9 – Verify the Application

After a successful deployment:

1. Open EC2 in AWS Console.
2. Select `aws-cicd-web-server`.
3. Copy its Public IPv4 address.
4. Open the following URL:

```text
http://YOUR_EC2_PUBLIC_IP
```

Expected result: The AWS CI/CD demo website should appear in the browser.

### Step 10 – Create AWS CodePipeline

Create a pipeline named:

`aws-cicd-pipeline`

Configure the stages:

| Stage | Provider |
|---|---|
| Source | AWS CodeCommit |
| Build | AWS CodeBuild |
| Deploy | AWS CodeDeploy |

Connect the existing resources:

- Repository: `aws-cicd-demo`
- Branch: `main`
- Build project: `aws-cicd-build`
- Deployment application: `aws-cicd-demo`
- Deployment group: `aws-cicd-demo-dg`

Configure the required pipeline service role and artifact store.

### Step 11 – Test Automatic Deployment

1. Modify `index.html`.
2. Change the website version from `1.0` to `2.0`.
3. Commit and push the changes to the `main` branch.
4. Open CodePipeline.
5. Observe the automatic pipeline execution.
6. Verify the updated website in the browser.

Expected workflow:

```text
Developer pushes code
        |
        v
CodeCommit
        |
        v
CodePipeline starts
        |
        v
CodeBuild
        |
        v
Build artifact
        |
        v
CodeDeploy
        |
        v
EC2 application updated
```

## 12. Learning Outcomes

After completing this project, you will understand:

1. How source code is stored using AWS CodeCommit.
2. How CodeBuild automates application builds.
3. How build artifacts are stored in Amazon S3.
4. How CodeDeploy deploys applications to EC2.
5. How IAM roles provide permissions between AWS services.
6. How CodePipeline automates the complete CI/CD workflow.
7. How code changes can automatically reach a running application.

## 13. Important Cleanup

After completing the demonstration:

- Delete the CodePipeline if no longer needed.
- Delete the CodeDeploy deployment group and application if no longer needed.
- Delete the CodeBuild project if no longer needed.
- Terminate the EC2 instance.
- Check for unused S3 artifacts and buckets.
- Review unused IAM roles and security groups.

Remember that EC2, EBS, S3, and other AWS resources may incur charges even after the demonstration is complete.
