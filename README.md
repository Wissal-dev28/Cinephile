
# 🎬 Cinephile

### A Movie Discovery and Management Web Application

Cinephile is a web application that allows users to discover movies, explore detailed movie information, search by title or genre, and manage their personal movie collections.

Built with **Java 17, Spring Boot, Thymeleaf, and MySQL**, the application integrates the **TMDB API** to retrieve movie information.

---

## 📸 Application Preview

### 1. Authentication

Users can create an account and securely log in to access the application.

**Login**

![Login](screenshots/01-login.png)

**Registration**

![Registration](screenshots/02-registration.png)

### 2. Movie Discovery

The home page provides access to different movie categories:

- Popular
- Currently Playing
- Top Rated
- Upcoming

![Home Page](screenshots/03-home.png)

### 3. Movie Details

Users can explore detailed information about each movie, including its release date, popularity, genres, poster, cast, and trailer.

They can also:
- Add or remove movies from their favorites.
- Add movies to their watchlist.
- Read and submit reviews and ratings.
- Discover similar movies.

![Movie Details](screenshots/04-movie-details.png)

### 4. Movie Search

Find movies using their title or genre.

**Search by title**

![Search by Title](screenshots/05-search-by-title.png)

**Search by genre**

![Search by Genre](screenshots/06-search-by-genre.png)

### 5. Personal Movie Collections

**Favorites**

Keep track of movies you like.

![Favorites](screenshots/07-favorites.png)

**Watchlist**

Save movies you want to watch and mark them as watched.

![Watchlist](screenshots/08-watchlist.png)

### 6. Logout

Users can securely log out of their accounts.

![Logout](screenshots/09-logout.png)

---

## ✨ Main Features

- User registration and authentication.
- Movie discovery through different categories.
- Movie search by title and genre.
- Detailed movie information.
- Movie trailers and cast information.
- Favorites management.
- Personal watchlist management.
- User reviews and ratings.
- Similar movie recommendations.
- Logout functionality.

---

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Backend | Java 17, Spring Boot 3.0.6 |
| Frontend | Thymeleaf, HTML, CSS |
| Database | MySQL |
| ORM | Spring Data JPA, Hibernate |
| Security | Spring Security |
| External API | TMDB API |
| HTTP Client | Spring WebClient |
| Build Tool | Maven |

---

## 🏗️ Application Architecture

The application follows a layered architecture to separate responsibilities and improve maintainability.

- **Controller Layer:** Handles incoming HTTP requests.
- **Service Layer:** Contains application business logic.
- **Repository Layer:** Manages database operations through Spring Data JPA.
- **Entity Layer:** Defines the application's database entities.
- **View Layer:** Uses Thymeleaf templates to render the user interface.

---

## ⚙️ Installation and Setup

### Prerequisites

Make sure you have installed:

- Java JDK 17
- MySQL
- Git
- A TMDB API key

### 1. Clone the repository

```bash
git clone https://github.com/Wissal-dev28/Cinephile.git
```

### 2. Navigate to the project directory

```bash
cd Cinephile
```

### 3. Create the MySQL database

Create a database in MySQL for the application.

```sql
CREATE DATABASE cinephile;
```

### 4. Configure environment variables

The application requires the following environment variables:

| Variable | Description |
|---|---|
| `DB_URL` | MySQL database connection URL |
| `DB_USERNAME` | MySQL username |
| `DB_PASSWORD` | MySQL password |
| `TMDB_API_KEY` | Your TMDB API key |

Example configuration:

```text
DB_URL=jdbc:mysql://localhost:3306/cinephile
DB_USERNAME=your_mysql_username
DB_PASSWORD=your_mysql_password
TMDB_API_KEY=your_tmdb_api_key
```

Set these variables in your environment before launching the application.

**Important:** Do not publish your database credentials or TMDB API key on GitHub.

### 5. Run the application

On Windows:

```bash
mvnw.cmd spring-boot:run
```

On Linux or macOS:

```bash
./mvnw spring-boot:run
```

### 6. Access the application

Open your browser and navigate to:

```text
http://localhost:8080
```

---

## 📁 Project Structure

```text
Cinephile/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── .../
│       │       ├── controllers/
│       │       ├── services/
│       │       ├── repositories/
│       │       ├── entities/
│       │       └── config/
│       │
│       └── resources/
│           ├── static/
│           ├── templates/
│           └── application.properties
│
├── screenshots/
│   ├── 01-login.png
│   ├── 02-registration.png
│   ├── 03-home.png
│   ├── 04-movie-details.png
│   ├── 05-search-by-title.png
│   ├── 06-search-by-genre.png
│   ├── 07-favorites.png
│   ├── 08-watchlist.png
│   └── 09-logout.png
│
├── pom.xml
├── mvnw
├── mvnw.cmd
└── README.md
```

---

## 🌐 External API

Movie information is retrieved using the [TMDB API](https://developer.themoviedb.org/docs).

This project uses TMDB data but is not endorsed or certified by TMDB.

---

## 👩‍💻 Author

**Wissal**

Full-Stack Java Developer

- GitHub: [@Wissal-dev28](https://github.com/Wissal-dev28)

---

⭐ If you find this project interesting, feel free to explore the repository!
