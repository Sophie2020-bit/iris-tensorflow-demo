# Iris Classification with TensorFlow (3 Approaches)

This repository demonstrates iris flower classification using TensorFlow, with three progressively advanced implementations:

1) Manual training loop (forward/backprop explicitly)
2) Keras Sequential API
3) Keras Model subclassing

## Project Structure
- `src/01_load_iris_dataframe.py` : Load iris dataset and display as a DataFrame
- `src/02_iris_sequential.py` : Keras Sequential model (fast baseline)
- `src/03_iris_model_subclass.py` : Keras Model subclass (flexible/engineering style)
- `src/04_iris_manual_training.py` : Manual forward/backprop with GradientTape

## Environment Setup
Recommended: Python 3.10

```bash
pip install -r requirements.txt
