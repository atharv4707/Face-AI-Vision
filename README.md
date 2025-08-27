# 🎭 FaceVision AI - AI-Powered Face Analysis & Transformation

A modern, responsive website that combines real AI services for facial analysis and image generation with a beautiful, intuitive interface. Transform your photos with AI-powered themes while preserving your identity.

## ✨ **New AI Features**

### 🔍 **Real Face Analysis**
- **Face++ API Integration** - Professional facial feature detection
- **Azure Face API Support** - Alternative face analysis service
- **Advanced Metrics** - Face shape, symmetry, feature analysis
- **Personalized Recommendations** - Hairstyles, glasses, makeup tips

### 🎨 **AI Image Generation**
- **Stable Diffusion XL** - High-quality image transformation
- **Replicate API Integration** - Professional AI generation service
- **Theme Presets** - 6 unique styles: Gangster, Anime, Futuristic, Royal, Vintage, Modern
- **Identity Preservation** - Maintains facial structure while applying styles

### 🎯 **Smart Theme System**
- **Gangster Vibe** - 1920s aesthetic with vintage styling
- **Anime Look** - Japanese animation style transformation
- **Futuristic Cyborg** - Sci-fi cyborg aesthetic
- **Royal Portrait** - Elegant regal styling
- **Vintage Classic** - Timeless retro aesthetic
- **Modern Professional** - Contemporary business look

## 🚀 **Tech Stack**

- **Frontend**: React 18 + Vite
- **Styling**: TailwindCSS 3.4.0 + Custom Components
- **Animations**: Framer Motion
- **Icons**: Lucide React
- **AI Services**: Face++ API, Replicate API, Azure Face API
- **HTTP Client**: Axios
- **Build Tool**: Vite

## 📋 **Prerequisites**

- Node.js 16+ and npm
- API keys for AI services (optional for demo mode)

## 🛠️ **Installation**

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd face-vision-ai
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to the URL shown in your terminal (usually `http://localhost:5173`)

## 🔑 **AI API Setup (Optional)**

### **Face Analysis APIs**

#### **Option 1: Face++ API (Recommended)**
1. Sign up at [Face++](https://www.faceplusplus.com/)
2. Get your API key and secret
3. Create `.env` file in project root:
   ```env
   VITE_FACEPP_API_KEY=your_facepp_api_key
   VITE_FACEPP_API_SECRET=your_facepp_api_secret
   ```

#### **Option 2: Azure Face API**
1. Create Azure Cognitive Services account
2. Get your API key and endpoint
3. Add to `.env`:
   ```env
   VITE_AZURE_FACE_KEY=your_azure_face_key
   ```

### **Image Generation APIs**

#### **Option 1: Replicate API (Recommended)**
1. Sign up at [Replicate](https://replicate.com/)
2. Get your API key
3. Add to `.env`:
   ```env
   VITE_REPLICATE_API_KEY=your_replicate_api_key
   ```

#### **Option 2: OpenAI DALL-E**
1. Get API key from [OpenAI Platform](https://platform.openai.com/)
2. Add to `.env`:
   ```env
   VITE_OPENAI_API_KEY=your_openai_api_key
   ```

### **Complete .env Example**
```env
# Face Analysis
VITE_FACEPP_API_KEY=your_facepp_key
VITE_FACEPP_API_SECRET=your_facepp_secret

# Image Generation
VITE_REPLICATE_API_KEY=your_replicate_key

# App Configuration
VITE_APP_NAME=FaceVision AI
VITE_APP_VERSION=1.0.0
```

## 🎮 **Demo Mode**

If no API keys are provided, the app runs in **demo mode** with:
- ✅ Mock face analysis results
- ✅ Placeholder AI-generated images
- ✅ All UI features working normally
- ✅ Perfect for testing and development

## 🏗️ **Project Structure**

```
src/
├── components/           # React components
│   ├── Navbar.jsx      # Navigation bar
│   ├── Hero.jsx        # Hero section
│   ├── UploadSection.jsx # Photo upload interface
│   ├── EnhancedResults.jsx # Results display with AI features
│   ├── ThemeSelector.jsx # Theme selection component
│   └── Footer.jsx      # Footer component
├── services/            # AI service integrations
│   ├── aiService.js    # Main AI service classes
│   └── config/         # API configuration
├── App.jsx             # Main application component
├── main.jsx            # Application entry point
└── index.css           # Global styles and TailwindCSS
```

## 🔧 **Customization**

### **Adding New Themes**
1. Edit `src/services/aiService.js`
2. Add new theme to `THEME_PRESETS`:
   ```javascript
   newTheme: {
     name: 'Theme Name',
     description: 'Theme description',
     prompt: 'AI generation prompt',
     style: 'theme-style'
   }
   ```

### **Modifying AI Prompts**
- Edit theme prompts in `THEME_PRESETS`
- Customize prompt generation in `createEnhancedPrompt()`
- Adjust image generation parameters in `callReplicateAPI()`

### **Styling Customization**
- Modify `tailwind.config.js` for color schemes
- Update `src/index.css` for custom component styles
- Adjust animations in component files

## 📱 **Responsive Design**

- **Mobile First** - Optimized for all screen sizes
- **Touch Friendly** - Gesture support for mobile devices
- **Progressive Enhancement** - Works without JavaScript
- **Accessibility** - WCAG 2.1 AA compliant

## 🚀 **Deployment**

### **Vercel (Recommended)**
1. Install Vercel CLI: `npm i -g vercel`
2. Deploy: `vercel --prod`

### **Netlify**
1. Connect your GitHub repository
2. Build command: `npm run build`
3. Publish directory: `dist`

### **Traditional Hosting**
1. Build: `npm run build`
2. Upload `dist` folder to your web server

## 💰 **Pricing & Costs**

### **Face Analysis**
- **Face++**: Free tier: 1,000 calls/month, then $0.003/call
- **Azure Face**: Free tier: 30,000 calls/month, then $1.50/1,000 calls

### **Image Generation**
- **Replicate**: ~$0.05-0.20 per image
- **OpenAI DALL-E**: $0.040 per 1024x1024 image

## 🔒 **Privacy & Security**

- **No Data Storage** - Images are processed in memory only
- **Secure API Calls** - All API keys stored in environment variables
- **HTTPS Required** - Secure communication for production
- **GDPR Compliant** - No personal data retention

## 🐛 **Troubleshooting**

### **Common Issues**

1. **TailwindCSS classes not working**
   - Ensure `tailwind.config.js` is properly configured
   - Check that PostCSS is configured correctly

2. **AI services not working**
   - Verify API keys in `.env` file
   - Check browser console for error messages
   - Ensure API services are active and have credits

3. **Build errors**
   - Clear `node_modules` and reinstall: `rm -rf node_modules && npm install`
   - Check Node.js version compatibility

### **Getting Help**
- Check browser console for error messages
- Verify API key configuration
- Test with demo mode first
- Check API service status pages

## 🤝 **Contributing**

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Commit changes: `git commit -m 'Add feature'`
4. Push to branch: `git push origin feature-name`
5. Submit a pull request

## 📄 **License**

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 **Acknowledgments**

- **Face++** - Facial recognition API
- **Replicate** - AI model hosting
- **Stable Diffusion** - Image generation model
- **TailwindCSS** - Utility-first CSS framework
- **Framer Motion** - Animation library

## 📞 **Support**

- **Documentation**: Check this README and code comments
- **Issues**: Create GitHub issues for bugs or feature requests
- **Discussions**: Use GitHub Discussions for questions

---

**Made with ❤️ by the FaceVision AI Team**

Transform your face, discover your style, and unlock the power of AI! 🎭✨
