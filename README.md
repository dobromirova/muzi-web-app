## MuziApp – Music Community Platform
MuziApp is a web application designed for music enthusiasts, allowing users to share and discover information about their favourite artists, singles, and albums.

Users can manually add music entries, explore content shared by other members, manage their personal profiles, and maintain a list of their favourite songs.

# Features
**Music Sharing:** Users can manually add information about singles and albums from their favourite artists.

**Music Discovery:** Browse music entries published by other users.

**User Profiles:** Access personal profiles and view individual contributions to the platform.

**Contribution Tracking:** Keep track of the number of songs shared by each user.

**Favourites:** Add and remove songs from a personal favourites list.

# Technical Implementation
The application was developed using Java and Spring Boot, following a layered MVC architecture.

The backend consists of:

- 5 entity models.
- Controllers, services, and repositories.
- Spring Data for database access.
- MySQL database integration.
- Spring Security for authentication and access management.
- A Song REST Controller providing endpoints to retrieve songs by their ID.
- Thymeleaf for server-side rendering.
- Internationalization (i18n) supporting English and Spanish.

The frontend consists of 11 web pages built using Thymeleaf templates and Bootstrap, with a customized design based on a Colorlib template.

# Technologies Used
- Java
- Spring Boot
- Spring Data
- Spring Security
- MySQL
- Thymeleaf
- Bootstrap
- HTML / CSS
