# 💸 Money Transfer Service with Apache Kafka

A simple Spring Boot microservices application that demonstrates reliable money transfers between accounts using Apache Kafka as the event backbone.

## 📌 Overview

The project is structured as a set of independent services communicating through Kafka topics to ensure event-driven consistency and data reliability when handling financial transactions (deposits, withdrawals, transfers).

## 🏗️ Modules

- Core – shared classes for events and error handling.

- DepositService – handles incoming deposits into accounts.

- WithdrawalService – processes outgoing withdrawals from accounts.

- TransferService – coordinates money transfers from sender to recipient.

- MockService – a lightweight mock service for testing and simulation.

## ⚡ Features

- Event-driven architecture with Kafka producers/consumers.

- Strong reliability via Kafka’s replication and acknowledgment settings.

- Modular design for easy extension or replacement of services.

- Includes simple REST controllers, service logic, and error handling.

## 🚀 Tech Stack

- Java 17+

- Spring Boot (microservices, REST, JPA)

- Apache Kafka (event streaming & reliability)

- H2 (test database)

- Gradle (build tool)