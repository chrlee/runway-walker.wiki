## 1. Introduction

### 1.1 Purpose
This technical design document outlines the architecture and components of the Runway Walker web application built using SvelteKit, Firebase for user authentication and database storage, and GraphQL for retrieving image data. The document provides an overview of the system's architecture, integration points, and important considerations.

### 1.2 Scope
The scope of this project includes the development of a web application that allows users to access and interact with a collection of images. Users can authenticate using Firebase, and the image data is retrieved from a GraphQL API.

## 2. Architecture Overview

### 2.1 Technology Stack
The technology stack for this project includes:

- **Svelte/SvelteKit**: As the front-end framework.
- **Firebase Authentication**: For user authentication.
- **Firestore**: For database storage.
- **GraphQL**: For querying API image data.

### 2.2 High-Level System Architecture
![High-Level Architecture](architecture.png)

The high-level architecture consists of the following components:

- **SvelteKit Frontend**: The web application's user interface and client-side logic.
- **Firebase Authentication**: Handles user registration and authentication.
- **Firebase Realtime Database**: Stores user data and application-related data.
- **GraphQL API**: Provides endpoints for querying image data.
- **External Image Storage**: Stores the actual image files.

## 3. Firebase Integration

Firebase offers solutions for both lightweight database storage and user authentication. Because of its ease of integration, Firebase is chosen as a good option for quickly building a working backend solution for the web application.

### 3.1 User Authentication
Firebase Authentication is used to handle user registration and authentication. Users can create accounts and log in using various methods, such as email/password, Google, or social media authentication.

### 3.2 Database Storage
Firestore is utilized to store user profiles, collections, and other application-specific data. Security rules should be implemented to ensure data privacy and access control.

## 4. GraphQL Integration

### 4.1 GraphQL API
The GraphQL API serves as the backend for retrieving image data. It should provide the necessary queries to fetch images by various criteria, such as season, brand, and category.

### 4.2 Image Data Retrieval
In order to minimize server hosting costs, the web application will call the GraphQL API from the client using the [`graphql-request`](https://www.npmjs.com/package/graphql-request) library. A lightweight graphql client should keep performance optimal while covering most use cases needed for querying image data. Images themselves will be stored externally with references in the GraphQL response.

## 5. SvelteKit Application

### 5.1 Project Structure
The SvelteKit application is organized into components, routes, and stores. The project structure follows best practices for code modularity and maintainability.

### 5.2 Routing
SvelteKit's routing system is used to define routes and route parameters. Each route should correspond to a specific page or view within the application.

Dynamic routing will be implemented for user specific pages as well as to match API request parameters when browsing through image data.

### 5.3 Components
Reusable Svelte components are created for building the user interface. These components should be organized logically and follow a consistent naming convention.

## 6. Security Considerations

Security is a paramount concern for this application:

- Firebase security rules should be implemented to ensure that only authenticated users can access certain data.
- Data transfer between the SvelteKit application and the GraphQL API should be encrypted using HTTPS.
- Input validation and sanitization should be performed on data received from users to prevent security vulnerabilities.

## 7. Deployment

The application should be deployed to a web hosting platform, and the choice of hosting service should consider factors like scalability, availability, and cost. Continuous integration and deployment (CI/CD) pipelines can be set up to automate deployment processes.

## 8. Conclusion

This technical design document provides an overview of the architecture and components of our SvelteKit web application integrated with Firebase for user authentication, Firestore for data storage, and a GraphQL API for image data retrieval. It outlines the key considerations and best practices for building a secure and scalable web application. The successful implementation of this design will result in a feature-rich and user-friendly web application for viewing and interacting with image collections.
