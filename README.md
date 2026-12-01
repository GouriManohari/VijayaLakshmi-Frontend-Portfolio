# 🥒 Vijaya Lakshmi Pickle Store - Frontend Portfolio

A modern, responsive **React e-commerce application** showcasing product browsing, shopping cart management, and user authentication. Perfect for portfolio demonstration and production-ready development.

---

## 🎯 Features

### ✨ User Features
- **Product Browsing**: Browse pickle and chutney products with detailed information
- **Shopping Cart**: Add/remove items, manage quantities, persistent cart storage
- **User Authentication**: Sign up, login, and dashboard access
- **Responsive Design**: Mobile-first design that works on all devices
- **Search & Filter**: Find products easily with intuitive navigation

### 🛠️ Admin Features
- **Product Management**: Add, edit, delete products
- **Order Management**: View and manage customer orders
- **Admin Dashboard**: Complete backend integration ready

---

## 🏗️ Tech Stack

### Frontend
- **React 19** - Latest React with hooks and modern patterns
- **Vite 8** - Lightning-fast build tool and development server
- **Tailwind CSS 4** - Utility-first CSS framework
- **React Router 7** - Client-side routing
- **Axios** - HTTP client for API requests
- **React Hot Toast** - Elegant notifications
- **React Icons** - Icon library

### Build & Development
- **ESLint** - Code quality and linting
- **Autoprefixer** - CSS vendor prefixes
- **PostCSS** - CSS processing

---

## 📂 Project Structure

```
src/
├── components/          # Reusable React components
│   ├── Navbar.jsx
│   ├── Footer.jsx
│   ├── ProductCard.jsx
│   └── ProtectedRoute.jsx
├── pages/               # Page components
│   ├── Home.jsx         # Landing page
│   ├── Products.jsx     # Product listing
│   ├── ProductDetail.jsx
│   ├── Cart.jsx         # Shopping cart
│   ├── Login.jsx        # Authentication
│   ├── Register.jsx
│   ├── Dashboard.jsx    # User dashboard
│   └── admin/           # Admin pages
├── context/             # State management
│   ├── AuthContext.jsx  # Authentication state
│   └── CartContext.jsx  # Shopping cart state
├── utils/               # Utility functions
│   └── api.js           # API client configuration
├── App.jsx              # Main app component
└── main.jsx             # React entry point
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js 16+ 
- npm or yarn

### Installation

```bash
# Clone the repository
git clone https://github.com/GouriManohari/VijayaLakshmi-Frontend-Portfolio.git

# Navigate to project directory
cd VijayaLakshmi-Frontend-Portfolio

# Install dependencies
npm install
```

### Development

```bash
# Start development server
npm run dev

# Server runs at http://localhost:5173/
```

### Build for Production

```bash
# Create optimized production build
npm run build

# Preview production build
npm run preview
```

---

## 🔧 Configuration

### Vite Configuration
The project uses Vite for fast bundling and development. Configuration available in `vite.config.js`:
- Hot Module Replacement (HMR) enabled
- Tailwind CSS optimized
- Production build optimization

### Environment Variables
Create `.env` file for API configuration:
```env
VITE_API_URL=http://localhost:3000/api
```

---

## 📦 Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| react | ^19.2.4 | UI framework |
| react-dom | ^19.2.4 | React rendering |
| react-router-dom | ^7.14.1 | Client-side routing |
| axios | ^1.15.1 | HTTP client |
| tailwindcss | ^4.2.2 | CSS framework |
| vite | ^8.0.4 | Build tool |
| react-hot-toast | ^2.6.0 | Notifications |
| react-icons | ^5.6.0 | Icon library |

---

## 🎨 Design Highlights

- **Responsive Layout**: Works seamlessly on mobile, tablet, and desktop
- **Tailwind CSS**: Custom color scheme (pickle green theme 🥒)
- **Smooth Animations**: React transitions and hover effects
- **Accessible UI**: ARIA labels and semantic HTML
- **Fast Performance**: Optimized bundle size (~350KB gzip)

---

## 📋 Available Scripts

```bash
npm run dev       # Start development server
npm run build     # Build for production
npm run preview   # Preview production build
npm run lint      # Run ESLint
```

---

## 🔐 Security Features

- Protected routes with authentication checks
- Secure session management
- Input validation and sanitization
- CSRF protection ready for backend integration
- XSS prevention with React

---

## 🚢 Deployment

### Deploy to Vercel (Recommended)
1. Push code to GitHub
2. Connect repository to Vercel
3. Automatic deployment on every push
4. Live URL: `https://your-domain.vercel.app`

### Deploy to Other Platforms
- **Netlify**: Connect GitHub and deploy automatically
- **GitHub Pages**: Build and push to gh-pages branch
- **Firebase Hosting**: Deploy with Firebase CLI

---

## 📱 Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers

---

## 🤝 Contributing

This is a portfolio project. For questions or suggestions, feel free to open an issue!

---

## 📄 License

MIT License - feel free to use this project as inspiration for your own portfolio.

---

## 👋 About

**Developer**: Gouri Manohari  
**Portfolio**: Frontend demonstration of a full-featured e-commerce application  
**Last Updated**: December 2026

---

## 📞 Connect

- **GitHub**: [@GouriManohari](https://github.com/GouriManohari)
- **LinkedIn**: [Your LinkedIn Profile](https://linkedin.com/in/yourusername)
- **Email**: manoharikatepalli@gmail.com

---

## ⭐ Show Your Support

If you find this project interesting or useful, please star it on GitHub! 🌟

---

**Ready to deploy? Check out [Vercel Deployment Guide](#deployment) above!**
