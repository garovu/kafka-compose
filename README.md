# Kafka Compose Learning Project

This project demonstrates how to deploy Apache Kafka using Docker Compose for local development and learning purposes.

## Features

- Deploys Kafka cluster using Docker Compose by using Kraft and Zookeeper
- Dashboard for Kafka management using `kafka-ui`
- Monitoring and management capabilities using Grafana and Prometheus (optional)

## Getting Started

1. **Clone the repository:**

   ```bash
   git clone https://github.com/garovu/kafka-compose.git
   cd kafka-compose
    ```

2. **Start the services:**

    ```bash
    docker-compose up -d
    ```

3. **Access Kafka:**
    Kafka will be running on `localhost:9092`. You can use any Kafka client to connect to it.

4. **Stop the services:**

    ```bash
    docker-compose down
    ```

## Configuration

The configuration for Kafka and Zookeeper can be found in the `single.compose.yml` file. You can modify the settings as needed for your local environment.
