# AI Product Recommendation Web App

A complete ML-driven web application that combines multiple AI domains (ML, NLP, CV, GenAI) with full-stack development and analytics visualization for furniture product recommendations.

## 🚀 Project Overview

This application uses AI to recommend furniture products and generate creative product descriptions. It features a conversational recommendation interface and comprehensive analytics dashboard.

### Key Features

- **Smart Product Recommendations**: AI-powered semantic search using vector embeddings
- **Creative Product Descriptions**: Generative AI for engaging product descriptions
- **Image-based Recommendations**: Computer vision for visual similarity matching
- **Analytics Dashboard**: Comprehensive insights into product data
- **Conversational Interface**: Interactive recommendation experience

## 🛠️ Tech Stack

### Backend
- **FastAPI**: Modern, fast web framework for building APIs
- **FAISS**: Vector database for efficient similarity search
- **SentenceTransformers**: NLP model for text embeddings
- **HuggingFace Transformers**: GenAI model (FLAN-T5) for description generation
- **PyTorch**: Deep learning framework

### Frontend
- **React**: Modern UI library
- **React Router**: Client-side routing
- **Axios**: HTTP client for API communication
- **Tailwind CSS**: Utility-first CSS framework
- **Recharts**: Data visualization library

### AI/ML Components
- **Machine Learning**: FAISS-based vector similarity search
- **Natural Language Processing**: SentenceTransformer embeddings
- **Computer Vision**: Image embeddings for visual similarity
- **Generative AI**: FLAN-T5 for creative product descriptions

## 📁 Project Structure

```
ai_recom/
├── backend/
│   ├── app.py                 # Main FastAPI application
│   ├── working_app.py         # Alternative server with error handling
│   ├── run_server.bat         # Windows batch file to start server
│   └── test_endpoint.py       # API testing script
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Recommend.jsx  # Recommendation interface
│   │   │   └── Analytics.jsx  # Analytics dashboard
│   │   ├── api.js             # API client configuration
│   │   └── App.js             # Main React component
│   └── package.json           # Frontend dependencies
├── data/
│   ├── cleaned_products.csv   # Processed product dataset
│   └── clustered_products.csv # Clustered product data
├── models/
│   ├── faiss_index.bin        # FAISS vector index
│   ├── image_embeddings.pkl   # Image embeddings
│   ├── kmeans.pkl            # K-means clustering model
│   └── meta.pkl              # Metadata for vector index
└── notebooks/
    └── loadingfiles.ipynb     # Data processing notebook
```

## 🚀 Quick Start

### Prerequisites

- Python 3.8+
- Node.js 16+
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd ai_recom
   ```

2. **Set up Backend**
   ```bash
   # Create virtual environment
   python -m venv venv
   
   # Activate virtual environment
   # Windows:
   .\venv\Scripts\Activate.ps1
   # macOS/Linux:
   source venv/bin/activate
   
   # Install dependencies
   pip install fastapi uvicorn pandas faiss-cpu sentence-transformers transformers torch
   ```

3. **Set up Frontend**
   ```bash
   cd frontend
   npm install
   ```

### Running the Application

1. **Start the Backend Server**
   ```bash
   cd backend
   python app.py
   ```
   The API will be available at `http://localhost:8000`

2. **Start the Frontend Development Server**
   ```bash
   cd frontend
   npm start
   ```
   The React app will be available at `http://localhost:3000`

3. **Test the API**
   ```bash
   # Test endpoint
   curl http://localhost:8000/test
   
   # Test recommendation
   curl -X POST http://localhost:8000/recommend \
     -H "Content-Type: application/json" \
     -d '{"query": "chair", "top_k": 5}'
   ```

## 📊 API Endpoints

### Core Endpoints

- `GET /` - Welcome message
- `GET /test` - Health check endpoint
- `POST /recommend` - Get product recommendations based on text query
- `POST /search-products` - Alternative search endpoint
- `POST /recommend-by-id` - Get similar products based on product ID
- `POST /generate-description` - Generate creative product description
- `GET /analytics` - Get dataset analytics and statistics

### Example API Usage

```python
import requests

# Get recommendations
response = requests.post('http://localhost:8000/recommend', 
                        json={'query': 'modern chair', 'top_k': 5})
recommendations = response.json()

# Generate description
response = requests.post('http://localhost:8000/generate-description',
                        json={'product_id': 'product_123'})
description = response.json()

# Get analytics
response = requests.get('http://localhost:8000/analytics')
analytics = response.json()
```

