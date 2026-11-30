# SonarQube Setup on AWS EC2 Using Docker Compose

## 1. Project Overview

This guide explains how to install and configure SonarQube on an AWS EC2 instance using Docker Compose.

SonarQube is a code quality and security analysis platform that helps developers identify bugs, vulnerabilities, code smells, and maintainability issues in their source code.

The setup covers:

- Docker and Docker Compose installation.
- SonarQube deployment using Docker Compose.
- PostgreSQL database configuration.
- Container and image verification.
- Accessing the SonarQube dashboard.
- Initial administrator account configuration.

## 2. Architecture

The deployment consists of two Docker containers:

1. **SonarQube:** Performs source code quality and security analysis.
2. **PostgreSQL:** Stores SonarQube application data.

Both containers communicate through the Docker Compose network.

## 3. Prerequisites

- AWS account.
- EC2 instance.
- SSH access to the EC2 instance.
- Docker Engine installed.
- Docker Compose installed.
- Required EC2 security group configuration.

## 4. SonarQube Setup

### Step 0: Install Docker and Docker Compose

Ensure Docker Engine and Docker Compose are installed and configured on your EC2 instance.

Verify Docker installation:

```bash
docker --version
```

Verify Docker Compose installation:

```bash
docker-compose --version
```

### Step 1: Create Docker Compose Configuration

A Docker Compose configuration file is provided in this repository:

```text
SonarQube-DockerCompose.yml
```

Before using it in your project, rename the file to:

```text
docker-compose.yaml
```

The configuration defines two services: SonarQube and PostgreSQL.

**Docker Compose Configuration:**

```yaml
version: "3.8"
name: mysonarqube

services:
  sonarqube:
    container_name: sonarqube
    image: sonarqube
    depends_on:
      - sonarqube-database
    environment:
      - SONARQUBE_JDBC_USERNAME=sonarqube
      - SONARQUBE_JDBC_PASSWORD=sonarpass
      - SONARQUBE_JDBC_URL=jdbc:postgresql://sonarqube-database:5432/sonarqube
    volumes:
      - sonarqube_conf:/opt/sonarqube/conf
      - sonarqube_data:/opt/sonarqube/data
      - sonarqube_extensions:/opt/sonarqube/extensions
      - sonarqube_bundled-plugins:/opt/sonarqube/lib/bundled-plugins
    ports:
      - 9000:9000

  sonarqube-database:
    container_name: sonarqube-database
    image: postgres:12
    environment:
      - POSTGRES_DB=sonarqube
      - POSTGRES_USER=sonarqube
      - POSTGRES_PASSWORD=sonarpass
    volumes:
      - sonarqube_database:/var/lib/postgresql
      - sonarqube_database_data:/var/lib/postgresql/data
    ports:
      - 5432:5432

volumes:
  sonarqube_database_data:
  sonarqube_bundled-plugins:
  sonarqube_conf:
  sonarqube_data:
  sonarqube_database:
  sonarqube_extensions:
```

**Configuration Explanation:**

| Configuration | Purpose |
|---|---|
| `services` | Defines the containers to be deployed. |
| `sonarqube` | Runs the SonarQube application. |
| `sonarqube-database` | Runs the PostgreSQL database. |
| `depends_on` | Establishes startup ordering between services. |
| `environment` | Configures database connection details and credentials. |
| `volumes` | Persists application and database data. |
| `ports` | Maps container ports to EC2 host ports. |
| `9000:9000` | Exposes the SonarQube web interface. |
| `5432:5432` | Exposes the PostgreSQL database port. |

**Database Connection:**

SonarQube connects to PostgreSQL using:

```text
jdbc:postgresql://sonarqube-database:5432/sonarqube
```

Here:
- `sonarqube-database` is the PostgreSQL service name.
- `5432` is the PostgreSQL port.
- `sonarqube` is the database name.

Docker Compose provides an internal network that allows containers to communicate using their service names.

**Persistent Volumes:**

Docker volumes are configured to preserve data even if containers are stopped or recreated.

- `sonarqube_conf`: SonarQube configuration.
- `sonarqube_data`: SonarQube application data.
- `sonarqube_extensions`: Installed extensions.
- `sonarqube_bundled-plugins`: Bundled plugins.
- `sonarqube_database_data`: PostgreSQL database files.
- `sonarqube_database`: Additional PostgreSQL storage mount.

### Step 2: Create Docker Images and Containers

Navigate to the directory containing `docker-compose.yaml` and execute:

```bash
docker-compose up -d
```

This command downloads the required images (if not already available), creates the containers, and starts the services in detached mode.

**Verify Docker images:**

```bash
docker images
```

**Verify running containers:**

```bash
docker ps
```

Ensure both containers are running successfully:

- `sonarqube`
- `sonarqube-database`

### Step 3: Access SonarQube Dashboard

Open your browser and navigate to:

```text
http://<your-ec2-public-ip>:9000
```

Replace `<your-ec2-public-ip>` with the public IP address of your EC2 instance.

Ensure inbound TCP port `9000` is configured in the EC2 security group. Restrict access to trusted IP addresses.

### Step 4: Initial Login and Password Configuration

Use the default administrator credentials:

| Field | Default Value |
|---|---|
| Username | `admin` |
| Password | `admin` |

After the first login:

1. SonarQube will prompt you to change the default password.
2. Set a new secure password.
3. Log in again using your updated credentials.

**Important:** Never keep the default administrator password in a production environment.

## 5. Setup Verification

Verify the following:

- [ ] Docker is installed and running.
- [ ] Docker Compose is installed.
- [ ] `docker-compose.yaml` is configured.
- [ ] SonarQube Docker image is downloaded.
- [ ] PostgreSQL Docker image is downloaded.
- [ ] Both containers are running.
- [ ] SonarQube dashboard is accessible.
- [ ] Default administrator password is changed.
- [ ] Login with updated credentials is successful.

## 6. Security and Production Considerations

- Avoid exposing PostgreSQL port `5432` publicly. SonarQube can access PostgreSQL through the internal Docker network.
- Use secure environment variables or Docker secrets for database credentials.
- Pin specific SonarQube and PostgreSQL image versions instead of using floating image tags.
- Configure PostgreSQL health checks to ensure database readiness before SonarQube starts.
- Configure regular backups of persistent volumes.

## 7. Conclusion

SonarQube has been deployed on AWS EC2 using Docker Compose with PostgreSQL as its external database.

The SonarQube dashboard is accessible, and the initial administrator configuration is complete.

The environment is ready for further configuration, including project creation, quality profiles, quality gates, and integration with Jenkins CI/CD pipelines.
