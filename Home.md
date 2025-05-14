This [swissgeol-ocr](https://github.com/swisstopo/swissgeol-ocr/) repository contains code that is maintained and used by the Swiss [Federal Office of Topography swisstopo](https://www.swisstopo.admin.ch/) for digitising geological documents for internal use as well as for publication on the [swissgeol.ch](https://www.swissgeol.ch/) platform, in particular to the applications [assets.swissgeol.ch](https://assets.swissgeol.ch/) ([GitHub Repo](https://github.com/swisstopo/swissgeol-assets-suite)) and [boreholes.swissgeol.ch](https://boreholes.swissgeol.ch/) ([GitHub Repo](https://github.com/swisstopo/swissgeol-boreholes-suite)).

PDF documents are processed in three steps:
1. [Pre‐processing](Pre‐processing)
2. [OCR](OCR) (optical character recognition), using the AWS Textract cloud service.
3. [Post‐processing](Post‐processing)

The OCR pipeline can be:
- [ran as a local script](Run-as-a-script)
  - PDF files can be processed from a local directory or from an S3 bucket
  - likewise, the output PDF files can be written to either a local directory or an S3 bucket
- [deployed as an API](API)
  - in this case only reading from and writing to S3 is supported
