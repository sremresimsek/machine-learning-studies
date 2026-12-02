# Diamond Price Prediction

**Python · scikit-learn · FastAPI · pandas**

I worked on this example while learning how to serve a trained machine learning model. The app estimates diamond prices with Support Vector Regression (SVR) using nine input features, including carat, cut, color and clarity.

The training notebook covers data filtering, categorical encoding, scaling, model training, evaluation and serialization. The FastAPI application loads the saved model, encoders and scaler, applies the same transformations to incoming data and returns a prediction through the `/predict` endpoint. A small browser interface makes it possible to try the model without writing API requests.

## Files

- `main.ipynb`: training and evaluation notebook
- `diamond_model_complete.pkl`: saved model, encoders and scaler
- `app.py`: FastAPI application
- `templates/` and `static/`: browser interface
- `requirements.txt`: application dependencies

## Run locally

```bash
cd mlops/deploy_1
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn app:main --reload
```

Open http://127.0.0.1:8000 for the interface or http://127.0.0.1:8000/docs for the API documentation.

Example request to `POST /predict`:

```json
{"carat":0.23,"cut":"Ideal","color":"E","clarity":"SI2","depth":61.5,"table":55,"x":3.95,"y":3.98,"z":2.43}
```

## Training data

To rerun the training notebook, place the original `diamonds.csv` in this directory. It is not included in the repository; see [DATA_SOURCES.md](../../DATA_SOURCES.md). The saved model is sufficient to try the existing application.

## Notes

I tested the app locally as part of my model-serving practice. It is a learning project, not a production pricing service. Unsupported categories return HTTP 422. Numeric domain validation and automated API tests are areas for further improvement.

Only load pickle files from sources you trust. The saved model may require compatible scikit-learn versions.
