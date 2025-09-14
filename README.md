# 🚗 CarVision - AI-Powered Ride-Sharing Platform

CarVision is a cutting-edge taxi booking application that combines intelligent car inspection technology with modern ride-sharing functionality. The platform features dual interfaces for passengers and drivers, with advanced AI-powered car damage detection using computer vision.

![CarVision Hero](car-scan-vision/src/assets/hero-car-inspection.jpg)

## 🌟 Features

### 🚕 **Passenger Experience**
- **Interactive Map Interface**: Mobile-responsive map with real-time car tracking
- **Ride Booking**: Seamless taxi booking with route planning and price estimation  
- **Live Driver Tracking**: See available drivers with inspection status and ratings
- **Mobile-First Design**: Optimized for touch devices with bottom sheet modals

### 🚗 **Driver Experience**
- **AI Car Inspection**: Real-time scratch and damage detection using Roboflow API
- **Comprehensive Dashboard**: Track inspection history and vehicle condition
- **Multi-Step Onboarding**: Complete driver verification with license and vehicle details
- **Inspection Analytics**: Detailed reporting with confidence scoring and severity levels

### 🤖 **AI-Powered Technology**
- **Computer Vision**: Advanced YOLO-based scratch detection model
- **Real-Time Analysis**: Instant damage assessment with confidence scoring
- **Condition Classification**: Automatic vehicle condition rating (Excellent/Good/Fair/Poor)
- **ML Pipeline**: Custom training pipeline with data augmentation

## 🏗️ Architecture

### **Frontend Stack**
- **React 18** with TypeScript for type-safe development
- **Vite** for lightning-fast development and building
- **Tailwind CSS + shadcn/ui** for modern, accessible UI components
- **React Router** for navigation and protected routes
- **Leaflet** for interactive mapping functionality
- **React Query** for efficient data fetching and caching

### **Backend & Database**
- **Supabase** for authentication, database, and storage
- **PostgreSQL** with Row Level Security (RLS) policies
- **Real-time subscriptions** for live data updates
- **File storage** for car images and inspection photos

### **AI/ML Integration**
- **Roboflow API** for car scratch detection
- **YOLOv8** custom model for damage classification
- **Python training pipeline** with data augmentation
- **Confidence-based severity classification**

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ and npm/yarn
- Supabase account and project
- Roboflow account for AI model access

### Installation

1. **Clone the repository**
```bash
git clone <repository-url>
cd decentra/car-scan-vision
```

2. **Install dependencies**
```bash
npm install
```

3. **Environment Setup**
Create `.env` file with your Supabase credentials:
```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
VITE_ROBOFLOW_API_KEY=your-roboflow-key
```

4. **Database Setup**
Run the migration in Supabase SQL Editor:
```sql
-- See database_inspection_migration.sql for complete schema
CREATE TABLE car_inspections (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  driver_id UUID REFERENCES users(id),
  detection_results JSONB NOT NULL,
  scratches_found INTEGER DEFAULT 0,
  -- ... additional columns
);
```

5. **Start Development Server**
```bash
npm run dev
```

Visit `http://localhost:8080` to see the application.

## 📱 Mobile Responsiveness

CarVision features a **mobile-first design** with:
- **Sliding Sidebar**: Touch-friendly navigation that slides in/out smoothly
- **Bottom Sheet Modals**: Native mobile-style car detail views
- **Gesture Support**: Swipe and tap interactions optimized for mobile
- **Responsive Breakpoints**: Adaptive layout for phone, tablet, and desktop
- **Touch-Optimized Controls**: Larger buttons and improved hit targets

## 🤖 AI Model Training

The platform includes a complete ML pipeline for custom model training:

### Training Pipeline (`training/yolo_pipeline.py`)
```python
# Features:
- Data augmentation with Albumentations
- YOLOv8 model training and validation  
- Roboflow dataset integration
- Automated model versioning
- Performance metrics tracking
```

### Jupyter Notebook (`notebooks/YOLOv8_training.ipynb`)
- Interactive model development environment
- Data visualization and analysis
- Training process monitoring
- Results evaluation and comparison

## 🗄️ Database Schema

### Core Tables
- **`users`**: Driver and passenger profiles with role-based access
- **`car_inspections`**: Detailed inspection records with AI predictions
- **`car_inspection_stats`**: Pre-calculated analytics view

### Key Features
- **Row Level Security (RLS)** for data protection
- **Automated timestamps** with trigger functions
- **JSON storage** for flexible prediction data
- **Performance indexes** for fast queries

## 🔐 Authentication & Security

- **Supabase Auth** with JWT token management
- **Role-based routing** (Driver/Passenger interfaces)
- **Protected routes** with authentication guards
- **Row Level Security** policies for data isolation
- **Input validation** with Zod schemas

## 📊 Inspection Analytics

The platform provides comprehensive inspection analytics:

### Real-Time Metrics
- Total inspections per driver
- Scratch count distribution
- Condition trends over time
- Average confidence scores

### Visual Indicators
- Color-coded condition badges
- Severity classification (High/Medium/Low)
- Inspection history timeline
- Performance dashboards

## 🛠️ Development

### Project Structure
```
car-scan-vision/
├── src/
│   ├── components/          # Reusable UI components
│   │   ├── ui/             # shadcn/ui components
│   │   ├── driver/         # Driver-specific components
│   │   └── admin/          # Admin utilities
│   ├── pages/              # Route components
│   ├── services/           # API and business logic
│   ├── hooks/              # Custom React hooks
│   ├── contexts/           # React context providers
│   └── lib/                # Utilities and configurations
├── training/               # ML model training
├── notebooks/              # Jupyter notebooks
└── weights/                # Trained model files
```

### Available Scripts
```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run lint         # Run ESLint
npm run preview      # Preview production build
```

### Code Quality
- **TypeScript** for type safety
- **ESLint** for code quality
- **Prettier** for consistent formatting
- **Tailwind CSS** for maintainable styling

## 🚀 Deployment

### Frontend Deployment
1. Build the application: `npm run build`
2. Deploy `dist/` folder to your preferred hosting platform
3. Configure environment variables for production

### Database Migration
1. Run migration scripts in Supabase SQL Editor
2. Configure RLS policies for production
3. Set up automated backups

### AI Model Deployment
1. Upload trained model to Roboflow
2. Update API endpoints and keys
3. Test prediction accuracy in production

## 🤝 Contributing

We welcome contributions! Please see our [contributing guidelines](CONTRIBUTING.md) for details.

### Development Workflow
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Roboflow** for AI model hosting and training platform
- **Supabase** for backend infrastructure and real-time capabilities
- **shadcn/ui** for beautiful, accessible UI components
- **Leaflet** for powerful mapping functionality

## 📞 Support

For support and questions:
- Create an issue in the GitHub repository
- Contact the development team
- Check the [Setup Instructions](car-scan-vision/SETUP_INSTRUCTIONS.md) for common issues

---

**CarVision** - Transforming ride-sharing with intelligent vehicle inspection technology. 🚗✨
