# Abroad Study Prediction App 🌍🎓

A premium, full-stack application built for students to predict international education costs using Machine Learning.

## 🚀 Tech Stack

- **Frontend**: React.js (Vite)
- **Backend**: Python Flask (REST API)
- **ML Model**: Random Forest Regressor (Scikit-learn)
- **Styling**: TailwindCSS + Framer Motion
- **Icons**: Lucide React
- **Notifications**: React Hot Toast

## 🛠️ Setup Instructions

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Create and activate a virtual environment (optional but recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Configure environment:
   - Copy `.env.example` to `.env`
   - Ensure `model.pkl` is present in the `backend/` folder.
5. Run the server:
   ```bash
   python app.py
   ```
   The API will be available at `http://localhost:5000`.

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Configure environment:
   - Copy `.env.example` to `.env`
4. Run the development server:
   ```bash
   npm run dev
   ```
   The app will be available at `http://localhost:5173`.

## 📁 Project Structure

- `/backend`: Flask API, ML model loading, and prediction logic.
- `/frontend`: React source code, components, and Tailwind configuration.

## 🧠 ML Model Details

The model (Random Forest) expects 12 features from the `International_Education_Costs` dataset, including tuition, living cost index, and rent. It returns a predicted total education cost in USD.

## 🎨 Design Philosophy

The UI follows a **Glassmorphic** design language with ultra-vibrant colors and smooth **Framer Motion** transitions to provide a world-class user experience.