## 🤖 AI/ML Components

### 1. Machine Learning (ML)
- **Vector Similarity Search**: Uses FAISS for efficient product recommendations
- **Clustering**: K-means clustering for product categorization
- **Embedding-based Search**: Semantic search using product descriptions

### 2. Natural Language Processing (NLP)
- **Text Embeddings**: SentenceTransformer model for text processing
- **Semantic Search**: Vector-based similarity matching
- **Text Analysis**: Product description processing and analysis

### 3. Computer Vision (CV)
- **Image Embeddings**: Visual similarity matching for products
- **Image Classification**: Product category identification from images
- **Visual Recommendations**: Image-based product suggestions

### 4. Generative AI (GenAI)
- **Creative Descriptions**: FLAN-T5 model for generating engaging product descriptions
- **Content Generation**: AI-powered marketing copy for products
- **Personalized Content**: Context-aware description generation

## 📈 Analytics Features

The analytics dashboard provides insights into:

- **Product Statistics**: Total count, price analysis
- **Category Distribution**: Top product categories
- **Brand Analysis**: Popular brands and their performance
- **Cluster Analysis**: Product clustering insights
- **Price Trends**: Price distribution and statistics

## 🔧 Configuration

### Environment Variables

Create a `.env` file in the backend directory:

```env
# API Configuration
API_HOST=0.0.0.0
API_PORT=8000

# Model Configuration
EMBEDDING_MODEL=all-MiniLM-L6-v2
GENERATION_MODEL=google/flan-t5-base

# Data Paths
DATA_PATH=../data/cleaned_products.csv
MODEL_PATH=../models/
```

### Frontend Configuration

Update `frontend/src/api.js` to point to your backend:

```javascript
const API = axios.create({ baseURL: "http://localhost:8000" });
```

## 🧪 Testing

### Backend Testing
```bash
cd backend
python test_endpoint.py
```

### Frontend Testing
```bash
cd frontend
npm test
```

## 📝 Dataset Information

The dataset includes the following columns:
- `title`: Product name
- `brand`: Product brand
- `description`: Product description
- `price`: Product price
- `categories`: Product categories
- `images`: Product image URLs
- `manufacturer`: Product manufacturer
- `package_dimensions`: Package size information
- `country_of_origin`: Manufacturing country
- `material`: Product material
- `color`: Product color
- `uniq_id`: Unique product identifier

## 🚀 Deployment

### Backend Deployment
```bash
# Using uvicorn
uvicorn app:app --host 0.0.0.0 --port 8000

# Using gunicorn (production)
gunicorn -w 4 -k uvicorn.workers.UvicornWorker app:app
```

### Frontend Deployment
```bash
cd frontend
npm run build
# Deploy the build folder to your hosting service
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 🆘 Troubleshooting

### Common Issues

1. **Virtual Environment Issues**
   ```bash
   # Recreate virtual environment
   Remove-Item -Recurse -Force venv
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```

2. **Port Already in Use**
   ```bash
   # Kill process on port 8000
   netstat -ano | findstr :8000
   taskkill /PID <PID> /F
   ```

3. **Model Loading Issues**
   - Ensure all model files are present in the `models/` directory
   - Check that data files exist in the `data/` directory

### Getting Help

- Check the API documentation at `http://localhost:8000/docs`
- Review the console logs for error messages
- Ensure all dependencies are properly installed

## 🎯 Assignment Compliance

This project fulfills all assignment requirements:

- ✅ **Machine Learning**: FAISS-based recommendation system
- ✅ **Natural Language Processing**: SentenceTransformer embeddings
- ✅ **Computer Vision**: Image embeddings and visual similarity
- ✅ **Generative AI**: FLAN-T5 for creative descriptions
- ✅ **Vector Database**: FAISS for semantic search
- ✅ **Frontend**: React with routing and analytics
- ✅ **Backend**: FastAPI with comprehensive endpoints
- ✅ **Analytics**: Dedicated analytics page with visualizations
- ✅ **Tech Stack**: FastAPI + React + FAISS + HuggingFace + LangChain integration

## 📞 Contact

For questions or support, please open an issue in the repository.
