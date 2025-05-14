Before sending a file to AWS Textract to apply OCR, several pre-processing steps are executed, with the following goals:
- Fixing certain issues that commonly occur in our PDF files (especially those that were scanned from paper documents or microfiches), such as:
  - incorrectly defined page dimensions,
  - images with an excessively high resolution or with insufficient compression, causing unnecessarily large file sizes.
- Optimizing each page for better OCR results from AWS Textract, taking into account the strengths and limitations of that OCR service.

In particular, the following pre-processing steps are applied:
- If necessary, PDF pages rescaled, and images are cropped and/or converted from JPX to JPG.
- PDF pages that are already "digitally born" are detected, and can be skipped when applying OCR.
- When a scanned PDF page already contains digital text from an older OCR run, this text can be removed, and the OCR can be re-applied.
- Pages with large dimensions are cut into smaller sections, that are sent separately to the AWS Textract service in multiple requests. Indeed, AWS Textract has certain [limits on file size and page dimensions](https://docs.aws.amazon.com/textract/latest/dg/limits-document.html), and even within those limits, the quality of the results tends to be better when the input dimensions are smaller.