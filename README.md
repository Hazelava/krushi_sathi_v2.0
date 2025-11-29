# Krushi Sathi v2.0 - Agricultural Platform

A comprehensive agricultural platform connecting farmers, equipment sellers, and labourers. This platform enables farmers to rent equipment, hire labour, check weather forecasts, and view market prices. Sellers can list their equipment and manage bookings, while labourers can find job opportunities and manage applications.

## 🌟 Features Overview

### 👨‍🌾 **Farmer Features**
- **Equipment Rental** - Browse and rent agricultural equipment from sellers
- **Labour Hiring** - Post job requirements and hire agricultural labourers
- **Weather Forecast** - Get real-time weather updates for farming decisions
- **Market Prices** - Check current market prices for crops
- **Smart Diversification** - AI-powered crop diversification recommendations
- **Dashboard** - Manage all activities from a centralized dashboard

### 🚜 **Seller Features**
- **Equipment Management** - Add, edit, and manage equipment listings
- **Booking Requests** - View and manage rental booking requests from farmers
- **Inventory Tracking** - Track equipment availability and status
- **Revenue Dashboard** - Monitor earnings and booking statistics

### 👷 **Labourer Features**
- **Profile Setup** - Create detailed professional profiles with skills and experience
- **Job Browsing** - Browse available agricultural job opportunities
- **Application System** - Apply for jobs and track application status
- **Job Details** - View comprehensive job requirements and compensation
- **Application Management** - View and manage all job applications

### � **Admin Features**
- **Database Viewer** - View and manage all database records
- **User Management** - Monitor and manage all user accounts
- **System Analytics** - Track platform usage and statistics

### 🌐 **General Features**
- **Bilingual Support** - Full support for English and Kannada languages
- **Responsive Design** - Works seamlessly on desktop, tablet, and mobile
- **Secure Authentication** - Role-based access control for all user types
- **Real-time Updates** - Live data synchronization across the platform

## 🛠️ Tech Stack

### Frontend
- **React** 19.2.0 - Modern UI library
- **TypeScript** - Type-safe development
- **React Router DOM** 7.9.6 - Client-side routing
- **Vite** 6.2.0 - Lightning-fast build tool
- **Context API** - State management for language switching

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** 4.18.2 - Web application framework
- **SQLite** (via sql.js 1.8.0) - Lightweight database
- **CORS** 2.8.5 - Cross-origin resource sharing

### Development Tools
- **Concurrently** 8.2.2 - Run multiple commands simultaneously
- **@vitejs/plugin-react** - React support for Vite
- **TypeScript** 5.8.2 - Type checking and compilation

## 📋 Prerequisites

Before setting up the project, ensure you have:

