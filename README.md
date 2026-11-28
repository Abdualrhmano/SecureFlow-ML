# Secure AI MLOps Pipeline — Diabetes Data Experiment

A Python/PySpark experiment that demonstrates a simple data-ingestion, cleanup, model-training, and MLflow logging sequence over a diabetes-style tabular dataset.

## Pipeline stages

`GuardAI_Core.py` defines `DiabetesMLPipeline`:

1. Creates or reuses a Spark session.
2. Reads a Delta-format dataset from a caller-provided path.
3. Hashes the `Patient_ID` field when present.
4. Applies a basic character-removal transformation to string columns.
5. Casts selected fields, fills nulls, and removes duplicate rows.
6. Converts the selected feature columns to Pandas and trains a scikit-learn `DecisionTreeRegressor`.
7. Logs the model and schema signature to MLflow.

## Environment

The project requires a compatible Java/Spark environment, PySpark with Delta support, Pandas, scikit-learn, and MLflow. Install the Python dependencies in an isolated environment and configure the Delta input path and MLflow tracking server for your environment.

The script's example configuration uses placeholder table paths and model settings. Update those settings to match a properly permissioned dataset before running it.

## Important data and model caveats

- Hashing identifiers is pseudonymization, not anonymization; re-identification may remain possible.
- Removing a few characters from strings is not a complete defense against injection or malformed data.
- The current feature/target names and data types are dataset-specific.
- The code converts Spark data to Pandas, so memory requirements may grow quickly with dataset size.
- A decision-tree regressor and a training run do not establish clinical validity. This repository is not a medical device or a clinical decision-support product.

Use only datasets for which you have permission and a suitable data-use basis. Do not commit patient information or credentials. Validate the pipeline with synthetic or properly governed data before considering any wider use.

## Project status

This is a prototype pipeline example. Automated tests, formal privacy controls, dataset validation, robust evaluation, model governance, and deployment automation have not been verified.

## License

No license file is currently present.