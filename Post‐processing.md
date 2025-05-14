After applying [pre-processing](Pre-processing) and [OCR](OCR), the post-processing step produces a new PDF file where all the detected text is digitally legible.

## Putting OCR text in the PDF file
When AWS Textract applies OCR to a scanned document in a PDF file, the result is not a new PDF file, but rather just a list of all words that were detected on any page, together with the exact page number and bounding box for each word.

These detected words need to be inserted into the PDF file in an invisible way (the words are already visible in the scanned image), but so that user can still search for text in the file, as well as select and/or copy-paste certain text fragments. This is achieved by using the so-called _PDF rendering mode 3_.

## Reading order
Traditional OCR solutions only detect the position of every word / text line. They do not aim to detect in which order the words should be read, e.g. if the whole page can be read from top-to-bottom en from left-to-right, or if there are more complex layouts (e.g. multi-column articles) that should be considered.

Some solutions, such as the [AWS Textract Layout feature](https://aws.amazon.com/de/blogs/machine-learning/amazon-textracts-new-layout-feature-introduces-efficiencies-in-general-purpose-and-generative-ai-document-processing-tasks/), aim to detect various document layouts and return the detected text accordingly into a sensible reading order. However, such solutions tend to be more expensive than simple OCR models and the results might still not match the expectations, especially for complex, domain-specific document layouts (e.g. geological borehole profiles).

Indeed, there is not always a single objectively _correct_ reading order for a given document. For example, some user might prefer to read a certain table row-by-row, while another user with a different perspective might be more interested in processing the data from the same table column-by-column.
