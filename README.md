# 🛫 TripTactix - AI Travel Planning Chatbot

An intelligent multi-agent travel chatbot powered by Google Gemini AI that provides comprehensive travel assistance including real-time flight searches, hotel bookings, and personalized itinerary generation using Retrieval-Augmented Generation (RAG).

## 🌟 Features

### Core Capabilities
- **✈️ Flight Search**: Real-time flight availability using Amadeus API
- **🏨 Hotel Booking**: Comprehensive hotel search with ratings and pricing
- **🤖 AI Itinerary Generator**: Personalized travel plans powered by Google Gemini 2.5 Flash
- **💬 Conversational AI**: Natural language understanding with intent recognition
- **🌐 Modern Web UI**: Responsive Next.js interface with real-time chat

### Advanced Features
- **Multi-Agent Architecture**: Specialized agents for flights, hotels, and itinerary planning
- **RAG Technology**: Vector-based knowledge retrieval with FAISS
- **Context-Aware Responses**: Maintains conversation history and user preferences
- **Smart Recommendations**: Location-specific suggestions and cultural insights
- **Real-Time Integration**: Live data from Amadeus API
- **Fallback System**: Graceful degradation with offline itinerary templates

## 🏗️ Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Frontend      │    │   Backend API    │    │  External APIs  │
│   (Next.js +    │◄──►│   (FastAPI)      │◄──►│  (Amadeus API)  │
│    React)       │    │                  │    │                 │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                              │
                              ▼
                    ┌──────────────────┐
                    │  Orchestrator    │
                    │  (Intent/Entity  │
                    │   Recognition)   │
                    └──────────────────┘
                              │
                    ┌─────────┼─────────┐
                    ▼         ▼         ▼
            ┌──────────┐ ┌──────────┐ ┌──────────┐
            │  Flight  │ │  Hotel   │ │   RAG    │
            │  Agent   │ │  Agent   │ │  Agent   │
            └──────────┘ └──────────┘ └──────────┘
                              │
                              ▼
                    ┌──────────────────┐
                    │  Google Gemini   │
                    │  (AI + Vector    │
                    │   Embeddings)    │
                    └──────────────────┘
```

## 🚀 Quick Start

### Prerequisites

- **Python 3.9+**
- **Node.js 18+** and **pnpm**
- **Google Gemini API Key** ([Get it here](https://makersuite.google.com/app/apikey))
- **Amadeus API Credentials** ([Sign up](https://developers.amadeus.com/))

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/shreyak541/TripTactix_AI_Travel_Planning_Chatbot
   cd Travel-Based-Chatbot
   ```

2. **Backend Setup**
   ```bash
   cd backend
   python -m venv venv
   
   # On Windows
   .\venv\Scripts\activate
   
   # On macOS/Linux
   source venv/bin/activate
   
   pip install -r requirements.txt
   ```

3. **Configure Environment Variables**
   
   Create a `.env` file in the project root:
   ```bash
   cp .env.example .env
   ```
   
   Edit `.env` with your API keys:
   ```env
   # Google Gemini API
   GEMINI_API_KEY=your_gemini_api_key_here
   
   # Amadeus API (Flights & Hotels)
   AMADEUS_API_KEY=your_amadeus_key
   AMADEUS_API_SECRET=your_amadeus_secret
   ```

4. **Start the Backend Server**
   ```bash
   cd backend
   uvicorn main:app --reload --host 0.0.0.0 --port 8000
   ```
   
   Backend will be available at: `http://localhost:8000`
   
   API docs at: `http://localhost:8000/docs`

5. **Frontend Setup**
   
   Open a new terminal:
   ```bash
   cd frontend
   pnpm install
   pnpm dev
   ```
   
   Frontend will be available at: `http://localhost:3000`

### Quick Start Script

Alternatively, use the startup script:
```bash
python start_app.py
```

## 🔧 Configuration

### Environment Variables

Create a `.env` file in the project root with these variables:

```env
# Google Gemini API (Required for AI features)
GEMINI_API_KEY=your_gemini_api_key_here

# Amadeus API (Required for flights & hotels)
AMADEUS_API_KEY=your_amadeus_api_key
AMADEUS_API_SECRET=your_amadeus_api_secret

# Optional: Amadeus Hotel-specific credentials
AMADEUS_HOTEL_API_KEY=your_amadeus_key
AMADEUS_HOTEL_API_SECRET=your_amadeus_secret
```

### Getting API Keys

1. **Google Gemini API**
   - Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
   - Sign in with your Google account
   - Click "Create API Key"
   - Copy and paste into `.env`

