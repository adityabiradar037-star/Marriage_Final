Deployedlink-https://marriage-booking-production.up.railway.app/









# Marriage Hall Booking Management System

A web-based Marriage Hall Booking Management System developed using Java, Spring Boot, MySQL, HTML, CSS, JavaScript and Bootstrap.

The system allows users to manage marriage hall bookings, enter customer details, select halls, schedule event dates, specify hall capacity and rent amounts, and manage booking records. It also provides booking reports and booking management features.

## 1. Key Features

- Manage marriage hall booking details.
- Add, view, update and delete bookings.
- Store customer name and hall information.
- Select event dates for marriage hall bookings.
- Specify hall capacity and rent amount.
- Manage booking status (CONFIRMED, PENDING and CANCELLED).
- Validate customer names to accept only alphabetic characters and spaces.
- Validate event dates to allow only future dates.
- Ensure hall capacity is greater than 50.
- Ensure rent amount is greater than zero.
- Prevent double booking of the same hall on the same event date.
- Generate booking reports.
- Store booking information in a MySQL database.

## 2. Technologies Used

| Component | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| UI Framework | Bootstrap |
| Backend | Java 21, Spring Boot 3.4.2 |
| Database | MySQL 8 |
| ORM | Spring Data JPA / Hibernate |
| Validation | Jakarta Bean Validation |
| Build Tool | Maven |
| IDE | Eclipse / Spring Tools |
| Deployment | Localhost |
| Version Control | Git and GitHub |

## 3. Project Architecture

The application follows a layered architecture:

- **Presentation Layer:** MarriageHallController
- **Business Layer:** Service Layer
- **Persistence Layer:** MarriageHallRepository
- **DTO Layer:** HallBookingDTO
- **Entity Layer:** MarriageHallBooking
- **Database Layer:** MySQL

## 4. Database Setup

### Prerequisites

- JDK 21 or later
- MySQL 8
- Eclipse IDE or Spring Tools
- Maven

### Create the Database

Start MySQL and execute:

```sql
CREATE DATABASE MarriageHallBookings;
```

The application is configured to create or update the required database table automatically using JPA schema-generation settings.

### Configure Database Connection

For local development, configure the following environment variables:

| Variable | Description | Example |
|---|---|---|
| DB_URL | MySQL connection URL | jdbc:mysql://localhost:3306/MarriageHallBookings |
| DB_USERNAME | MySQL username | root |
| DB_PASSWORD | MySQL password | Your local MySQL password |

**Security:** Do not upload actual database passwords or other secrets to GitHub.

## 5. How to Run the Project Locally

1. Install JDK 21 or later and MySQL 8.
2. Open Eclipse or Spring Tools.
3. Import the project as an Existing Maven Project.
4. Configure the database connection in `application.properties`.
5. Make sure MySQL is running.
6. Locate `MarriageHallBookingApplication.java`.
7. Right-click and select **Run As → Java Application** or **Spring Boot App**.
8. Open the application in your browser:

http://localhost:8080

## 6. Built-in Booking Rules and Validations

- Customer names must contain only letters and spaces.
- Customer names cannot be blank.
- Hall names cannot be blank.
- Event dates must be in the future.
- Hall capacity must be greater than 50.
- Rent amount must be greater than zero.
- Booking status must be CONFIRMED, PENDING or CANCELLED.
- Duplicate hall bookings for the same event date are prevented.
- Input validation is handled using Jakarta Bean Validation.
- Invalid booking requests return HTTP 400.
- Booking records are stored in MySQL.

## 7. REST API Endpoints

**Base URL:** `/api/v1/hall-bookings`

| Operation | HTTP Method | Endpoint |
|---|---|---|
| Add booking | POST | `/api/v1/hall-bookings` |
| Display all bookings | GET | `/api/v1/hall-bookings` |
| Get booking by ID | GET | `/api/v1/hall-bookings/{id}` |
| Update booking | PUT | `/api/v1/hall-bookings/{id}` |
| Delete booking | DELETE | `/api/v1/hall-bookings/{id}` |
| Date report | GET | `/api/v1/hall-bookings/reports/date` |
| Hall report | GET | `/api/v1/hall-bookings/reports/hall` |
| Customer report | GET | `/api/v1/hall-bookings/reports/customer` |
| Hall information | GET | `/api/v1/hall-bookings/halls` |

*Note: Confirm the exact report query parameters and response codes from your controller implementation.*

### Sample Booking Request

POST `/api/v1/hall-bookings`

```json
{
  "customerName": "Ananya Rao",
  "hallName": "Royal Palace Hall",
  "eventDate": "2027-01-15",
  "hallCapacity": 500,
  "rentAmount": 75000,
  "bookingStatus": "CONFIRMED"
}
```

## 8. Live Demo

**Local Application:**

http://localhost:8080

**Deployment Platform:** Localhost

## 9. Screenshots

### Dashboard


![Dashboard](DASHBOARD.png)

### Add Hall Booking
![Add Hall Booking](ADDHALLBOOKING.png)

### Update Booking
![Update Booking](UPDATE.png)

### Delete Booking
![Delete Booking](DELETE.png)

## 10. Project Resources

- Frontend files: `src/main/resources/static`
- Application configuration: `src/main/resources/application.properties`
- Maven configuration: `pom.xml`
- Controller: `MarriageHallController.java`
- DTO: `HallBookingDTO.java`
- Entity: `MarriageHallBooking.java`
- Repository: `MarriageHallRepository.java`

## 11. Author Details

**Name:** Aditya  
**Project:** Marriage Hall Booking Management System  
**Department:** Computer Science and Engineering

---

**Marriage Hall Booking Management System | Academic Project**
