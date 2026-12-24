# VASTAVA – AI-Powered Fake News and Deepfake Photo Detection System

VASTAVA is an AI-powered web application designed to help users identify potentially misleading news content and manipulated images. It provides a unified platform where users can submit news text or upload images and receive automated detection results.

The project combines Machine Learning, Natural Language Processing (NLP), and Full-Stack Web Development to make digital content verification more accessible.

## Features

- **Fake News Detection:** Classifies news content as REAL or FAKE using a machine learning model.
- **Deepfake Photo Detection:** Provides an image-based detection module for identifying potentially manipulated images.
- **Automated Predictions:** Processes user input through backend APIs and returns detection results.
- **Web-Based Interface:** Provides an accessible interface for submitting text and images.
- **Model Integration:** Integrates a trained machine learning pipeline with the backend.

## Technology Stack
| Component | Technologies |
| Frontend | React.js, TypeScript, Vite, CSS |
| Backend | Python, FastAPI, Pydantic |
| Machine Learning | Scikit-learn, TF-IDF, Logistic Regression |
| Model Persistence | Joblib |
| Database | MongoDB |
| API Communication | REST APIs, Fetch API |

## System Architecture
VASTAVA follows a frontend-backend architecture.
1. **User Input:** Users submit news text or upload an image through the web interface.
2. **Frontend:** React.js and TypeScript handle user interaction and send requests to the backend.
3. **Backend:** FastAPI receives and processes requests through REST API endpoints.
4. **Detection:** The relevant detection module processes the submitted content.
5. **Prediction:** The backend returns the detection result to the frontend.
6. **Result Display:** The application displays the prediction to the user.

### Fake News Detection Workflow
```text
News Text Input
      |
      v
React Frontend
      |
      v
FastAPI Backend
      |
      v
TF-IDF Vectorization
      |
      v
Logistic Regression Model
      |
      v
REAL / FAKE Prediction
      |
      v
Result Display
```

## Machine Learning Approach
The fake news detection module uses:
- **TF-IDF (Term Frequency–Inverse Document Frequency):** Converts textual news content into numerical features.
- **Logistic Regression:** Classifies the extracted text features into REAL or FAKE categories.
- **Scikit-learn:** Used to build and evaluate the machine learning pipeline.
- **Joblib:** Used to save and load the trained model.

## API Integration
The fake news detection module is integrated with the frontend through a FastAPI endpoint.
| Property | Details |
| Endpoint | `/api/v1/predict` |
| HTTP Method | POST |
| Input | News text |
| Processing | TF-IDF and Logistic Regression |
| Output | REAL or FAKE prediction |

## Project Status
- Fake news detection: Implemented.
- Frontend and backend integration: Implemented.
- Deepfake photo detection: Under development.
- Database integration: MongoDB.

## Future Enhancements
- Improve deepfake image detection capabilities.
- Introduce multilingual fake news detection.
- Add explainable AI features to make predictions easier to understand.
- Improve detection performance through further model evaluation.
- Extend support for additional forms of digital content.

## Disclaimer
VASTAVA provides automated predictions based on machine learning models. Its results should be treated as indicative and not as definitive proof that a news article or image is genuine or manipulated.

## Author
Shankar Kammar
Computer Science and Engineering Student


