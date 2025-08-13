# Internal Dosimetry Learning Platform - Phase 2

## 🎯 Overview
An interactive educational web application for health physics students and professionals learning about radioactive material uptake assessment and dose calculation. This platform uses a modular, self-contained architecture with no external frameworks or build processes.

## 📚 Learning Units

### **Unit 1: Core Practice** *(Phase 1 - Complete)*
- **Module 1: Foundations** - Core concepts and historical context
- **Module 2: Bioassay** - Measurement techniques and quality assurance  
- **Module 3: Intake Assessment** - Biokinetic models and IRF concepts
- **Module 4: Dose Calculation** - ICRP biokinetic models and computational methods

### **Unit 2: Advanced Theory** *(Phase 2 - In Progress)*
- **Module 5: Mathematical Foundations** - Differential equations, eigenvalues, matrix methods ✅
- **Module 6: Compartmental Modeling** - Applied biokinetic systems with case studies 🔄
- **Module 7: Advanced Biokinetics** - Research applications and complex modeling 📋

## ✨ Key Features
- **Progressive discovery** - Content layered by expertise level (Foundation/Deep Dive/Rabbit Hole)
- **Interactive calculators** - Mathematical tools for eigenvalues, decay calculations
- **Mathematical rendering** - MathJax integration for complex equations
- **Self-contained modules** - Each module is a complete standalone HTML file
- **Progress tracking** - Automatic progress persistence using localStorage
- **Interactive quizzes** - Knowledge checks with detailed explanations
- **Feedback system** - User-driven content improvement suggestions
- **Mobile responsive** - Optimized for all device sizes
- **No build process** - Direct file serving, no compilation needed

## 🔧 Technical Architecture
- **Frontend**: HTML5, CSS3 (Tailwind via CDN), Vanilla JavaScript
- **Mathematics**: MathJax for equation rendering
- **Storage**: Client-side localStorage for progress and feedback
- **Charts**: Chart.js for dynamic visualizations
- **Responsive**: Mobile-first design with Tailwind utilities

## 🚀 Getting Started

### Quick Start
1. Clone or download the repository
2. Open `index.html` in any modern web browser
3. Navigate through the learning modules sequentially
4. Progress is automatically saved locally

### For Development
- All modules are self-contained HTML files
- Edit content directly in HTML files
- No build process or compilation required
- Test changes by refreshing the browser

## 📊 Feedback System
- **User Feedback**: Each section has feedback buttons for content suggestions and technical issues
- **Admin Access**: Password-protected admin dashboard for review
- **Data Export**: Feedback can be exported to JSON for analysis

### Admin Access
- Click the "🛠️ Admin" button in any module header
- Enter admin password when prompted
- View, export, or clear collected feedback

## 📱 Browser Support
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📈 Phase 1 Status
✅ **Complete Features**:
- All 4 core learning modules
- Progress tracking system
- Interactive quiz system
- User feedback collection
- Admin dashboard
- Mobile responsive design
- Consistent navigation
- Glossary system integration

## 🔜 Future Phases
- Phase 2: Advanced calculator tools
- Phase 3: Case study simulations
- Phase 4: Collaborative editing system

## 📄 License
Educational use - Internal Dosimetry Learning Platform

---
*Last updated: August 6, 2025 - Phase 1 Complete*
