# GitStreak - GitHub Contribution Streak Tracker

A full-stack application for tracking GitHub contribution streaks with a beautiful, modern React frontend and a robust Spring Boot backend.

## 🚀 Features

- **Real-time Streak Tracking**: Monitor your GitHub contribution streaks in real-time
- **Multi-User Support**: Track multiple GitHub usernames simultaneously
- **Beautiful UI**: Modern, responsive design with glass morphism effects
- **Live Status**: Real-time connection status and API health monitoring
- **Visual Feedback**: Color-coded streak indicators and progress bars
- **Mobile Responsive**: Works perfectly on all devices

## 🏗️ Architecture

### Backend (Spring Boot)
- **Java 17+** with Spring Boot 3.x
- **GraphQL Integration** with GitHub API
- **RESTful API** endpoints
- **CORS Support** for frontend integration
- **Environment Configuration** for secure token management

### Frontend (React)
- **React 18** with modern hooks
- **Styled Components** for CSS-in-JS
- **Framer Motion** for smooth animations
- **React Icons** for beautiful iconography
- **Webpack** for module bundling

## 📋 Prerequisites

- Java 17 or higher
- Node.js 14 or higher
- npm or yarn
- GitHub Personal Access Token

## 🛠️ Installation & Setup

### 1. Clone the Repository
```bash
git clone <repository-url>
cd Ose-gitstreak
```

### 2. Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Create a `.env` file in the backend directory:
```bash
GIT_TOKEN=your_github_personal_access_token_here
```

3. Build and run the Spring Boot application:
```bash
./mvnw spring-boot:run
```

The backend will start on `http://localhost:8080`

### 3. Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

The frontend will start on `http://localhost:3000`

## 🔧 Configuration

### GitHub Token Setup

1. Go to GitHub Settings → Developer settings → Personal access tokens
2. Generate a new token with the following permissions:
   - `read:user`
   - `read:email`
3. Copy the token and add it to your `.env` file

### Environment Variables

**Backend (.env)**
```
GIT_TOKEN=your_github_personal_access_token_here
```

## 📡 API Endpoints

### Health Check
```
GET /api/streaks/health
```
Returns API health status

### Get Streaks
```
POST /api/streaks
Content-Type: application/json

{
  "usernames": ["username1", "username2"]
}
```

**Response:**
```json
[
  {
    "username": "username1",
    "currentstreak": 15,
    "lastCommitDate": "2024-01-15",
    "commitedToday": true
  }
]
```

## 🎨 UI Components

### Header
- App logo and branding
- Real-time connection status indicator
- Responsive navigation

### Streak Form
- Dynamic username input fields
- Add/remove multiple usernames
- Form validation and submission
- Loading states

### Streak List
- Beautiful card layout
- Color-coded streak numbers
- Progress indicators
- Responsive grid design

## 🎯 Usage

1. **Start Both Services**: Ensure both backend and frontend are running
2. **Enter Usernames**: Add one or more GitHub usernames in the form
3. **Fetch Streaks**: Click "Get Streaks" to retrieve contribution data
4. **View Results**: See beautiful streak cards with detailed information
5. **Track Progress**: Monitor your daily contribution status

## 🚀 Deployment

### Backend Deployment
```bash
cd backend
./mvnw clean package
java -jar target/streaks-0.0.1-SNAPSHOT.jar
```

### Frontend Deployment
```bash
cd frontend
npm run build
```
Serve the `dist` directory with your preferred web server.

## 🧪 Testing

### Backend Tests
```bash
cd backend
./mvnw test
```

### Frontend Tests
```bash
cd frontend
npm test
```

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 🔒 Security

- GitHub tokens are stored securely in environment variables
- CORS is properly configured for frontend-backend communication
- Input validation on both frontend and backend
- Secure API endpoints with proper error handling

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the ISC License.

## 🆘 Support

If you encounter any issues:

1. Check the console for error messages
2. Verify your GitHub token is valid
3. Ensure both services are running
4. Check network connectivity
5. Open an issue in the repository

## 🎉 Acknowledgments

- GitHub API for providing contribution data
- Spring Boot team for the excellent framework
- React team for the amazing frontend library
- All contributors and users of this project

---

**Happy Coding! 🚀** 