# GitHub Streaks Tracker - Backend

Spring Boot backend service for tracking GitHub contribution streaks.

## Features

- Fetches GitHub contribution data using GraphQL API
- Calculates current streak information
- Returns formatted streak data for multiple users
- Cross-origin support for frontend integration

## Prerequisites

- Java 17 or higher
- Maven
- GitHub Personal Access Token

## Setup

1. **Create GitHub Token**:
   - Go to GitHub Settings → Developer settings → Personal access tokens
   - Generate a new token with `read:user` and `read:email` scopes
   - Copy the token

2. **Configure Environment**:
   - Create a `.env` file in the backend directory
   - Add your GitHub token: `GIT_TOKEN=your_actual_token_here`

3. **Run the Application**:
   ```bash
   ./mvnw spring-boot:run
   ```

## API Endpoints

### POST /api/streaks
Fetches streak information for GitHub users.

**Request Body**:
```json
{
  "usernames": ["octocat", "torvalds", "defunkt"]
}
```

**Response**:
```json
[
  {
    "username": "octocat",
    "currentstreak": 5,
    "lastCommitDate": "2024-01-15",
    "commitedToday": true
  }
]
```

## Configuration

- **Port**: 8080 (default)
- **CORS**: Enabled for `http://localhost:3000`
- **Logging**: DEBUG level for development

## Dependencies

- Spring Boot Web
- Spring Boot WebFlux (for HTTP client)
- Lombok (for DTOs)
- Dotenv Java (for environment variables)

## Development

The application uses:
- GitHub GraphQL API for contribution data
- WebClient for HTTP requests
- Spring Boot for REST API