# 🌸 Iris Flower Classification API

A Machine Learning web application developed by **Deepika**, which classifies Iris flowers into one of three species—**Setosa, Versicolor, or Virginica**—using four flower measurements. The project is built with **Python, Flask, Scikit-learn, HTML/CSS, and Docker**, and demonstrates an end-to-end ML deployment workflow.

---

# 📁 Project Structure

```text
iris-api/
├── templates/
│   └── index.html          # Frontend user interface
├── app.py                  # Flask application and prediction API
├── train.py                # Model training script
├── iris_model.pkl          # Trained Random Forest model
├── Dockerfile              # Docker configuration
├── requirements.txt        # Project dependencies
└── .gitignore              # Git ignored files
```

---

# 🚀 Features

- Predicts Iris flower species using machine learning
- User-friendly web interface
- REST API for predictions
- Random Forest Classifier trained on the Iris dataset
- Docker support for containerized deployment
- Lightweight and easy to deploy

---

# 🛠️ Tech Stack

- Python 3.12
- Flask
- Scikit-learn
- NumPy
- Joblib
- HTML
- CSS
- Docker
- Gunicorn

---

# ⚙️ Local Installation

## 1. Create a Virtual Environment

Using Conda:

```bash
conda create -n iris-mlops python=3.12 -y
conda activate iris-mlops
```

Or using Python Virtual Environment:

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Linux / macOS
source venv/bin/activate
```

---

## 2. Install Dependencies

```bash
pip install -r requirements.txt
```

The project requires:

- Flask
- Scikit-learn
- NumPy
- Joblib
- Gunicorn

---

# 🧠 Training the Model

Train a fresh machine learning model using:

```bash
python train.py
```

This script:

- Loads the Iris dataset
- Trains a Random Forest classifier
- Saves the trained model as

```text
iris_model.pkl
```

---

# ▶️ Running the Application

Start the Flask server:

```bash
PORT=5001 python app.py
```

Once the server starts, open your browser and visit:

```
http://127.0.0.1:5001
```

---

# 🐳 Docker Deployment

## Build the Docker Image

```bash
docker build -t iris-api .
```

## Run the Docker Container

```bash
docker run -e PORT=5001 -p 5001:5001 iris-api
```

The application will be available at:

```
http://localhost:5001
```

---

# 📡 REST API

## Home Page

### Endpoint

```
GET /
```

### Description

Returns the application's frontend interface where users can enter flower measurements and obtain predictions.

---

## Predict Iris Species

### Endpoint

```
POST /predict
```

### Headers

```http
Content-Type: application/json
```

### Sample Request

```json
{
    "sepal_length": 5.1,
    "sepal_width": 3.5,
    "petal_length": 1.4,
    "petal_width": 0.2
}
```

### Sample Response

```json
{
    "class": "Setosa"
}
```

---

# 📂 Model Information

**Algorithm:** Random Forest Classifier

**Dataset:** Iris Dataset (Scikit-learn)

**Input Features**

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

**Output Classes**

- Setosa
- Versicolor
- Virginica

---

# 💻 Author

**Deepika**

B.Tech CSE (Cyber Security & Digital Forensics)

VIT Bhopal University

GitHub: *Add your GitHub profile here*

LinkedIn:# 🌸 Iris Flower Classification API

A Machine Learning web application developed by **Deepika**, which classifies Iris flowers into one of three species—**Setosa, Versicolor, or Virginica**—using four flower measurements. The project is built with **Python, Flask, Scikit-learn, HTML/CSS, and Docker**, and demonstrates an end-to-end ML deployment workflow.

---

# 📁 Project Structure

```text
iris-api/
├── templates/
│   └── index.html          # Frontend user interface
├── app.py                  # Flask application and prediction API
├── train.py                # Model training script
├── iris_model.pkl          # Trained Random Forest model
├── Dockerfile              # Docker configuration
├── requirements.txt        # Project dependencies
└── .gitignore              # Git ignored files
```

---

# 🚀 Features

- Predicts Iris flower species using machine learning
- User-friendly web interface
- REST API for predictions
- Random Forest Classifier trained on the Iris dataset
- Docker support for containerized deployment
- Lightweight and easy to deploy

---

# 🛠️ Tech Stack

- Python 3.12
- Flask
- Scikit-learn
- NumPy
- Joblib
- HTML
- CSS
- Docker
- Gunicorn

---

# ⚙️ Local Installation

## 1. Create a Virtual Environment

Using Conda:

```bash
conda create -n iris-mlops python=3.12 -y
conda activate iris-mlops
```

Or using Python Virtual Environment:

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Linux / macOS
source venv/bin/activate
```

---

## 2. Install Dependencies

```bash
pip install -r requirements.txt
```

The project requires:

- Flask
- Scikit-learn
- NumPy
- Joblib
- Gunicorn

---

# 🧠 Training the Model

Train a fresh machine learning model using:

```bash
python train.py
```

This script:

- Loads the Iris dataset
- Trains a Random Forest classifier
- Saves the trained model as

```text
iris_model.pkl
```

---

# ▶️ Running the Application

Start the Flask server:

```bash
PORT=5001 python app.py
```

Once the server starts, open your browser and visit:

```
http://127.0.0.1:5001
```

---

# 🐳 Docker Deployment

## Build the Docker Image

```bash
docker build -t iris-api .
```

## Run the Docker Container

```bash
docker run -e PORT=5001 -p 5001:5001 iris-api
```

The application will be available at:

```
http://localhost:5001
```

---

# 📡 REST API

## Home Page

### Endpoint

```
GET /
```

### Description

Returns the application's frontend interface where users can enter flower measurements and obtain predictions.

---

## Predict Iris Species

### Endpoint

```
POST /predict
```

### Headers

```http
Content-Type: application/json
```

### Sample Request

```json
{
    "sepal_length": 5.1,
    "sepal_width": 3.5,
    "petal_length": 1.4,
    "petal_width": 0.2
}
```

### Sample Response

```json
{
    "class": "Setosa"
}
```

---

# 📂 Model Information

**Algorithm:** Random Forest Classifier

**Dataset:** Iris Dataset (Scikit-learn)

**Input Features**

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

**Output Classes**

- Setosa
- Versicolor
- Virginica

---

# 💻 Author

**Deepika**

B.Tech CSE (Cyber Security & Digital Forensics)



---

# 📜 License

This project is created for educational purposes and learning Machine Learning deployment using Flask and Docker.

---

# 📜 License

This project is created for educational purposes and learning Machine Learning deployment using Flask and Docker.
