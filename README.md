# BasicWeb Registration Form

A modern, responsive web application for user registration with SQLite database integration.

## 🚀 Features

- **User Registration Form** with the following fields:
  - Full Name (required)
  - Gender selection (Male, Female, Other, Prefer not to say)
  - Email address with validation (required)
  - Country selection from dropdown (17+ countries)
- **SQLite Database** for data persistence
- **Real-time Form Validation**
- **Responsive Design** that works on desktop and mobile
- **User List Display** to view registered users
- **Modern UI** with gradient backgrounds and smooth animations

## 📋 Prerequisites

- Node.js (v14 or higher)
- npm (Node Package Manager)
- Web browser (Chrome, Firefox, Safari, Edge)

## 🛠️ Installation

1. Clone the repository:
```bash
git clone https://github.com/Samind2/mybasicweb.git
cd mybasicweb
```

2. Install dependencies:
```bash
npm install
```

## 🚦 Running the Application

### Option 1: Node.js/Express Server
```bash
npm start
# or
node server.js
```

### Option 2: Python Server (Alternative)
```bash
python app.py
```

The application will be available at `http://localhost:3000` (Node.js) or `http://localhost:8000` (Python).

## 📁 Project Structure

```
BasicWeb/
├── public/
│   ├── index.html          # Main registration form
│   └── styles.css          # CSS styling
├── server.js               # Node.js/Express server
├── app.py                 # Python server (alternative)
├── package.json           # Node.js dependencies
├── registration.db        # SQLite database (auto-created)
├── start_server.bat       # Windows batch file to start server
└── README.md              # This file
```

## 🎯 Usage

1. **Registration Process:**
   - Fill in all required fields (Name, Gender, Email, Country)
   - Click "Register" button
   - Success message will appear upon successful registration

2. **View Registered Users:**
   - Click "Load Users" button to display all registered users
   - Users are displayed in a table format with timestamps

3. **Form Validation:**
   - All fields are required
   - Email must be in valid format
   - Duplicate emails are not allowed

## 🗄️ Database Schema

The SQLite database (`registration.db`) contains a `users` table with the following structure:

| Column     | Type    | Description                    |
|------------|---------|--------------------------------|
| id         | INTEGER | Primary key (auto-increment)  |
| name       | TEXT    | User's full name              |
| gender     | TEXT    | Selected gender               |
| email      | TEXT    | Email address (unique)        |
| country    | TEXT    | Selected country              |
| created_at | DATETIME| Registration timestamp        |

## 🎨 Design Features

- **Modern Gradient Background** with purple/blue theme
- **Card-based Layout** with shadow effects
- **Responsive Grid System** that adapts to screen size
- **Smooth Animations** and hover effects
- **Form Validation Indicators** (red/green borders)
- **Success/Error Messages** with auto-hide functionality

## 🔧 API Endpoints

| Method | Endpoint   | Description                    |
|--------|------------|--------------------------------|
| GET    | /          | Serve main registration page   |
| POST   | /register  | Register a new user           |
| GET    | /users     | Get list of all registered users |

## 📱 Responsive Design

The application is fully responsive and works on:
- Desktop computers (1200px+)
- Tablets (768px - 1199px)
- Mobile phones (320px - 767px)

## 🛡️ Security Features

- **Input Validation** on both client and server side
- **Email Format Validation** using regex
- **SQL Injection Prevention** using parameterized queries
- **Unique Email Constraint** in database
- **Error Handling** for database operations

## 🌍 Supported Countries

The country dropdown includes:
- Thailand
- United States
- United Kingdom
- Canada
- Australia
- Germany
- France
- Japan
- South Korea
- Singapore
- Malaysia
- Vietnam
- Philippines
- Indonesia
- India
- China
- Other

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 📧 Contact

- GitHub: [@Samind2](https://github.com/Samind2)
- Repository: [mybasicweb](https://github.com/Samind2/mybasicweb)

## 🙏 Acknowledgments

- Built with modern web technologies
- SQLite for lightweight database solution
- Responsive design principles
- Modern CSS gradients and animations

---

**Note:** This is a basic web application for learning purposes. For production use, consider implementing additional security measures, user authentication, and data encryption.