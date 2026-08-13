# Implementation and Testing Documentation

This document outlines the detailed software implementation approach and the testing strategies employed for the **Abroad Study Cost Predictor & Assistant** application. 

## 1. System Implementation

The application employs a modern decoupled architecture, combining a client-centric frontend with an AI-driven, data-processing backend.

### 1.1 Frontend Implementation
The frontend is designed with an emphasis on high performance and a premium user experience.
- **Framework & Build Tool:** Built using **React.js**. The application leverages **Vite** as a module bundler, ensuring lightning-fast Hot Module Replacement (HMR) during development and highly optimized builds for performance.
- **Styling Architecture:** Constructed using **Tailwind CSS**, implementing a Glassmorphic design to provide a modern, sleek aesthetic. **Framer Motion** is integrated to handle complex UI state transitions and micro-animations fluidly without blocking the main browser thread.
- **State Management & Routing:** Component states are locally managed to reduce overhead, with standard routing protocols to switch between the interactive chat interfaces, the dashboard, and the data inputs efficiently.

### 1.2 Backend Implementation
The backend acts as a robust API layer built in Python, coordinating between the machine learning models and third-party AI services.
- **Framework:** Developed using **Flask**, producing a lightweight RESTful API.
- **Routing Modules:** The backend logic is strictly decoupled into distinct routing files:
  - `predict_route.py`: Core machine learning prediction mechanism utilizing the `model_bundle.pkl`.
  - `chat_route.py`: Handles continuous user conversation context processing via LLM.
  - `smart_panel_route.py`: Yields dynamic datasets mapping closely to user demographics.
- **Data Integration & Caching:** To provide immediate responses, the backend implements **In-Memory Caching**. It effectively stores frequent database queries or LLM structural calls, heavily mitigating the rate of external API exhaustion (429 Rate Limits).

### 1.3 Machine Learning & AI Implementations
- **Numerical Prediction:** Utilizes Scikit-Learn's **Random Forest Regressor**, trained on an extensive `International_Education_Costs.csv` dataset. Input values undergo dynamic encoding, enabling precise cost estimations based on multidimensional features like `Level`, `Program`, and `City`. Values are evaluated and securely transformed matching specified target currency variables (e.g., INR limits).
- **Conversational Intelligence:** Originally powered by DeepSeek and older PaLM/GenerativeAI models, the routing has been successfully migrated to the new **Google GenAI SDK** targeting the `Gemini 2.5 Flash` model. The bot operates with exponential backoff scripts and centralized logic handling robust prompt engineering without visual UI provider branding dependencies.

---

## 2. Testing Strategies

Quality assurance is verified mechanically across the backend routing using Python-driven API testing scripts. These verifications ensure data pipelines are secure and accurate before reaching the React client.

### 2.1 Backend Endpoint Integrations (`verify_endpoints.py`)
This script isolates testing for foundational routing data. It verifies whether the core datasets are hydrating correctly.
- **`/api/options`**: Asserts a `200 OK` status. Dynamically reads standard arrays for structural validity (verifying `countries`, `programs`, `levels` are populated efficiently from the CSV fallback without crashing).
- **`/api/lookup`**: Issues a POST payload (e.g., extracting data for `"Country": "USA"`, `"Program": "Computer Science"`). It specifically validates the dynamic calculation of categorical means (`Rent`, `Tuition`) and asserts that proper university instances map directly to the given parameters.

### 2.2 Model Prediction Testing (`verify_predict.py`)
Because the Random Forest application maps across numerous factors, predictions are strictly tested locally simulating real-world client requests.
- Given a detailed JSON payload detailing `City`, `Level`, `Duration_Years`, and strict financial limits like `Budget_INR`, this test hits the `/api/predict` route.
- **Verification of Output Keys:** It checks if the `estimated_details` object accurately resolves.
- **Currency Validation:** It explicitly checks for the successful inclusion of localized currency conversions like `Tuition_INR` and `Rent_INR`, asserting failure if the model defaults incorrectly to USD.

### 2.3 Dynamic Route Filtering Testing (`verify_city_filter.py`)
As users sift through application drop-downs, the logic heavily relies on query parameter filtering.
- Asserts normal non-parameter requests return global city matrices appropriately.
- Simulates query queries like `?country=USA` and `?country=UK`, and maps the resulting JSON lists to ensure strict categorical containment (i.e., verifying no French cities return in a query dedicated to the UK).

## 3. Future Testing Capabilities

While current verifications rely entirely on API contract validation manually executed via local backend scripts, future implementation loops expect:
- Implementing **PyTest** to strictly auto-run backend unit verifications per PR.
- Introducing **Jest** alongside **React Testing Library** locally intercepting frontend renders ensuring all Framer Motion layouts fire properly.
- Comprehensive load testing using tools like **Locust** simulating concurrent bot interactions ensuring GenAI and REST caching hold effectively against severe external rate blocks.
