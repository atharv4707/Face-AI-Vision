# 🚀 FaceVision AI - Quick Setup Guide

Get your AI-powered face analysis and transformation website running in minutes!

## ⚡ **Quick Start (Demo Mode)**

1. **Clone & Install**
   ```bash
   git clone <your-repo>
   cd face-vision-ai
   npm install
   npm run dev
   ```

2. **Open Browser**
   Navigate to `http://localhost:5173`
   
3. **Start Using**
   - Upload a photo
   - See mock analysis results
   - Select themes
   - View demo transformations

**That's it!** 🎉 Your website is running with full demo functionality.

## 🔑 **Enable Real AI (Optional)**

### **Step 1: Get API Keys**

#### **Face Analysis (Choose One)**
- **Face++** (Recommended): [Sign up here](https://www.faceplusplus.com/)
- **Azure Face**: [Get started here](https://azure.microsoft.com/services/cognitive-services/face/)

#### **Image Generation (Choose One)**
- **Replicate** (Recommended): [Sign up here](https://replicate.com/)
- **OpenAI DALL-E**: [Get API key here](https://platform.openai.com/)

### **Step 2: Configure Environment**

1. **Create `.env` file** in project root
2. **Add your API keys**:
   ```env
   # Face Analysis
   VITE_FACEPP_API_KEY=your_actual_key
   VITE_FACEPP_API_SECRET=your_actual_secret
   
   # Image Generation
   VITE_REPLICATE_API_KEY=your_actual_key
   ```

3. **Restart server**: `npm run dev`

### **Step 3: Test Real AI**

- Upload a photo → Real face analysis
- Select theme → AI-generated transformation
- Download results → Professional quality images

## 💰 **Cost Breakdown**

| Service | Free Tier | Paid |
|---------|-----------|------|
| **Face++** | 1,000 calls/month | $0.003/call |
| **Replicate** | None | $0.05-0.20/image |
| **Total/Month** | $0 | $0.15-0.60 (100 images) |

## 🎯 **What You Get**

### **With Demo Mode**
- ✅ Beautiful UI with animations
- ✅ Mock analysis results
- ✅ Theme selection interface
- ✅ Placeholder transformations
- ✅ All features working

### **With Real AI**
- ✅ **Real face analysis** using Face++ API
- ✅ **AI image generation** with Stable Diffusion XL
- ✅ **Professional results** for actual use
- ✅ **Scalable architecture** for production

## 🔧 **Customization Options**

### **Add New Themes**
Edit `src/services/aiService.js`:
```javascript
newTheme: {
  name: 'Your Theme',
  description: 'Theme description',
  prompt: 'AI generation prompt',
  style: 'theme-style'
}
```

### **Modify AI Prompts**
- Edit theme prompts in `THEME_PRESETS`
- Customize generation parameters
- Adjust image quality settings

### **Styling Changes**
- Colors: Edit `tailwind.config.js`
- Components: Modify `src/index.css`
- Animations: Adjust Framer Motion settings

## 🚀 **Deploy to Production**

### **Vercel (Recommended)**
```bash
npm i -g vercel
vercel --prod
```

### **Netlify**
1. Connect GitHub repo
2. Build: `npm run build`
3. Deploy automatically

### **Traditional Hosting**
```bash
npm run build
# Upload 'dist' folder to your server
```

## 🐛 **Troubleshooting**

### **Common Issues**

1. **"API key not found"**
   - Check `.env` file exists
   - Verify API key format
   - Restart development server

2. **"Face analysis failed"**
   - Check Face++ API status
   - Verify API key has credits
   - Check browser console for errors

3. **"Image generation failed"**
   - Check Replicate API status
   - Verify API key has credits
   - Check image format (JPG/PNG recommended)

### **Demo Mode Fallback**
If AI services fail, the app automatically falls back to demo mode with:
- Mock analysis results
- Placeholder images
- Full functionality preserved

## 📱 **Mobile Testing**

- **iOS Safari**: Test drag & drop
- **Android Chrome**: Test file picker
- **Responsive design**: All screen sizes supported

## 🔒 **Security Notes**

- API keys are stored in `.env` (never commit this file)
- Images processed in memory only (no storage)
- HTTPS required for production
- No personal data retention

## 📞 **Need Help?**

1. **Check console errors** in browser dev tools
2. **Verify API keys** are correct
3. **Test with demo mode** first
4. **Check API service status** pages
5. **Create GitHub issue** for bugs

---

## 🎉 **You're All Set!**

Your FaceVision AI website is now ready to:
- ✨ Analyze faces with real AI
- 🎨 Generate themed transformations
- 📱 Work perfectly on all devices
- 🚀 Scale to production use

**Happy face transforming!** 🎭✨
