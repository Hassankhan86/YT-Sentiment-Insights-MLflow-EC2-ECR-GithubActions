conda create -n youtube python=3.11 -y

conda activate youtube

pip install -r requirements.txt


## DVC

dvc init

dvc repro

dvc dag



## AWS

aws configure



### Json data demo in postman

http://localhost:5000/predict

```python
{
    "comments": ["This video is awsome! I loved a lot", "Very bad explanation. poor video"]
}
```



chrome://extensions


## How to get youtube api key from GCP

https://www.youtube.com/watch?v=i_FdiQMwKiw



## All required commands to install MLflow on EC2:

# MLflow-Basic-Demo



## For Dagshub:

MLFLOW_TRACKING_URI=https://dagshub.com/hassan/MLflow-Basic-Demo.mlflow \
MLFLOW_TRACKING_USERNAME=hassan \
MLFLOW_TRACKING_PASSWORD=6824692c47a369aa6f9eac5b10041d5c8edbcef0 \
python script.py



```bash

export MLFLOW_TRACKING_URI=https://dagshub.com/hassan/MLflow-Basic-Demo.mlflow

export MLFLOW_TRACKING_USERNAME=hassan 

export MLFLOW_TRACKING_PASSWORD=6824692c47a369aa6f9eac5b10041d5c8edbcef0


```


# MLflow on AWS

## MLflow on AWS Setup:

1. Login to AWS console.
2. Create IAM user with AdministratorAccess
3. Export the credentials in your AWS CLI by running "aws configure"
4. Create a s3 bucket
5. Create EC2 machine (Ubuntu) & add Security groups 5000 port

Run the following command on EC2 machine
```bash
sudo apt update

sudo apt install python3-pip

sudo apt install pipenv

sudo apt install virtualenv

mkdir mlflow

cd mlflow

pipenv install mlflow

pipenv install awscli

pipenv install boto3

pipenv shell


## Then set aws credentials
aws configure


#Finally 
mlflow server -h 0.0.0.0 --default-artifact-root s3://mlflow-tracking-buc25 --allowed-hosts *

#open Public IPv4 DNS to the port 5000


#set uri in your local terminal and in your code 
export MLFLOW_TRACKING_URI=http://ec2-54-147-36-34.compute-1.amazonaws.com:5000/
```


---
## Project Demo

https://github.com/Hassankhan86/YT-Sentiment-Insights-MLflow-EC2-ECR-GithubActions/raw/refs/heads/master/assets/video.mp4
[▶ Watch Project Demo](https://github.com/user-attachments/assets/video.mp4)

<video src="assets/video.mp4" controls width="100%">
</video>



<!-- <video controls src="video.mp4" title="Title"></video> -->
<!-- [Watch Project Demo](assets/video.mp4) -->

