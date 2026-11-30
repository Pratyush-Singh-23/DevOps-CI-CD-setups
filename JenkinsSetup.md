# Jenkins Setup on AWS EC2 Using Docker

## 1. Project Overview

This guide explains how to set up Jenkins using Docker on an AWS EC2 instance and configure a separate EC2 instance as a Jenkins worker (agent) node.

The setup covers:

- Jenkins installation using Docker.
- Docker Engine API configuration.
- Initial Jenkins configuration.
- Jenkins worker node creation and connection.
- Java and Git installation on the worker node.

## 2. Architecture

The setup consists of:

- **Jenkins Master (Controller):** Runs Jenkins inside a Docker container on an EC2 instance.
- **Jenkins Worker (Agent):** A separate EC2 instance that executes Jenkins jobs.

You can also use the same EC2 instance for both the controller and worker.

## 3. Prerequisites

- AWS account.
- EC2 instance for Jenkins.
- EC2 instance for the Jenkins worker (optional separate instance).
- Docker installed on the Jenkins EC2 instance.
- SSH access to both instances.
- Required security group rules.

## 4. Jenkins Setup

### Step 0: Configure Docker Engine API

Docker must be installed on the Jenkins EC2 instance.

Configure Docker Engine to accept API requests over TCP.

**1. Open the Docker systemd service file:**

```bash
vi /usr/lib/systemd/system/docker.service
```

**2. Find the `ExecStart=` line.**

Add the following option to the existing Docker startup command:

```bash
-H tcp://0.0.0.0:4243
```

**3. Reload systemd configuration:**

```bash
systemctl daemon-reload
```

**4. Restart Docker:**

```bash
systemctl restart docker
```

**Security Note:** This configuration exposes the Docker API over TCP without TLS. It is suitable only for a controlled lab environment with strict network restrictions. Never expose port 4243 publicly. Restrict access to trusted sources using security groups and use authenticated TLS or SSH for production environments.

### Step 1: Install Jenkins

Jenkins can be installed directly on a local system, provided Java (JDK) is installed.

Alternatively, run Jenkins using Docker.

**Run the following command:**

```bash
docker run -dit \
  --name jenkins \
  -v jenkins_home:/var/jenkins_home \
  -p 8080:8080 \
  -p 50000:50000 \
  --restart=on-failure \
  jenkins/jenkins:lts-jdk25
```



|   |
| - |

### Step 2: Access Jenkins Dashboard

Open a browser and navigate to:

```text
http://<your-ec2-public-ip>:8080
```

Replace `<your-ec2-public-ip>` with the public IP address of your Jenkins EC2 instance.

### Step 3: Retrieve Initial Administrator Password

Jenkins generates an initial administrator password during installation.

Retrieve it using:

```bash
docker exec -it jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

Copy the generated password and enter it into the Jenkins setup page.

### Step 4: Install Recommended Plugins

After administrator authentication:

1. Select **Install suggested plugins**.
2. Wait for the plugin installation to complete.
3. Create your first administrator account.
4. Complete the initial Jenkins configuration.

### Step 5: Create a Jenkins Worker Node

A Jenkins worker node (agent) is responsible for executing jobs assigned by the Jenkins controller.

You have two options:

- **Dedicated EC2 Instance:** Create a separate EC2 instance for the worker node.
- **Same EC2 Instance:** Use the existing Jenkins EC2 instance as both controller and worker.

For better isolation and scalability, a dedicated worker instance is recommended.

### Step 6: Install JDK on the Worker Node

Install Java on your Jenkins worker EC2 instance.

**Download JDK 25:**

```bash
wget https://download.oracle.com/java/25/latest/jdk-25_linux-x64_bin.rpm
```

**Install JDK:**

```bash
yum install -y ./jdk-25_linux-x64_bin.rpm
```

Verify Java installation:

```bash
java -version
```

### Step 7: Connect Worker Node to Jenkins Controller

After creating the worker node in Jenkins:

1. Open the worker node configuration page.
2. Follow the instructions displayed in the **Launch agent** section.
3. Execute the provided agent connection command on the worker EC2 instance with '&' to run as a background command.
4. Verify that the agent successfully connects to the Jenkins controller.

The worker node should show an online status in the Jenkins dashboard.

### Step 8: Install Git on the Worker Node

Install Git on the worker EC2 instance:

```bash
yum install git -y
```

Verify the installation:

```bash
git --version
```

Git is required for Jenkins jobs that clone source code repositories.

---

## 5. Setup Verification

At this stage, verify the following:

- [ ] Jenkins container is running.
- [ ] Jenkins dashboard is accessible.
- [ ] Initial administrator configuration is complete.
- [ ] Recommended plugins are installed.
- [ ] Jenkins worker node is created.
- [ ] Java is installed on the worker node.
- [ ] Worker node is connected and online.
- [ ] Git is installed on the worker node.

## 6. Conclusion

Jenkins has been installed using Docker on AWS EC2, and a worker node has been configured to execute Jenkins jobs.

The environment is now ready for the next stage: configuring Jenkins pipelines and automating CI/CD workflows.
