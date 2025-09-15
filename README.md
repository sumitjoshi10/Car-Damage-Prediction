# 🚗 Car Damage Prediction

This is a **Streamlit-based web application** that predicts the type of
**car damage** from uploaded vehicle images.

It provides an interactive interface where users can upload a car image
and instantly receive a **damage classification** across six categories.

------------------------------------------------------------------------

## 🛑 Problem Statement

Automobile insurance companies, garages, and inspection services face
challenges in assessing car damage from images. Manual inspection can
be:

-   **Time-consuming** -- requiring physical verification and human
    assessment.
-   **Inconsistent** -- prone to human bias and misinterpretation.
-   **Limited** -- traditional methods do not leverage the advancements
    in computer vision.

As a result, stakeholders struggle to:

-   Quickly identify the **type of car damage**.
-   Reduce **fraudulent claims**.
-   Standardize **damage assessment** for efficient decision-making.

------------------------------------------------------------------------

## ✅ Solution Implemented

This project provides a **deep learning-based Car Damage Prediction
application** that automates the process by:

-   Leveraging **Transfer Learning with ResNet50** fine-tuned for car
    damage classification.

-   Using **Optuna** for systematic hyperparameter tuning (optimal
    `lr=0.0004`, `dropout_rate=0.69`).

-   Providing a **Streamlit web interface** for easy real-world
    testing.

-   Delivering **instant predictions** into one of six categories:

    -   Front Breakage
    -   Front Crushed
    -   Front Normal
    -   Rear Breakage
    -   Rear Crushed
    -   Rear Normal

The final model achieved a **Weighted Average F1-score of 0.97** on the
validation set.

------------------------------------------------------------------------

## 📊 Datasets Used

The dataset consists of **car images labeled across six categories** of
front and rear conditions.
The data was preprocessed and augmented to improve model generalization.

------------------------------------------------------------------------

## 📸 App Demo

Users can upload a car image through the web app and instantly receive a
**predicted damage classification**.

![App Demo](snapshot/image.png)

🌐 Live Demo:  
👉 [Car Damage Prediction](https://car-damage-prediction-01.streamlit.app/)  

------------------------------------------------------------------------

## 🚀 Features

-   Upload a car image through a **simple and clean UI**.
-   Get real-time prediction of car damage.
-   Built-in **deep learning pipeline** with:
    -   **Baseline CNN** (for initial testing).
    -   **CNN with Regularization** (BatchNorm, Dropout, L2).
    -   **EfficientNet-B0** Transfer Learning (intermediate).
    -   **ResNet50 Fine-Tuning** (final model).
-   Hyperparameter tuning using **Optuna**.
-   Trained weights stored and loaded for efficient inference.

------------------------------------------------------------------------

## 📂 Project Structure

    Car-Damage-Prediction/
    │
    ├── app.py                  # Streamlit application
    ├── main.py                 # FastAPI Server
    ├── requirements.txt        # Dependencies
    │
    ├── experiment/             
    │   └── damage_prediction.ipynb   # Model experiments & logs
    │
    ├── helper_function/
    │   ├── model_class.py      # Defines CarClassificationResNet
    │   └── model_helper.py     # Prediction logic
    │
    ├── model/
    │   └── saved_model.pth     # Trained ResNet50 model weights
    │
    ├── README.md               # Project documentation

------------------------------------------------------------------------

## ⚙️ Installation & Setup

1️⃣ Clone the repository

``` bash
git clone https://github.com/sumitjoshi10/Car-Damage-Prediction.git
cd Car-Damage-Prediction
```
2️⃣ Create a virtual environment (optional but recommended)
``` bash
python -m venv venv
source venv/bin/activate   # Mac/Linux
venv\Scripts\activate      # Windows
```

3️⃣ Install dependencies

``` bash
pip install -r requirements.txt
```

4️⃣ Run the application

``` bash
streamlit run app.py
```
or
``` bash
fastapi dev main.py
```


------------------------------------------------------------------------

## 🧠 Model Details

-   **Final Model**: Fine-tuned **ResNet50**.
-   **Unfrozen Layers**: `layer4` and final `fc` layer.
-   **Hyperparameter Optimization**: Optuna for `learning_rate` &
    `dropout`.
-   **Performance**: Weighted F1-score = **0.97**.
-   **Other Models Tested**:
    -   Baseline CNN
    -   CNN + Regularization
    -   EfficientNet-B0

------------------------------------------------------------------------

## 🤝 Contributing

Contributions are welcome!

-   Fork the repo
-   Create a new branch (`feature/new-feature`)
-   Commit your changes
-   Push and open a Pull Request

------------------------------------------------------------------------

📜 **License**: Apache License 2.0
