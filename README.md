# TransactSafe

TransactSafe is an intelligent fraud detection system built to protect UPI transactions from fraudulent activities, phishing attempts, and unauthorized access. By leveraging advanced machine learning, anomaly detection, and real-time transaction monitoring, TransactSafe ensures that digital payments remain fast, reliable, and secure.


## Description

TransactSafe addresses the growing need for secure digital payments in India's rapidly expanding UPI ecosystem. The platform combines artificial intelligence with real-time monitoring to create a comprehensive fraud prevention system that protects users while maintaining the speed and convenience of digital transactions.

### Key Benefits

- Real-time fraud detection and prevention
- Advanced risk assessment and scoring
- User-friendly interface with comprehensive analytics
- Seamless integration with existing UPI infrastructure
- 24/7 monitoring and threat intelligence

## Features

- **AI-Powered Fraud Detection**: Machine learning algorithms analyze transaction patterns in real-time
- **Risk Assessment Dashboard**: Comprehensive security metrics and threat monitoring
- **Real-Time Alerts**: Instant notifications for suspicious activities and security threats
- **Transaction Analytics**: Detailed insights into spending patterns and financial behavior
- **Multi-Layer Security**: Advanced encryption, biometric verification, and behavioral analysis
- **Mobile Responsive Design**: Optimized experience across all devices and screen sizes
- **UPI Integration**: Seamless integration with all major UPI payment providers
- **Fraud Reporting**: Comprehensive reporting tools for security incidents and patterns

## Tech Stack

### Frontend
- **React 18** - Modern React with hooks and concurrent features
- **Vite** - Fast build tool and development server
- **Tailwind CSS** - Utility-first CSS framework with custom design system
- **Framer Motion** - Smooth animations and micro-interactions
- **Radix UI** - Accessible, unstyled UI components
- **React Hook Form** - Performant forms with easy validation
- **Zod** - TypeScript-first schema validation

### Backend & Services
- **Firebase Authentication** - Secure user authentication and authorization
- **Cloud Firestore** - NoSQL database for real-time data synchronization
- **Machine Learning API** - Custom fraud detection and risk scoring engine
- **Real-time Analytics** - Live transaction monitoring and threat detection

## Getting Started

### Prerequisites

Ensure you have the following installed:
- **Node.js** (version 18 or higher)
- **npm** or **yarn** package manager
- **Git** for version control
- **Firebase account** with project setup

### Installation

1. **Clone the repository**
git clone https://github.com/sudanshup/TransactSafe.git
cd TransactSafe

2. **Install dependencies**
```
npm install

```

3. **Environment setup**
```

cp .env.example .env

```
Update the `.env` file with your Firebase configuration:
```

VITE_FIREBASE_API_KEY=your_api_key_here
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id

```


4. **Firebase configuration**
- Create a Firebase project at Firebase Console
- Enable Authentication (Google provider)
- Set up Firestore database
- Update `src/config/firebase.js` with your credentials

5. **Start development server**

```

npm run dev

```

6. **Open application**
Navigate to `http://localhost:3000` in your browser

### Building for Production

```
npm run build

```

## Usage

1. **Sign Up**: Create an account using Google authentication
2. **Dashboard**: View your security score, transaction analytics, and real-time alerts
3. **Send Money**: Initiate UPI transactions with built-in fraud detection
4. **Monitor Security**: Access detailed risk assessments and security recommendations
5. **View Analytics**: Analyze spending patterns and transaction history


## API Documentation

### Fraud Detection API

The application integrates with a machine learning API for real-time fraud detection:

#### Endpoint: `/predict`

```

POST http://127.0.0.1:5000/predict
Content-Type: application/json

{
"features": [
0.007772198, // Transaction Amount (normalized)
0.4615384615, // Transaction Frequency
0.0, // Recipient Blacklist Status
// ... additional feature values
]
}

```


#### Response Format

```

{
"prediction": , // 0 = Safe, 1 = Fraudulent
"probability": [0.95, 0.05] // Confidence scores
}

```

