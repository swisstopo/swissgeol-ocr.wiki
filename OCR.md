For OCR (optical character recognition), this pipeline relies on the [AWS Textract](https://aws.amazon.com/en/textract/) cloud service.

The reasons for choosing AWS are as follows:
- The swissgeol.ch applications and PDF files are hosted on AWS already. We already have data protection and security concepts in place for processing geological documents on AWS.
- On our documents, AWS Textract produced OCR results of significantly higher quality compared to open source alternatives such as [Tesseract](https://github.com/tesseract-ocr/tesseract)/[OCRmyPDF](https://github.com/ocrmypdf/OCRmyPDF).
- Reasonable throughput and low [pricing](https://aws.amazon.com/en/textract/pricing/) (0.0015 USD per page currently)

In principle, it should be possible to substitute AWS Textract with another OCR model (either cloud-based or local). However, this is currently not yet configurable, as the use of AWS Textract is hard-coded into this pipeline. Moreover, other OCR models will have different strengths, weaknesses and limitations. Consequently, significant changes to the [pre-](Pre‐processing) and [post-processing](Post‐processing) steps will most likely be required to achieve optimal results.