2. **Amadeus API**
   - Go to [Amadeus for Developers](https://developers.amadeus.com/)
   - Create a free account
   - Create a new app in the dashboard
   - Copy API Key and API Secret
   - Use the **Self-Service** tier for testing (free)

## 📁 Project Structure

```
Travel-Based-Chatbot/
├── backend/
│   ├── agents/
│   │   ├── flight_agent/          # Amadeus flight search
│   │   │   ├── __init__.py
│   │   │   └── flight_agent.py
│   │   ├── hotel_agent/           # Amadeus hotel search
│   │   │   ├── __init__.py
│   │   │   └── hotel_agent.py
│   │   └── rag_agent/             # AI itinerary generation
│   │       ├── __init__.py
│   │       ├── rag_agent.py
│   │       ├── holiday_itinerary_book.pdf
│   │       └── README.md
│   ├── orchestrator/
│   │   ├── __init__.py
│   │   └── chatbot_orchestrator.py  # Intent routing & NLP
│   ├── main.py                    # FastAPI app & endpoints
│   ├── requirements.txt           # Python dependencies
│   └── env_template.txt           # Environment template
├── frontend/
│   ├── app/
│   │   ├── page.tsx               # Homepage
│   │   ├── flights/page.tsx       # Flight search UI
│   │   ├── hotels/page.tsx        # Hotel search UI
│   │   └── itinerary/page.tsx     # AI chat interface
│   ├── components/                # Reusable React components
│   ├── lib/                       # Utilities
│   ├── public/                    # Static assets
│   ├── package.json               # Node dependencies
│   └── pnpm-lock.yaml             # Lock file
├── .env.example                   # Example environment file
├── .gitignore                     # Git ignore rules
├── start_app.py                   # Startup helper script
├── Holiday_Itinerary_Book.pdf     # RAG knowledge base
└── README.md                      # This file
```

## 🎯 Usage Examples

### 1. Flight Search (via UI)
- Navigate to **Flights** page
- Enter origin: `DEL` (New Delhi), destination: `BOM` (Mumbai)
- Select departure date
- Click "Search Flights"
- View real-time results with prices in INR

### 2. Hotel Search (via UI)
- Navigate to **Hotels** page
- Enter location (latitude/longitude or city)
- Select check-in and check-out dates
- Specify number of guests
- Browse results with ratings and amenities

### 3. AI Itinerary Generation (Chat Interface)
Navigate to **Itinerary** page and chat:

```
User: "Plan a 7-day trip to Japan"
AI: [Generates comprehensive itinerary with:
     - Day-by-day activities
     - Restaurant recommendations
     - Cultural insights
     - Transportation tips
     - Budget estimates
     - Packing suggestions]
```

```
User: "I want a romantic getaway to Paris for 3 days"
AI: [Creates romantic Paris itinerary with:
     - Couple-friendly activities
     - Fine dining spots
     - Scenic locations
     - Local experiences]
```

## 🔌 API Endpoints

Access API documentation at `http://localhost:8000/docs`

### Core Endpoints
- `GET /` - Health check
- `POST /chat` - Conversational chat interface

### Flight Agent
- `GET /flight` - Search flights
  ```
  ?origin=DEL&destination=BOM&departure_date=2025-12-01
  ```

### Hotel Agent
- `GET /hotel` - Search hotels
  ```
  ?latitude=19.0760&longitude=72.8777&checkin=2025-12-01&checkout=2025-12-05
  ```

### RAG Agent (Itinerary Generation)
- `GET /rag` - Generate itinerary
  ```
  ?query=Plan a 5-day trip to Tokyo
  ```
- `GET /rag/integrated` - Complete itinerary with flights & hotels
- `POST /rag/set-flight-data` - Inject flight data
- `POST /rag/set-hotel-data` - Inject hotel data

## 🛠️ Technology Stack

### Backend
- **FastAPI** - High-performance web framework
- **LangChain** - RAG orchestration framework
- **Google Gemini 2.5 Flash** - LLM for itinerary generation
- **FAISS** - Vector database for semantic search
- **httpx** - Async HTTP client
- **python-dotenv** - Environment management

### Frontend
- **Next.js 14** - React framework with App Router
- **TypeScript** - Type-safe development
- **Radix UI** - Accessible component primitives
- **Tailwind CSS** - Utility-first styling
- **React Markdown** - Markdown rendering
- **Lucide Icons** - Icon library

### APIs & Services
- **Amadeus API** - Flight and hotel data
- **Google AI Studio** - Gemini API access

## 🚀 Deployment

### Backend Deployment (Render/Railway/Heroku)
```bash
# Install dependencies
pip install -r backend/requirements.txt

# Set environment variables in platform dashboard

# Start command
uvicorn backend.main:app --host 0.0.0.0 --port $PORT
```

### Frontend Deployment (Vercel/Netlify)
```bash
# Build command
cd frontend && pnpm build

# Output directory
frontend/.next

# Environment variables
# Add NEXT_PUBLIC_API_URL with your backend URL
```

### Environment Variables for Production
Remember to set all required environment variables in your deployment platform:
- `GEMINI_API_KEY`
- `AMADEUS_API_KEY`
- `AMADEUS_API_SECRET`

## 🐛 Troubleshooting

### Common Issues

**1. Backend won't start**
```bash
# Check if port 8000 is already in use
netstat -ano | findstr :8000

# Kill the process or use a different port
uvicorn main:app --port 8001
```

**2. Frontend can't connect to backend**
- Ensure backend is running on `http://localhost:8000`
- Check CORS settings in `backend/main.py`
- Verify API URL in frontend code

**3. Gemini API errors**
- Verify your API key is valid
- Check you haven't exceeded rate limits
- Ensure `GEMINI_API_KEY` is properly set in `.env`

**4. No flight results**
- Amadeus test environment has limited data
- Use airport codes like: `DEL`, `BOM`, `BLR`, `JFK`, `LHR`
- Select dates at least 7 days in the future

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is open-source and available under the MIT License.

## 🙏 Acknowledgments

- **Google Gemini** - Advanced AI language model
- **Amadeus API** - Comprehensive travel data
- **LangChain** - RAG implementation framework
- **FastAPI** - Modern Python web framework
- **Next.js** - React framework
- **Vercel** - UI components inspiration

## 📞 Support

For questions, issues, or feature requests:
- Open an issue on [GitHub](https://github.com/shreyak541/TripTactix_AI_Travel_Planning_Chatbot/issues)
- Start a discussion in the repository

---

**Happy Traveling! ✈️🏨🌍**
