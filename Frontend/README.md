# 🚨 Emergency Agent Frontend

React frontend for the AI-Powered Emergency Response System. This modern, responsive interface connects to your Emergency Agent backend and provides a professional user experience for emergency services.

## 🚀 Features

- **Multi-Agent Interface**: Separate interfaces for Medical, Fire, Police, and Multi-Agent coordination
- **Real-time Chat**: Live chat interface with AI agents
- **Location Services**: GPS integration for emergency location sharing
- **Responsive Design**: Works on desktop, tablet, and mobile devices
- **Emergency Detection**: Visual indicators for emergency responses
- **Professional UI**: Clean, modern interface with emergency-themed styling

## 🛠️ Tech Stack

- **React 18** with TypeScript
- **Vite** for fast development and building
- **Tailwind CSS** for styling
- **React Router** for navigation
- **Axios** for API communication
- **Lucide React** for icons

## 📦 Installation

1. **Navigate to the Frontend directory**:
   ```bash
   cd Frontend
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Set up environment variables**:
   ```bash
   cp env.example .env
   ```
   
   Edit `.env` and set your backend URL:
   ```
   VITE_API_URL=http://localhost:8001
   ```

4. **Start the development server**:
   ```bash
   npm run dev
   ```

5. **Open your browser**:
   Navigate to `http://localhost:3000`

## 🏗️ Project Structure

```
Frontend/
├── src/
│   ├── components/          # Reusable React components
│   │   ├── Layout.tsx      # Main layout with navigation
│   │   └── ChatInterface.tsx # Chat interface component
│   ├── contexts/           # React context for state management
│   │   └── EmergencyContext.tsx
│   ├── pages/              # Page components
│   │   ├── HomePage.tsx
│   │   ├── MedicalEmergency.tsx
│   │   ├── FireEmergency.tsx
│   │   ├── PoliceEmergency.tsx
│   │   └── MultiAgentHub.tsx
│   ├── services/           # API services
│   │   └── api.ts
│   ├── App.tsx             # Main app component
│   ├── main.tsx            # Entry point
│   └── index.css           # Global styles
├── package.json
├── vite.config.ts
├── tailwind.config.js
└── README.md
```

## 🎨 Pages

### 1. **Home Page** (`/`)
- Overview of all emergency services
- Quick access to different agents
- System statistics and features

### 2. **Medical Emergency** (`/medical`)
- Medical emergency chat interface
- Hospital information and ambulance dispatch
- Medical emergency tips

### 3. **Fire Emergency** (`/fire`)
- Fire and rescue services chat
- Fire station information
- Fire safety tips

### 4. **Police Emergency** (`/police`)
- Police emergency chat interface
- Crime reporting and law enforcement
- Police emergency tips

### 5. **Multi-Agent Hub** (`/hub`)
- Intelligent emergency coordination
- Multi-service emergency detection
- Unified emergency response

## 🔧 Configuration

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `VITE_API_URL` | Backend API URL | `http://localhost:8001` |
| `VITE_DEBUG` | Enable debug mode | `false` |

### API Integration

The frontend connects to your Emergency Agent backend through the following endpoints:

- **Medical**: `/ai/chat`
- **Fire**: `/fire/chat`
- **Police**: `/police/chat`
- **Multi-Agent**: `/multi-agent/chat`
- **Health Check**: `/health`
- **Status**: `/status`

## 🚀 Deployment

### Development
```bash
npm run dev
```

### Production Build
```bash
npm run build
```

### Preview Production Build
```bash
npm run preview
```

### Deploy to Railway

1. **Build the project**:
   ```bash
   npm run build
   ```

2. **Deploy the `dist` folder** to your hosting service

3. **Set environment variables** in your hosting platform:
   ```
   VITE_API_URL=https://your-backend.railway.app
   ```

## 🎯 Usage

1. **Start the backend** Emergency Agent system
2. **Start the frontend** development server
3. **Navigate to** `http://localhost:3000`
4. **Choose an emergency service** or use the Multi-Agent Hub
5. **Describe your emergency** in the chat interface
6. **Get AI-powered assistance** with coordinated emergency response

## 🔗 Integration with Backend

The frontend automatically connects to your Emergency Agent backend and provides:

- **Real-time chat** with AI agents
- **Emergency detection** and response coordination
- **Location services** for GPS-based emergency response
- **Multi-agent coordination** for complex emergencies
- **Professional UI** for emergency situations

## 📱 Mobile Responsive

The interface is fully responsive and works on:
- Desktop computers
- Tablets
- Mobile phones
- Emergency response devices

## 🎨 Styling

- **Emergency-themed colors**: Red, orange, blue gradients
- **Professional design**: Clean, modern interface
- **Accessibility**: High contrast, readable fonts
- **Emergency indicators**: Visual alerts for emergency responses

## 🔧 Customization

You can customize the frontend by:

1. **Modifying colors** in `tailwind.config.js`
2. **Adding new pages** in `src/pages/`
3. **Creating new components** in `src/components/`
4. **Updating API endpoints** in `src/services/api.ts`

## 📞 Support

For issues or questions:
1. Check the backend Emergency Agent system is running
2. Verify environment variables are set correctly
3. Check browser console for errors
4. Ensure API endpoints are accessible

---

**🎉 Your Emergency Agent Frontend is ready to provide professional emergency response services!**
