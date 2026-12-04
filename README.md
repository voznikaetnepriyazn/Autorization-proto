# Authorization Service - Clothing Store

This repository contains the protocol buffer definition for the Authorization service used in the BuyerApp application.

## Overview

The Authorization service (defined in `sso.proto`) handles user authentication and authorization for the e-commerce platform. It manages user identities, permissions, and access control across different parts of the system.

## Proto File

The service definition is in `sso.proto` which defines the gRPC `auth.Auth` service. The proto file uses proto3 syntax and is located in the `proto` directory.

## Service Definition

The `auth.Auth` service provides the following 4 RPC methods:

### 1. Register
- **Description**: Registers a new user account
- **Request**: `RegisterRequest` - contains email and password
- **Response**: `RegisterResponse` - returns user_id

### 2. Login
- **Description**: Authenticates a user with email and password, returns authentication token
- **Request**: `LoginRequest` - contains email, password, and app_id
- **Response**: `LoginResponse` - returns token, user_id, and role

### 3. IsAdmin
- **Description**: Checks if a user has administrator privileges
- **Request**: `IsAdminRequest` - contains user_id
- **Response**: `IsAdminResponse` - returns boolean is_admin

### 4. ValidateToken
- **Description**: Validates an authentication token and returns user information
- **Request**: `ValidateTokenRequest` - contains token
- **Response**: `ValidateTokenResponse` - returns user_id, email, and role

## Message Types

### RegisterRequest
- `email` (string) - user email address
- `password` (string) - user password

### RegisterResponse
- `user_id` (bytes) - newly created user identifier

### LoginRequest
- `email` (string) - user email address
- `password` (string) - user password
- `app_id` (int32) - application identifier

### LoginResponse
- `token` (string) - authentication JWT token
- `user_id` (string) - user identifier
- `role` (string) - user role (e.g., "user", "admin")

### IsAdminRequest
- `user_id` (bytes) - user identifier to check

### IsAdminResponse
- `is_admin` (bool) - whether the user has admin privileges

### ValidateTokenRequest
- `token` (string) - authentication token to validate

### ValidateTokenResponse
- `user_id` (string) - validated user identifier
- `email` (string) - user email
- `role` (string) - user role

## Usage

The authorization service is integrated with other microservices in the BuyerApp application including:
- Customer Service
- Order Service
- Delivery Service
- Payment Service
- UserAccount Service

Each microservice calls the Authorization service to verify that authenticated users have the necessary permissions to access resources or perform actions.

## gRPC Service Endpoints

The full gRPC service path format is: `/auth.Auth/{MethodName}`

- `POST /auth.Auth/Register`
- `POST /auth.Auth/Login`
- `POST /auth.Auth/IsAdmin`
- `POST /auth.Auth/ValidateToken`

## Development

To work with the proto file:
1. Install protocol buffer compiler: `protoc`
2. The proto file uses standard JSON serialization for REST API compatibility
3. Generated Go code is available in `Autorization_proto/generated/` 