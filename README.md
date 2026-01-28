# Varsha A - Interactive Portfolio

A futuristic, interactive portfolio website built with Next.js, React, TypeScript, and Three.js. This isn't just a portfolio—it's a digital experience that showcases skills through immersive interactions and smooth animations.

## 🚀 Features

- **Interactive 3D Elements** - React Three Fiber powered 3D orb that responds to user interaction
- **Smooth Page Transitions** - Barba-style transitions between pages using Framer Motion
- **Responsive Design** - Optimized for all devices with Tailwind CSS
- **Dynamic Animations** - Progressive text reveals and hover effects
- **Contact Form Backend** - MySQL database integration for contact submissions
- **Modern Tech Stack** - Next.js 14 with App Router, TypeScript, and cutting-edge libraries

## 🛠 Tech Stack

- **Frontend**: Next.js 14, React 18, TypeScript
- **Styling**: Tailwind CSS with custom animations
- **3D Graphics**: React Three Fiber, Three.js
- **Animations**: Framer Motion
- **Database**: MySQL
- **Icons**: Lucide React

## 📁 Project Structure

```
app/
├── components/           # Reusable UI components
│   ├── Navigation.tsx   # Main navigation with smooth transitions
│   ├── PageTransition.tsx # Page transition wrapper
│   └── InteractiveOrb.tsx # 3D interactive element
├── lib/                 # Utility functions
│   └── database.ts      # Database connection and setup
├── api/                 # API routes
│   └── contact/         # Contact form endpoint
├── about/               # About page
├── experience/          # Experience showcase
├── skills/              # Interactive skills display
├── education/           # Education background
├── contact/             # Contact form with backend
├── globals.css          # Global styles and animations
├── layout.tsx           # Root layout
└── page.tsx             # Home page with 3D orb
```

## 🎨 Design Philosophy

This portfolio breaks away from traditional layouts to create:
- **Futuristic Aesthetic** - Dark space-like theme with neon accents
- **Interactive Elements** - Every component responds to user interaction
- **Smooth Animations** - Intentional motion that enhances the experience
- **Professional Confidence** - Bold typography and confident messaging

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ 
- MySQL database
- npm or yarn

### Installation

1. **Clone and install dependencies**
   ```bash
   cd app
   npm install
   ```

2. **Database Setup**
   ```sql
   CREATE DATABASE portfolio_db;
   ```

3. **Environment Configuration**
   Update `.env.local` with your database credentials:
   ```env
   DB_HOST=localhost
   DB_USER=your_username
   DB_PASSWORD=your_password
   DB_NAME=portfolio_db
   ```

4. **Run Development Server**
   ```bash
   npm run dev
   ```

5. **Open Browser**
   Navigate to `http://localhost:3000`

## 🎯 Key Pages

### Home
- Full-screen immersive landing with 3D interactive orb
- Mouse-responsive animations
- Professional introduction with call-to-action

### About
- Progressive text reveals while scrolling
- Keyword highlighting on hover
- Professional story presentation

### Experience
- System dashboard-style layout
- Animated project cards
- Performance metrics display

### Skills
- Interactive progress indicators
- Categorized skill display
- Technology stack visualization

### Education
- Academic background with visual timeline
- Course highlights and achievements
- Learning philosophy section

### Contact
- Interactive contact form
- MySQL backend integration
- Real-time form validation
- Social media links

## 🎨 Color Scheme

- **Base**: Space dark (#0a0a0f) to navy (#1a1a2e)
- **Accents**: 
  - Cyan (#00ffff)
  - Violet (#8b5cf6)
  - Magenta (#ff00ff)
  - Acid Green (#39ff14)

## 📱 Responsive Design

- Mobile-first approach
- Smooth animations across all devices
- Touch-friendly interactions
- Optimized performance

## 🔧 Customization

### Adding New Sections
1. Create new page directory in `app/`
2. Add route to navigation in `components/Navigation.tsx`
3. Follow existing animation patterns

### Modifying Animations
- Update `tailwind.config.js` for new animations
- Modify Framer Motion variants in components
- Adjust timing in `globals.css`

### Database Schema
The contact form uses a simple schema:
```sql
CREATE TABLE contacts (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  email VARCHAR(255) NOT NULL,
  subject VARCHAR(255) NOT NULL,
  message TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## 🚀 Deployment

### Vercel (Recommended)
1. Connect your GitHub repository
2. Add environment variables in Vercel dashboard
3. Deploy automatically on push

### Manual Deployment
```bash
npm run build
npm start
```

## 📈 Performance

- Optimized bundle size with Next.js
- Lazy loading for 3D components
- Efficient animations with Framer Motion
- Responsive images and assets

## 🤝 Contributing

This is a personal portfolio, but feel free to:
- Report bugs
- Suggest improvements
- Use as inspiration for your own portfolio

## 📄 License

This project is open source and available under the MIT License.

---

**Built with ❤️ by Varsha A**

*Computer Science Undergraduate | AI & ML Enthusiast | Aspiring Software Engineer*