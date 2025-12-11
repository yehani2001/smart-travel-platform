## Index NO: ICT/21/810
## Name: A.A.Y. A.Athukorala
## Assignment 02
# Smart Travel Booking Platform

## Overview
A microservice-based travel booking platform using Spring Boot 3+, Java 17+, REST APIs, WebClient, and Feign Clients.

## Microservices
1. User Service: Manages user data (CRUD operations). Runs on port 8080.
2. Flight Service: Manages flight data, availability, and seat reservations. Runs on port 8081.
3. Hotel Service: Manages hotel data, availability, and room reservations. Runs on port 8082.
4. Booking Service: Orchestrates the booking process (main service). Runs on port 8083.
5. Payment Service: Handles payment processing and confirms bookings. Runs on port 8084.
6. Notification Service: Simulates sending notifications (logs messages). Runs on port 8085.

## Folder Structure
smart-travel-platform ICT21810/
├── user-service/
├── flight-service/
├── hotel-service/
├── booking-service/
├── payment-service/
└── notification-service/
Each service contains subfolders for configs, controllers, dtos (requests/responses), entities, enums, exceptions, repositories, and services.

## Prerequisites
Java 17+
Maven
MySQL (local instance with databases: user_db, flight_db, hotel_db, booking_db, payment_db, notification_db)
Postman for testing

## Setup and Running

1. Clone the repository: git clone <repo-url>
2. For each service:
      Navigate to the service folder (e.g., cd user-service)
      Build: mvn clean install
      Run: mvn spring-boot:run or  use IDE)

3. Ensure application.yaml files are configured with correct DB credentials and base URLs for inter-service calls.
4. Access Swagger UI for each service:
    http://localhost:8080/swagger-ui.html -user-service
    http://localhost:8081/swagger-ui.html -flight-service
    http://localhost:8082/swagger-ui.html -hotel-service
    http://localhost:8083/swagger-ui.html -booking-service
    http://localhost:8084/swagger-ui.html -payment-service
    http://localhost:8085/swagger-ui.html -notification-service

## Architecture Diagram

+-------------------+     WebClient     +-------------------+
|   User Service    | <----------------- |   Booking Service |
|     (8080)        |                    |      (8083)       |
+-------------------+                    +-------------------+
^       |
|       | Feign Client
|       v
+-------------------+     Feign Client     |   +-------------------+
|  Flight Service   | <--------------------+   |   Hotel Service   |
|     (8081)        |                         |      (8082)       |
+-------------------+                         +-------------------+
^       |
|       | WebClient
|       v
+-------------------+     WebClient        |   +-------------------+
| Payment Service   | <-------------------+   | Notification Serv |
|     (8084)        |    (Call Payment)       |      (8085)       |
+-------------------+                         +-------------------+
^
| WebClient (Confirm)
|
+------------------- (back to Booking)

## Flow Diagram
![img.png](img.png)



## Communication Flow

1. Booking Service → User Service (WebClient)
2. Booking Service → Flight Service (Feign Client)
3. Booking Service → Hotel Service (Feign Client)
4. Booking Service → Notification Service (WebClient)
5. Payment Service → Booking Service (WebClient)

## Detailed Flow:

Booking Service → User Service (WebClient): Validates user existence by fetching user details.
Booking Service → Flight Service (Feign Client): Retrieves flight details, checks seat availability, and reserves seats upon confirmation.
Booking Service → Hotel Service (Feign Client): Retrieves hotel details, checks room availability, and reserves rooms upon confirmation.
Booking Service → Notification Service (WebClient): Sends notifications for pending and confirmed bookings.
Payment Service → Booking Service (WebClient): After processing payment, calls back to confirm the booking.

## Postman Collection
- Import 'Smart Travel Booking Platform-ICT21810.postman_collection' to your postman.
- Test all endpoints