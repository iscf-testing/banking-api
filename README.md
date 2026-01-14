# Banking API Module

This module provides a REST API and integrated frontend for the banking system.

## Overview

The `banking-api` module provides:
- **REST API**: Spring Boot REST API for account and transaction management
- **Frontend**: Integrated HTML/CSS/JS frontend served from Spring Boot
- **DTOs**: Data Transfer Objects for API requests and responses

## Dependencies

This module depends on:
- `banking-core` (version 1.0.0) - for domain models and exceptions
- `banking-account` (version 1.0.0) - for account management
- `banking-transaction` (version 1.0.0) - for transaction processing
- Spring Boot 2.7.18 - for REST API framework

## Module Structure

```
banking-api/
├── src/
│   ├── main/
│   │   ├── java/com/banking/api/
│   │   │   ├── BankingApiApplication.java
│   │   │   ├── config/
│   │   │   │   ├── ServiceConfig.java
│   │   │   │   └── WebConfig.java
│   │   │   ├── controller/
│   │   │   │   ├── AccountController.java
│   │   │   │   └── TransactionController.java
│   │   │   └── dto/
│   │   │       ├── AccountCreateRequest.java
│   │   │       ├── AccountResponse.java
│   │   │       ├── TransactionRequest.java
│   │   │       └── TransactionResponse.java
│   │   └── resources/
│   │       ├── application.properties
│   │       └── static/
│   │           ├── index.html
│   │           ├── css/
│   │           │   └── style.css
│   │           └── js/
│   │               └── app.js
│   └── test/
├── pom.xml
└── README.md
```

## Building

**Prerequisites**: All dependency modules must be built and installed first.

```bash
# Build and install dependencies in order
cd ../banking-core
mvn clean install

cd ../banking-account
mvn clean install

cd ../banking-transaction
mvn clean install

# Then build banking-api
cd ../banking-api
mvn clean install
```

## Running

```bash
mvn spring-boot:run
```

The API and frontend will be available at: `http://localhost:8080`

## API Endpoints

### Accounts
- `POST /api/accounts` - Create a new account
- `GET /api/accounts` - Get all accounts
- `GET /api/accounts/{accountId}` - Get account by ID
- `GET /api/accounts/customer/{customerId}` - Get accounts by customer ID
- `GET /api/accounts/{accountId}/balance` - Get account balance

### Transactions
- `POST /api/transactions/deposit` - Deposit money
- `POST /api/transactions/withdraw` - Withdraw money
- `POST /api/transactions/transfer` - Transfer money between accounts
- `GET /api/transactions/account/{accountId}` - Get transactions for an account
- `GET /api/transactions/{transactionId}` - Get transaction by ID

## Frontend

The frontend is integrated into the Spring Boot application and is served from `src/main/resources/static/`. It provides a modern web interface for:
- Account management
- Transaction processing (deposit, withdraw, transfer)
- Transaction history viewing
- Dashboard with account statistics

## Version

Current version: **1.0.0**