- **Node.js** (v18 or higher) - [Download](https://nodejs.org/)
- **npm** (comes bundled with Node.js)
- **Git** - [Download](https://git-scm.com/)

### Verify Installation

```bash
node --version    # Should show v18.x.x or higher
npm --version     # Should show 9.x.x or higher
git --version     # Should show 2.x.x or higher
```

## 🚀 Installation & Setup

### For Windows Users

#### 1. **Install Node.js**
   - Download the Windows installer from [nodejs.org](https://nodejs.org/)
   - Run the installer and follow the setup wizard
   - **Important**: Check the box "Automatically install necessary tools"
   - Restart your computer after installation

#### 2. **Install Git**
   - Download Git for Windows from [git-scm.com](https://git-scm.com/)
   - Run the installer with default settings
   - Open **Git Bash** or **Command Prompt** to verify

#### 3. **Clone the Repository**
   ```bash
   # Using Git Bash or Command Prompt
   git clone https://github.com/alvinson-tech/krushi-sathi-v2.0.git
   cd krushi-sathi-v2.0
   ```

#### 4. **Install Dependencies**
   ```bash
   npm install
   ```
   This will install all required packages (may take 2-5 minutes).

#### 5. **Start the Application**
   ```bash
   npm run dev
   ```
   
   This command starts both servers:
   - **Backend API**: http://localhost:3001
   - **Frontend**: http://localhost:3000

#### 6. **Access the Application**
   Open your browser and navigate to:
   - **Main Website**: http://localhost:3000
   - **Admin Dashboard**: http://localhost:3000/#/admin/database

### For Mac/Linux Users

```bash
# 1. Clone the repository
git clone https://github.com/alvinson-tech/krushi-sathi-v2.0.git
cd krushi-sathi-v2.0

# 2. Install dependencies
npm install

# 3. Start the application
npm run dev

# 4. Open http://localhost:3000 in your browser
```

## 📁 Project Structure

```
krushi-sathi-v2.0/
├── server/                      # Backend server
│   ├── server.js               # Express server entry point
│   ├── database.js             # SQLite database configuration
│   ├── routes/                 # API route handlers
│   │   ├── users.js           # User authentication
│   │   ├── admin.js           # Admin operations
│   │   ├── farmer.js          # Farmer-specific routes
│   │   ├── seller.js          # Seller-specific routes
│   │   └── labourer.js        # Labourer-specific routes
│   └── krushi-sathi.db        # SQLite database (auto-generated)
│
├── pages/                       # React page components
│   ├── LandingPage.tsx         # Home page
│   ├── LoginPage.tsx           # Login interface
│   ├── RegistrationPage.tsx   # User registration
│   ├── DatabaseViewerPage.tsx # Admin database viewer
│   │
│   ├── farmer/                 # Farmer dashboard pages
│   │   ├── FarmerHomePage.tsx
│   │   ├── RentEquipmentPage.tsx
│   │   ├── HireLabourPage.tsx
│   │   ├── WeatherForecastPage.tsx
│   │   ├── MarketPricePage.tsx
│   │   └── SmartDiversificationPage.tsx
│   │
│   ├── seller/                 # Seller dashboard pages
│   │   ├── SellerHomePage.tsx
│   │   ├── AddEquipmentPage.tsx
│   │   ├── ManageEquipmentPage.tsx
│   │   └── BookingRequestsPage.tsx
│   │
│   └── labourer/               # Labourer dashboard pages
│       ├── LabourerHomePage.tsx
│       ├── ProfileSetupPage.tsx
│       ├── JobListingsPage.tsx
│       ├── JobDetailsPage.tsx
│       └── MyApplicationsPage.tsx
│
├── contexts/
│   └── LanguageContext.tsx     # Language switching (EN/KN)
│
├── services/
│   └── db.ts                   # Frontend API service layer
│
├── App.tsx                      # Main application component
├── index.tsx                    # Application entry point
├── types.ts                     # TypeScript type definitions
├── index.html                   # HTML template
├── vite.config.ts              # Vite configuration
├── tsconfig.json               # TypeScript configuration
├── package.json                # Project dependencies
└── .gitignore                  # Git ignore rules
```

## 🎮 Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start both frontend and backend servers (recommended) |
| `npm run server` | Start only the backend server (port 3001) |
| `npm run client` | Start only the frontend development server (port 3000) |
| `npm run build` | Build optimized production bundle |
| `npm run preview` | Preview production build locally |

## 🗄️ Database

### Automatic Setup
The SQLite database (`krushi-sathi.db`) is automatically created on first run with these tables:

| Table | Description |
|-------|-------------|
| `users` | User accounts (farmers, sellers, labourers) |
| `admin_users` | Admin credentials |
| `equipment` | Equipment listings from sellers |
| `labour_jobs` | Job postings from farmers |
| `labour_applications` | Job applications from labourers |
| `bookings` | Equipment rental bookings |
| `labourer_profiles` | Detailed labourer profiles with skills |

### Default Admin Account
- **Username**: `admin`
- **Password**: `admin123`

> ⚠️ **Security Warning**: Change the default admin password in production!

### Database Location
- **File**: `server/krushi-sathi.db`
- **Auto-generated**: Created on first server start
- **Git-ignored**: Not tracked in version control

## 🔌 API Endpoints

### User Authentication
- `POST /api/users/register` - Register new user (farmer/seller/labourer)
- `POST /api/users/login` - User login

### Farmer Endpoints
- `GET /api/farmer/equipment` - Get all available equipment
- `POST /api/farmer/bookings` - Create equipment booking
- `GET /api/farmer/bookings/:farmerId` - Get farmer's bookings
- `POST /api/farmer/labour-jobs` - Post labour job
- `GET /api/farmer/labour-jobs/:farmerId` - Get farmer's job postings

### Seller Endpoints
- `POST /api/seller/equipment` - Add new equipment
- `GET /api/seller/equipment/:sellerId` - Get seller's equipment
- `PUT /api/seller/equipment/:id` - Update equipment
- `DELETE /api/seller/equipment/:id` - Delete equipment
- `GET /api/seller/bookings/:sellerId` - Get booking requests
- `PUT /api/seller/bookings/:id` - Update booking status

### Labourer Endpoints
- `POST /api/labourer/profile` - Create/update profile
- `GET /api/labourer/profile/:labourerId` - Get profile
- `GET /api/labourer/jobs` - Get all available jobs
- `GET /api/labourer/jobs/:id` - Get specific job details
- `POST /api/labourer/applications` - Apply for job
- `GET /api/labourer/applications/:labourerId` - Get applications

### Admin Endpoints (Protected)
- `POST /api/admin/login` - Admin login
- `POST /api/admin/records` - Get all database records
- `POST /api/admin/delete` - Delete a record

### Health Check
- `GET /api/health` - Server health status

## 🚫 Files Not Tracked by Git

The following files/folders are automatically ignored and won't be committed:

### Dependencies
- `node_modules/` - All npm packages (reinstall with `npm install`)

### Build Output
- `dist/` - Production build files
- `build/` - Build artifacts

### Environment & Config
- `.env` - Environment variables
- `.env.local` - Local environment overrides
- `.env.*.local` - Environment-specific configs

### Database Files
- `server/krushi-sathi.db` - SQLite database
- `*.db`, `*.sqlite`, `*.sqlite3` - All database files

### Logs
- `logs/` - Log directory
- `*.log` - All log files
- `npm-debug.log*` - npm debug logs

### OS Files
- `.DS_Store` - macOS metadata
- `Thumbs.db` - Windows thumbnails

### IDE Files
- `.vscode/` - VS Code settings
- `.idea/` - JetBrains IDE settings
- `*.swp`, `*.swo` - Vim swap files

### Temporary Files
- `*.tmp` - Temporary files
- `.cache/` - Cache directory
- `coverage/` - Test coverage reports

> 💡 **Note**: When cloning on a new machine, run `npm install` to restore all dependencies.

## 🐛 Troubleshooting

### Windows-Specific Issues

#### **1. "npm is not recognized" Error**
```bash
# Solution: Add Node.js to PATH
# 1. Search for "Environment Variables" in Windows
# 2. Edit "Path" under System Variables
# 3. Add: C:\Program Files\nodejs\
# 4. Restart Command Prompt
```

#### **2. Port Already in Use**
```bash
# Find and kill process using the port
netstat -ano | findstr :3000
taskkill /PID <PID_NUMBER> /F

# Or for port 3001
netstat -ano | findstr :3001
taskkill /PID <PID_NUMBER> /F
```

#### **3. Permission Errors**
```bash
# Run Command Prompt as Administrator
# Right-click Command Prompt → "Run as administrator"
npm install
```

#### **4. Long Path Issues**
```bash
# Enable long paths in Windows
git config --system core.longpaths true
```

### Mac/Linux Issues

#### **Port Already in Use**
```bash
# Kill process on port 3000
lsof -ti:3000 | xargs kill

# Kill process on port 3001
lsof -ti:3001 | xargs kill
```

### Common Issues (All Platforms)

#### **Database Errors**
```bash
# Delete and recreate database
# Windows
del server\krushi-sathi.db

# Mac/Linux
rm server/krushi-sathi.db

# Then restart the server
npm run dev
```

#### **Module Not Found**
```bash
# Clear and reinstall dependencies
# Windows
rmdir /s /q node_modules
del package-lock.json

# Mac/Linux
rm -rf node_modules package-lock.json

# Then reinstall
npm install
```

#### **CORS Errors**
- Ensure backend is running on port 3001
- Ensure frontend is running on port 3000
- Check that both servers started successfully

#### **Build Errors**
```bash
# Clear Vite cache
# Windows
rmdir /s /q node_modules\.vite

# Mac/Linux
rm -rf node_modules/.vite

# Restart dev server
npm run dev
```

## 🔒 Security Considerations

### For Development
- ✅ Default admin credentials provided for easy setup
- ✅ CORS enabled for localhost development
- ✅ Database auto-creation for quick start

### For Production
- [ ] Change default admin password
- [ ] Implement password hashing (currently plain text)
- [ ] Use environment variables for sensitive data
- [ ] Enable HTTPS
- [ ] Add rate limiting to prevent abuse
- [ ] Implement input validation and sanitization
- [ ] Add authentication tokens (JWT)
- [ ] Set up proper CORS policies
- [ ] Enable SQL injection protection
- [ ] Add request logging and monitoring

## 🚀 Deployment

### Building for Production

```bash
# Create optimized production build
npm run build

# Preview production build locally
npm run preview
```

The build output will be in the `dist/` folder.

### Environment Variables

Create a `.env` file for production:

```env
NODE_ENV=production
PORT=3001
DATABASE_PATH=./server/krushi-sathi.db
ADMIN_USERNAME=your_admin_username
ADMIN_PASSWORD=your_secure_password
```

## 🤝 Contributing

We welcome contributions! Here's how:

1. **Fork** the repository
2. **Create** a feature branch
   ```bash
   git checkout -b feature/amazing-feature
   ```
3. **Commit** your changes
   ```bash
   git commit -m 'Add some amazing feature'
   ```
4. **Push** to the branch
   ```bash
   git push origin feature/amazing-feature
   ```
5. **Open** a Pull Request

### Code Style Guidelines
- Use TypeScript for frontend components
- Use ES6+ JavaScript for backend
- Follow functional React component patterns
- Add comments for complex logic
- Write descriptive commit messages

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 📞 Support

Need help? Here's how to get support:

- 🐛 **Bug Reports**: [Open an issue](https://github.com/alvinson-tech/krushi-sathi-v2.0/issues)
- 💡 **Feature Requests**: [Open an issue](https://github.com/alvinson-tech/krushi-sathi-v2.0/issues)
- 📧 **Email**: Contact the development team
- 📖 **Documentation**: Check this README and code comments

## 🙏 Acknowledgments

- **React Team** - For the amazing UI library
- **Vite Team** - For the blazing-fast build tool
- **Express.js** - For the robust backend framework
- **SQLite** - For the lightweight database solution
- **All Contributors** - For making this project better

## 📊 Project Status

- ✅ **v1.0** - Basic authentication and user management
- ✅ **v2.0** - Complete farmer, seller, and labourer dashboards
- 🚧 **v2.1** - Payment integration (upcoming)
- 🚧 **v3.0** - Mobile app (planned)

---

## 🌾 Quick Start Summary

```bash
# 1. Clone the repository
git clone https://github.com/alvinson-tech/krushi-sathi-v2.0.git

# 2. Navigate to project
cd krushi-sathi-v2.0

# 3. Install dependencies
npm install

# 4. Start development servers
npm run dev

# 5. Open in browser
# http://localhost:3000
```

---

**Made with ❤️ for farmers, by developers | Happy Farming! 🌾**