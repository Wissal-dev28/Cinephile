# Cinephile --- Movie Discovery & Personal Watchlist

```{=html}
<p align="center">
```
`<strong>`{=html}Discover movies. Explore stories. Build your personal
watchlist.`</strong>`{=html}
```{=html}
</p>
```
```{=html}
<p align="center">
```
`<img src="https://img.shields.io/badge/Java-17-orange?logo=openjdk" alt="Java 17">`{=html}
`<img src="https://img.shields.io/badge/Spring%20Boot-3.0.6-6DB33F?logo=springboot" alt="Spring Boot 3.0.6">`{=html}
`<img src="https://img.shields.io/badge/Thymeleaf-Server--side%20rendering-005F0F?logo=thymeleaf" alt="Thymeleaf">`{=html}
`<img src="https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql&logoColor=white" alt="MySQL">`{=html}
`<img src="https://img.shields.io/badge/API-TMDB-01B4E4" alt="TMDB API">`{=html}
```{=html}
</p>
```

------------------------------------------------------------------------

## Overview

**Cinephile** is a movie discovery and management web application
developed with **Java and Spring Boot**. It provides users with a place
to explore movies, search for titles by name or genre, consult detailed
movie information, and organize their own movie collections.

The application integrates the **The Movie Database (TMDB) API** to
retrieve movie data and displays it through dynamic server-side web
pages built with **Thymeleaf**. Authenticated users can save favorites,
maintain a watchlist, mark movies as watched, and interact with movie
reviews.

## Key features

### 1. User authentication

-   Create a user account.
-   Sign in with registered credentials.
-   Sign out securely.
-   Authentication and access control handled with Spring Security.

### 2. Movie discovery

Browse several movie collections: - **Popular Movies** --- discover
popular titles. - **Now Playing** --- explore movies currently
playing. - **Top Rated** --- find highly rated movies. - **Upcoming**
--- preview upcoming releases.

### 3. Movie search

-   Search for movies by title.
-   Browse movies by selecting a genre.
-   Display results matching the selected search criteria.

### 4. Movie details and related content

For each selected movie, the application provides: - Title, release
date, popularity, genres, overview and poster. - Cast information,
including actor names and characters. - Access to the movie trailer. -
User reviews and ratings, with the possibility to submit a review. -
Similar or recommended movies.

### 5. Personal movie collection

-   Add movies to and remove movies from **Favorites**.
-   Add movies to and remove movies from the **Watchlist**.
-   Mark movies as already watched.
-   Navigate from a personal list to the corresponding movie details.

## Screenshots

The following screenshots are taken from the application's
implementation section in the project report.

### Authentication

  ------------------------------------------------------------------------------------
  Login                                  Registration
  -------------------------------------- ---------------------------------------------
  ![Login                                ![Registration
  interface](screenshots/01-login.png)   interface](screenshots/02-registration.png)

  ------------------------------------------------------------------------------------

### Home page and movie discovery

![Home page showing movie collections](screenshots/03-home.png)

The home page gives users access to popular, currently playing,
top-rated and upcoming movies.

### Movie details

![Movie details interface](screenshots/04-movie-details.png)

The details page brings together movie information and related content
such as cast, reviews, trailer access and similar movie suggestions.

### Search

  -----------------------------------------------------------------------------------------
  Search by title                              Search by genre
  -------------------------------------------- --------------------------------------------
  ![Search by                                  ![Search by
  title](screenshots/05-search-by-title.png)   genre](screenshots/06-search-by-genre.png)

  -----------------------------------------------------------------------------------------

### Personal movie lists

  -------------------------------------------------------------------------------------
  Favorites                                  Watchlist
  ------------------------------------------ ------------------------------------------
  ![Favorites                                ![Watchlist
  interface](screenshots/07-favorites.png)   interface](screenshots/08-watchlist.png)

  -------------------------------------------------------------------------------------

### Logout

![Logout interface](screenshots/09-logout.png)

## Technology stack

  Category                          Technologies
  --------------------------------- ---------------------------------
  Programming language              Java 17
  Backend framework                 Spring Boot 3
  Web interface                     Thymeleaf, HTML, CSS
  Authentication and security       Spring Security
  Database                          MySQL
  Persistence                       Spring Data JPA
  External movie data               TMDB API
  HTTP client                       Spring WebClient
  Build and dependency management   Maven
  Local development environment     Spring Tools for Eclipse, XAMPP

## Architecture

The application is organized into layers, each with a distinct
responsibility:

-   **Controllers** --- receive web requests and manage application
    navigation.
-   **Services** --- implement application logic and coordinate
    operations.
-   **Repositories** --- handle persistence and database access.
-   **Entities** --- represent the application's persistent data.
-   **Thymeleaf templates** --- render dynamic HTML pages on the server
    side.
-   **TMDB API integration** --- retrieves movie information from an
    external data source.

This separation helps keep the application structured, maintainable and
easier to evolve.

## Getting started

### Prerequisites

Make sure the following tools are available:

-   Java Development Kit (JDK) 17.
-   MySQL server.
-   A TMDB API key.
-   Maven, or use the Maven Wrapper included in this repository.

### 1. Clone the repository

``` bash
git clone https://github.com/Wissal-dev28/Cinephile.git
cd Cinephile
```

### 2. Configure the application

The application configuration expects these environment variables:

  Variable         Description
  ---------------- --------------------------------------------
  `DB_URL`         JDBC connection URL for the MySQL database
  `DB_USERNAME`    MySQL username
  `DB_PASSWORD`    MySQL password
  `TMDB_API_KEY`   TMDB API key

Set the variables in your operating system or in your IDE's run
configuration. Do not commit real credentials to Git.

Example placeholders:

``` text
DB_URL=jdbc:mysql://localhost:3306/your_database
DB_USERNAME=your_mysql_username
DB_PASSWORD=your_mysql_password
TMDB_API_KEY=your_tmdb_api_key
```

Create the MySQL database first, and make sure the JDBC URL matches your
local database configuration.

### 3. Run the application

**Windows**

``` bash
mvnw.cmd spring-boot:run
```

**macOS / Linux**

``` bash
./mvnw spring-boot:run
```

You can also import the project as a Maven project in Spring Tools for
Eclipse and run the Spring Boot application from the IDE.

When the application has started, open:

``` text
http://localhost:8080
```

## Security

-   Keep database credentials and API keys outside the source code.
-   Use environment variables or a local configuration mechanism
    excluded from version control.
-   Never publish real passwords, API keys or personal account
    information.
-   The configuration values shown above are placeholders, not working
    credentials.

## Project structure

``` text
Cinephile/
├── src/
│   ├── main/
│   │   ├── java/                 # Java application source code
│   │   └── resources/
│   │       ├── templates/        # Thymeleaf views
│   │       └── application.properties
│   └── test/                     # Application tests
├── .mvn/                         # Maven Wrapper configuration
├── mvnw
├── mvnw.cmd
├── pom.xml
├── README.md
└── screenshots/                  # README application screenshots
```

## Future improvements

Potential areas for further development include: - Expanding automated
test coverage. - Improving responsive design and accessibility. - Adding
pagination and more advanced search filters. - Further refining
validation and error handling.

## Author

**Wissal**\
[GitHub --- Wissal-dev28](https://github.com/Wissal-dev28)

## Movie data attribution

Movie information and images are provided by [The Movie Database
(TMDB)](https://www.themoviedb.org/).

This project uses the TMDB API but is not endorsed or certified by TMDB.
