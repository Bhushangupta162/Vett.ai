# Vett.ai - AI-Powered Resume Analysis & Interview System

![Vett.ai Logo](https://img.shields.io/badge/Vett.ai-AI%20Interview%20System-blue?style=for-the-badge&logo=robot)

Vett.ai is an intelligent recruitment platform that combines AI-powered resume analysis with automated phone interviews. The system streamlines the hiring process by automatically analyzing candidate resumes, conducting AI-driven phone interviews, and providing comprehensive evaluation reports.

## 🚀 Features

### 📄 **Resume Analysis**
- **PDF Upload & Processing**: Upload and extract text from PDF resumes
- **AI-Powered Analysis**: Intelligent analysis of candidate qualifications using Google Gemini AI
- **Match Rate Calculation**: Automatic calculation of candidate-job fit percentage
- **Skills Assessment**: Evaluation of technical skills and experience levels
- **Education & Experience Summary**: Detailed breakdown of candidate background

### 📞 **AI Phone Interviews**
- **Automated Calling**: AI conducts phone interviews using Twilio integration
- **Dynamic Question Generation**: Context-aware questions based on resume analysis
- **Real-time Conversation**: Natural AI conversation with candidates
- **Call Recording**: Automatic recording of interview sessions
- **Live Status Monitoring**: Real-time call status updates

### 🎯 **Interview Evaluation**
- **Speech-to-Text**: Automatic transcription using Deepgram
- **Conversation Analysis**: AI-powered evaluation of candidate responses
- **Structured Scoring**: Comprehensive scoring across multiple criteria
- **Detailed Reports**: Complete interview analysis and recommendations

## 🏗️ Architecture

### Frontend (Angular 19)
- **Framework**: Angular 19 with standalone components
- **Styling**: Custom CSS with modern UI/UX
- **State Management**: Angular services for data management
- **Routing**: Angular Router for navigation

### Backend (Node.js/Express)
- **API Server**: Express.js REST API
- **Database**: MongoDB for data persistence
- **File Processing**: PDF parsing and audio handling
- **AI Integration**: Google Gemini, Deepgram, Twilio APIs

## 📋 Prerequisites

- **Node.js** (v18 or higher)
- **MongoDB** (local or cloud instance)
- **API Keys**:
  - Google Gemini API key
  - Deepgram API key
  - Twilio Account SID, Auth Token, and Phone Number

## 🛠️ Installation

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/vett.ai.git
cd vett.ai
```

### 2. Backend Setup
```bash
cd backend
npm install
```

Create a `.env` file in the backend directory:
```env
MONGO_URI=your_mongodb_connection_string
PORT=4000
GOOGLE_API_KEY=your_google_gemini_api_key
DEEPGRAM_API_KEY=your_deepgram_api_key
TWILIO_ACCOUNT_SID=your_twilio_account_sid
TWILIO_AUTH_TOKEN=your_twilio_auth_token
TWILIO_PHONE_NUMBER=your_twilio_phone_number
```

### 3. Frontend Setup
```bash
cd frontend
npm install
```

### 4. Start the Application

**Backend Server:**
```bash
cd backend
npm start
```

**Frontend Development Server:**
```bash
cd frontend
npm start
```

The application will be available at `http://localhost:4200`

## 📱 Usage

### 1. **Upload Resume**
- Navigate to the landing page
- Upload a PDF resume using drag & drop or file browser
- Enter job requirements (role, skills, experience level)

### 2. **Resume Analysis**
- AI analyzes the uploaded resume
- View candidate summary, match rate, and qualifications
- Review generated interview questions

### 3. **Conduct Interview**
- Click "Start Interview" to initiate AI phone call
- AI calls the candidate automatically
- Monitor call status in real-time
- Interview is recorded and transcribed

### 4. **View Results**
- Access interview transcription
- Review AI evaluation and scoring
- Download call recordings
- Make hiring decisions based on comprehensive data

## 🔧 API Endpoints

### Resume Analysis
- `POST /api/upload` - Upload and process PDF resume
- `POST /api/analyze` - Analyze resume with AI

### Interview Management
- `POST /api/interview` - Initiate AI phone interview
- `GET /api/calls` - Get call status and details
- `POST /api/transcribe` - Transcribe audio recordings
- `POST /api/finaleval` - Generate final evaluation

### File Management
- `GET /api/recordings` - Access interview recordings

## 🧪 Testing

Run the test suite:
```bash
cd backend
npm test
```

## 📁 Project Structure

```
vett.ai/
├── backend/
│   ├── data/                 # JSON data storage
│   ├── models/              # MongoDB models
│   ├── routes/              # API route handlers
│   ├── recordings/          # Audio file storage
│   ├── server.js            # Main server file
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   │   ├── pages/       # Angular components
│   │   │   └── services/    # Angular services
│   │   └── assets/          # Static assets
│   ├── angular.json
│   └── package.json
└── README.md
```

## 🔒 Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `MONGO_URI` | MongoDB connection string | Yes |
| `PORT` | Server port (default: 4000) | Yes |
| `GOOGLE_API_KEY` | Google Gemini API key | Yes |
| `DEEPGRAM_API_KEY` | Deepgram API key for speech-to-text | Yes |
| `TWILIO_ACCOUNT_SID` | Twilio account SID | Yes |
| `TWILIO_AUTH_TOKEN` | Twilio auth token | Yes |
| `TWILIO_PHONE_NUMBER` | Twilio phone number | Yes |

## 🚀 Deployment

### Backend Deployment
1. Set up MongoDB Atlas or local MongoDB instance
2. Configure environment variables
3. Deploy to your preferred hosting platform (Heroku, AWS, etc.)

### Frontend Deployment
1. Build the Angular application:
   ```bash
   cd frontend
   npm run build
   ```
2. Deploy the `dist/frontend` folder to your hosting platform

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

For support and questions:
- Create an issue in the GitHub repository
- Contact the development team

## 🔮 Future Enhancements

- [ ] Multi-language support
- [ ] Video interview capabilities
- [ ] Advanced analytics dashboard
- [ ] Integration with popular ATS systems
- [ ] Mobile application
- [ ] Advanced AI conversation models

---

**Built with ❤️ using Angular, Node.js, and AI technologies**
