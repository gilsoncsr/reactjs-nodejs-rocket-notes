# Rocket Notes

A full-stack note-taking application built with React.js frontend and Node.js backend, featuring user authentication, note management, and file upload capabilities.

## 🎯 Project Overview

Rocket Notes is a comprehensive note-taking application that allows users to create, manage, and organize their notes with features like user authentication, note categorization, and file attachments. The application consists of a React.js frontend and a Node.js/Express backend with SQLite database.

## 🛠️ Technologies Used

### Frontend

- **React 18** - Modern React with hooks and functional components
- **React Router** - Client-side routing
- **Styled Components** - CSS-in-JS styling
- **Axios** - HTTP client for API communication
- **Vite** - Fast build tool and development server

### Backend

- **Node.js** - JavaScript runtime
- **Express.js** - Web application framework
- **SQLite** - Lightweight database
- **Knex.js** - SQL query builder
- **JWT** - JSON Web Tokens for authentication
- **Multer** - File upload middleware
- **bcryptjs** - Password hashing

## 📁 Project Structure

```
rocket-notes/
├── web/                       # Frontend React application
│   ├── src/
│   │   ├── components/        # Reusable React components
│   │   ├── pages/            # Page components
│   │   ├── routes/           # Routing configuration
│   │   ├── services/         # API services
│   │   ├── styles/           # Global styles and themes
│   │   └── hooks/            # Custom React hooks
│   ├── public/               # Static assets
│   ├── package.json          # Frontend dependencies
│   └── vite.config.js        # Vite configuration
├── server/                    # Backend Node.js application
│   ├── src/
│   │   ├── controllers/      # Request handlers
│   │   ├── routes/           # API routes
│   │   ├── database/         # Database configuration
│   │   ├── middleware/       # Custom middleware
│   │   ├── configs/          # Configuration files
│   │   └── utils/            # Utility functions
│   ├── database/             # SQLite database files
│   ├── tmp/                  # File uploads
│   └── package.json          # Backend dependencies
└── README.md                 # Project documentation
```

## 🚀 Features

### User Management

- **User Registration** - Create new accounts
- **User Authentication** - Login/logout functionality
- **Profile Management** - Update user information
- **Avatar Upload** - Profile picture management

### Note Management

- **Create Notes** - Add new notes with titles and content
- **Edit Notes** - Modify existing notes
- **Delete Notes** - Remove notes from the system
- **Note Categories** - Organize notes with tags
- **Search Notes** - Find notes by content or tags

### File Management

- **File Upload** - Attach files to notes
- **Image Support** - Upload and display images
- **File Storage** - Secure file storage system

## 🎨 Design Features

- **Modern UI** - Clean and intuitive interface
- **Responsive Design** - Works on all device sizes
- **Dark/Light Theme** - Theme switching capability
- **Professional Styling** - Consistent design language
- **User Experience** - Intuitive navigation and interactions

## 🚀 How to Run

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn package manager

### Backend Setup

```bash
cd server
npm install
npm run dev
```

### Frontend Setup

```bash
cd web
npm install
npm run dev
```

### Database Setup

```bash
cd server
npm run migrate
```

## 📱 Application Structure

### Frontend Pages

- **Sign In** - User authentication
- **Sign Up** - User registration
- **Home** - Notes dashboard
- **New Note** - Create note form
- **Note Details** - View and edit notes
- **Profile** - User profile management

### Backend API Endpoints

- **Authentication** - `/sessions` (POST)
- **Users** - `/users` (POST, PUT)
- **Notes** - `/notes` (GET, POST, PUT, DELETE)
- **Tags** - `/tags` (GET, POST, DELETE)
- **Files** - `/files` (static file serving)

## 🔧 Technical Features

### Frontend

- ✅ **React Hooks** - Modern React patterns
- ✅ **Context API** - State management
- ✅ **Custom Hooks** - Reusable logic
- ✅ **Responsive Design** - Mobile-first approach
- ✅ **Error Handling** - Graceful error management
- ✅ **Loading States** - User feedback

### Backend

- ✅ **RESTful API** - Standard API design
- ✅ **Authentication** - JWT-based security
- ✅ **File Upload** - Multer integration
- ✅ **Database** - SQLite with Knex.js
- ✅ **Validation** - Input validation and sanitization
- ✅ **Error Handling** - Comprehensive error management

## 🗄️ Database Schema

### Users Table

- `id` - Primary key
- `name` - User's full name
- `email` - Unique email address
- `password` - Hashed password
- `avatar` - Profile picture filename
- `created_at` - Account creation timestamp
- `updated_at` - Last update timestamp

### Notes Table

- `id` - Primary key
- `title` - Note title
- `description` - Note content
- `user_id` - Foreign key to users
- `rating` - Note rating (1-5)
- `created_at` - Note creation timestamp
- `updated_at` - Last update timestamp

### Tags Table

- `id` - Primary key
- `name` - Tag name
- `note_id` - Foreign key to notes
- `user_id` - Foreign key to users

## 🔐 Security Features

- **Password Hashing** - bcryptjs for secure password storage
- **JWT Authentication** - Secure token-based authentication
- **Input Validation** - Server-side validation
- **File Upload Security** - Secure file handling
- **CORS Configuration** - Cross-origin resource sharing

## 📊 Performance Features

- **Database Indexing** - Optimized queries
- **File Compression** - Efficient file storage
- **Caching** - Response caching strategies
- **Lazy Loading** - Component and route lazy loading
- **Code Splitting** - Optimized bundle sizes

## 🎯 Use Cases

This application is ideal for:

- **Personal Note Taking** - Individual note management
- **Team Collaboration** - Shared note systems
- **Project Documentation** - Project note organization
- **Learning Management** - Educational note systems
- **Content Management** - General content organization

## 🔗 API Documentation

### Authentication Endpoints

- `POST /sessions` - User login
- `POST /users` - User registration
- `PUT /users` - Update user profile

### Notes Endpoints

- `GET /notes` - List user notes
- `POST /notes` - Create new note
- `PUT /notes/:id` - Update note
- `DELETE /notes/:id` - Delete note

### Tags Endpoints

- `GET /tags` - List note tags
- `POST /tags` - Create tag
- `DELETE /tags/:id` - Delete tag

## 📈 Future Enhancements

- **Real-time Updates** - WebSocket integration
- **Note Sharing** - Collaborative features
- **Advanced Search** - Full-text search
- **Export Features** - PDF/Word export
- **Mobile App** - React Native version
