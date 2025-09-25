# Urban Heat Island Mitigation AI 🌡️🏙️

A comprehensive AI-powered platform for analyzing urban heat islands and providing intelligent mitigation strategies using advanced vector databases and machine learning.

## 🚀 Features

### Core Capabilities
- **Real-time Urban Heat Island Analysis** - Monitor temperature patterns across multiple cities
- **AI-Powered Mitigation Strategies** - Get intelligent recommendations using Groq AI
- **Vector Database Integration** - Advanced city data analysis with Qdrant
- **Interactive Dashboards** - Comprehensive visualization of climate data
- **ML Performance Metrics** - Track model performance and accuracy
- **Vegetation Coverage Analysis** - Monitor urban greenness and environmental factors

### AI & Data Analysis
- **Qdrant Vector Database** - Semantic search through urban climate data
- **Groq AI Integration** - Fast, intelligent response generation
- **Real-time Weather Data** - Live temperature and climate monitoring
- **Predictive Analytics** - Forecast heat island effects and mitigation outcomes

## 🛠️ Technology Stack

### Frontend
- **Next.js 14** - React framework with App Router
- **TypeScript** - Type-safe development
- **Tailwind CSS** - Utility-first styling
- **Shadcn/ui** - Modern UI components
- **Recharts** - Data visualization and charts

### Backend & AI
- **Groq API** - High-performance AI inference
- **Qdrant Vector Database** - Semantic search and similarity matching
- **Vercel AI SDK** - Streamlined AI integration
- **OpenWeatherMap API** - Real-time weather data

### Deployment
- **Vercel** - Serverless deployment platform
- **Edge Runtime** - Fast, global edge computing

## 📋 Prerequisites

- Node.js 18+ 
- npm or yarn package manager
- Groq API key
- Qdrant database instance and API key
- OpenWeatherMap API key (optional, for live weather data)

## 🚀 Installation

### 1. Clone the Repository
\`\`\`bash
git clone https://github.com/yourusername/uhimitigationai.git
cd uhimitigationai
\`\`\`

### 2. Install Dependencies
\`\`\`bash
npm install
# or
yarn install
\`\`\`

### 3. Environment Variables
Create a `.env.local` file in the root directory:

\`\`\`env
# Required - Groq AI API Key
GROQ_API_KEY=your_groq_api_key_here

# Required - Qdrant Vector Database
QDRANT_URL=your_qdrant_instance_url
QDRANT_API_KEY=your_qdrant_api_key

# Optional - Weather API
OPENWEATHERMAP_API_KEY=your_openweather_api_key

# Optional - Development
NEXT_PUBLIC_DEV_SUPABASE_REDIRECT_URL=http://localhost:3000
\`\`\`

### 4. Run Development Server
\`\`\`bash
npm run dev
# or
yarn dev
\`\`\`

Open [http://localhost:3000](http://localhost:3000) to view the application.

## 🗄️ Database Setup

### Qdrant Vector Database
1. Create a Qdrant instance (cloud or self-hosted)
2. Create a collection named `Urban heat island`
3. Configure vector dimensions (typically 1536 for text embeddings)
4. Upload your urban climate dataset

### Sample Data Structure
\`\`\`json
{
  "city": "New York",
  "temperature": 28.5,
  "humidity": 65,
  "air_quality": 85,
  "population_density": 10500,
  "green_space_ratio": 0.15,
  "elevation": 10,
  "land_cover": "urban",
  "content": "Detailed city climate analysis..."
}
\`\`\`

## 🎯 Usage

### 1. Urban Heat Island Dashboard
- View real-time temperature data across multiple cities
- Analyze heat patterns and trends
- Monitor environmental factors

### 2. AI Assistant
Ask questions like:
- "Which cities have the highest temperatures?"
- "Show me cities with good air quality and low heat impact"
- "What mitigation strategies work best for high-density urban areas?"
- "Find cities with effective vegetation coverage"

### 3. Mitigation Strategies
- Get AI-powered recommendations for heat reduction
- View implementation timelines and expected outcomes
- Access technical specifications and best practices

### 4. ML Performance Monitoring
- Track model accuracy and performance metrics
- View training progress and validation scores
- Monitor system health and response times

## 🔌 API Endpoints

### Core APIs
- `POST /api/qdrant/chat` - AI chat with vector database integration
- `POST /api/groq/chat` - Direct Groq AI communication
- `GET /api/qdrant/query` - Vector similarity search
- `POST /api/analyze-uhi` - Urban heat island analysis

### Data APIs
- `GET /api/weather/current` - Current weather data
- `GET /api/mitigation-strategies` - Available mitigation options
- `POST /api/chat-dataset` - Dataset interaction

## 🎨 Key Components

### Dashboard Components
- `TemperatureOverview` - Real-time temperature monitoring
- `HeatMapVisualization` - Interactive heat maps
- `VegetationCoverage` - Urban greenness analysis
- `CityMitigationStrategies` - Mitigation recommendations

### AI Components
- `QdrantAIAssistant` - Vector database AI chat
- `GroqChatInterface` - Direct AI communication
- `MLPerformanceDashboard` - Model metrics visualization

## 🚀 Deployment

### Deploy to Vercel
1. Push your code to GitHub
2. Connect your repository to Vercel
3. Add environment variables in Vercel dashboard
4. Deploy automatically on push

### Environment Variables in Production
Ensure all required environment variables are set in your deployment platform:
- `GROQ_API_KEY`
- `QDRANT_URL`
- `QDRANT_API_KEY`

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines
- Follow TypeScript best practices
- Use Tailwind CSS for styling
- Write comprehensive tests
- Update documentation for new features

## 📊 Performance

- **Response Time**: < 2s for AI queries
- **Vector Search**: < 500ms for similarity matching
- **Real-time Updates**: WebSocket connections for live data
- **Scalability**: Serverless architecture with edge deployment

## 🔒 Security

- API key encryption and secure storage
- Rate limiting on AI endpoints
- Input validation and sanitization
- CORS configuration for secure cross-origin requests

## 📈 Roadmap

- [ ] Multi-language support
- [ ] Advanced ML model training interface
- [ ] Real-time collaboration features
- [ ] Mobile application
- [ ] Integration with more weather APIs
- [ ] Advanced visualization options

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Groq** for high-performance AI inference
- **Qdrant** for vector database capabilities
- **Vercel** for seamless deployment platform
- **OpenWeatherMap** for weather data APIs

## 📞 Support

For support and questions:
- Create an issue on GitHub
- Contact: [your-email@example.com]
- Documentation: [Link to detailed docs]

---

**Built with ❤️ for sustainable urban development and climate resilience**
