# AWS SageMaker XGBoost Example

This repository contains a Jupyter Notebook (`AWS_Sagemaker.ipynb`) that demonstrates a complete machine learning workflow using AWS SageMaker and the XGBoost algorithm. The notebook guides you through the process of preparing data, training a model, deploying it as an endpoint, making predictions, evaluating results, and cleaning up resources.

## Workflow Overview

1. **AWS and SageMaker Setup**
	- Initializes SageMaker and AWS resources.
	- Sets up an S3 bucket for storing data and model artifacts.

2. **Data Preparation**
	- Downloads a bank marketing dataset.
	- Loads the data into a Pandas DataFrame.
	- Splits the data into training and test sets.

3. **Data Upload to S3**
	- Saves the train and test data as CSV files.
	- Uploads the files to the specified S3 bucket for SageMaker access.

4. **Model Configuration**
	- Retrieves the XGBoost container image for SageMaker.
	- Sets model hyperparameters.
	- Configures the SageMaker Estimator with resource and training settings.

5. **Model Training**
	- Trains the XGBoost model using the training and validation data from S3.

6. **Model Deployment**
	- Deploys the trained model as a real-time SageMaker endpoint.

7. **Prediction and Evaluation**
	- Makes predictions on the test data using the deployed endpoint.
	- Evaluates the model's performance using a confusion matrix and classification rate.

8. **Cleanup**
	- Deletes the SageMaker endpoint and cleans up S3 resources to avoid unnecessary charges.

## Requirements

- AWS account with SageMaker and S3 permissions
- IAM role with appropriate permissions for SageMaker and S3
- Python 3.x
- Required Python packages: `boto3`, `sagemaker`, `pandas`, `numpy`, `urllib`

## Usage

1. **Update the S3 Bucket Name**
	- In the notebook, set `bucket_name` to a unique S3 bucket name in your AWS account.

2. **Run the Notebook**
	- Execute each cell in order to:
		- Set up AWS resources
		- Prepare and upload data
		- Train and deploy the model
		- Make predictions and evaluate results
		- Clean up resources

3. **Cleanup**
	- Ensure the final cells are run to delete the endpoint and S3 data to avoid ongoing AWS charges.

## Notes

- The notebook uses the XGBoost built-in algorithm provided by SageMaker.
- Make sure your AWS credentials and region are properly configured.
- The example uses the `bank_clean.csv` dataset for binary classification.

## License

This project is for educational purposes. Please review AWS service costs before running the notebook in your own AWS account.
# AWS-Sagemaker