## Installation

Python 3.12 is required.

Example using a virtual environment and `pip install`:

```
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt 
```

## Usage
The API is built on [FastAPI](https://fastapi.tiangolo.com/) and can be run by its CLI:
```bash
fastapi run api.py
```

## Configuration

```sh
# The directory at which temporary files are to be stored.
TMP_PATH=tmp/

# The local AWS profile that will be used to access Textract.
#
# If left empty, the credentials will be read from the environment.
# This allows the use of service accounts when deploying to K8s.
AWS_PROFILE=swisstopo-ngm

# Alternatives to `AWS_PROFILE` to allow you to specify the access keys directly.
# AWS_ACCESS_KEY=
# AWS_SECRET_ACCESS_KEY=

# During local development, an S3-compatible service like MinIO (https://min.io/) can be used.
# In this case, the endpoint will look like `http://minio:9000`.
S3_INPUT_ENDPOINT=https://s3.eu-central-1.amazonaws.com
S3_INPUT_BUCKET=swissgeol-assets-swisstopo
S3_INPUT_FOLDER=asset_files/

S3_OUTPUT_ENDPOINT=https://s3.eu-central-1.amazonaws.com
S3_OUTPUT_BUCKET=swissgeol-assets-swisstopo
S3_OUTPUT_FOLDER=new_ocr_output/

CONFIDENCE_THRESHOLD=0.7
```

