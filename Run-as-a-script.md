## Installation

Python 3.12 is required.

Example using a virtual environment and `pip install`:

```
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt 
```

## Usage
The script can be executed like any normal Python script file:
```bash
python main.py
```

To run the script while additionally appending all output to a log file, you can use the following command:

```bash
python -u main.py | tee output.log 
```

## Configuration

Environment variables are read from the file `.env`.

If an environment variable `OCR_PROFILE` is specified, then environment variables are additionally read
from `.env.{OCR_PROFILE}`, with the values from this file potentially overriding the values from `.env`.

For example, run the script as `OCR_PROFILE=assets python -m main` to use the environment variables from `.env.assets`.

> The API and Script require different configurations.
> Please ensure that you are using the correct environment variables depending on what you want to execute.

When setting the environment variable `INPUT_DEBUG_PAGE` to a particular page number, the pipeline will only process 
that page, and additional create a version of the page with only the OCR layer (with visible text).

### Script Configuration

AWS credentials can be provided using
a [credentials file](https://docs.aws.amazon.com/cli/v1/userguide/cli-configure-files.html) (`~/.aws/credentials`). The
environment variable `AWS_TEXTRACT_PROFILE` in the configuration examples below refers to a profile in that file.

#### `.env.assets`

- Reads and writes asset files directly from/to S3.
- Applies OCR more defensively, only to pages without pre-existing visible digital text.
- Uses a higher confidence threshold (0.7), because for publication on assets.swissgeol.ch, we'd rather not put any OCR'
  d text in the document at all, rather than putting nonsense in the document.

```sh
AWS_TEXTRACT_PROFILE=default

INPUT_TYPE=S3
INPUT_AWS_PROFILE=s3-assets
INPUT_S3_BUCKET=swissgeol-assets-swisstopo
INPUT_S3_PREFIX=asset/asset_files/
INPUT_SKIP_EXISTING=TRUE

OUTPUT_TYPE=S3
OUTPUT_AWS_PROFILE=s3-assets
OUTPUT_S3_BUCKET=swissgeol-assets-swisstopo
OUTPUT_S3_PREFIX=asset/asset_files_new_ocr/

CONFIDENCE_THRESHOLD=0.7
CLEANUP_TMP_FILES=TRUE
```

#### `env.boreholes`

- Read and writes files from/to a local directory.
- Applies OCR more aggressively, also e.g. to images inside digitally-born PDF documents, as long as the newly detected
  text does not overlap with any pre-existing digital text.
- Uses a lower confidence threshold (0.45), as especially for extracting stratigraphy data, it is better to know all
  places where some text is located in the document, even when we are not so sure how to actually read the text.

```sh
AWS_TEXTRACT_PROFILE=default

INPUT_TYPE=path
INPUT_PATH=/home/stijn/bohrprofile-zurich/

OUTPUT_TYPE=path
OUTPUT_PATH=/home/stijn/bohrprofile-zurich/ocr/

CONFIDENCE_THRESHOLD=0.45
USE_AGGRESSIVE_STRATEGY=TRUE
```
