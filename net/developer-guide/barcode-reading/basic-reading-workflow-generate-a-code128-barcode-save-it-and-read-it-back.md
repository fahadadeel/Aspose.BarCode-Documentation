---
title: 'Basic Reading Workflow – Generate a Code128 barcode, save it, and read it back'
type: docs
description: >-
  The example demonstrates a complete end‑to‑end workflow for Aspose.BarCode for
  .NET: it creates a Code‑128 barcode image, saves it to disk, then loads the
  image and reads the barcode using the universal reader. The sample is useful
  for verifying that the library is correctly licensed, configured, and able to
  handle generation and recognition in a single run.
keywords:
  - Aspose.BarCode .NET
  - barcode generation
  - barcode reading
  - Code128 barcode
  - BarCodeReader
  - BarcodeGenerator
  - decode all supported types
  - end‑to‑end barcode workflow
  - .NET Core barcode example
  - image resolution and X‑dimension
ai_search_scope: barcode_dotnet_doc
ai_search_endpoint: 'https://docsearch.api.aspose.cloud/ask'
weight: 10
feedback: BARCODECOM
notoc: true
url: >-
  /net/barcode-reading/basic-reading-workflow-generate-a-code128-barcode-save-it-and-read-it-back/
gist_url: 'https://gist.github.com/fahadadeel/0d5c65a9e3f1097dc56840e61a280a6e'
gist_id: 0d5c65a9e3f1097dc56840e61a280a6e
---
The program first resolves the project root folder and creates an output directory. It then creates a `BarcodeGenerator` for the Code‑128 symbology, sets the X‑dimension to 2 px and the image resolution to 300 dpi, and saves the barcode as a PNG file. Afterwards a `BarCodeReader` is instantiated with the generated file path and `DecodeType.AllSupportedTypes`, which enables detection of any barcode type present. The reader iterates through all detected barcodes, outputting the decoded text and symbology name. All operations are wrapped in `using` statements to ensure proper disposal of resources.

## Key Features

- Setting a license programmatically (LicenseHelper)
- Generating a barcode with custom X‑dimension and resolution
- Saving a barcode image to PNG format
- Reading barcodes from an image using BarCodeReader
- Using DecodeType.AllSupportedTypes to auto‑detect any supported symbology
- Iterating through multiple detection results

[object Object],[object Object],[object Object],[object Object],[object Object],[object Object]

## Source Code

The following code sample demonstrates the implementation:

{{< gist "fahadadeel" "0d5c65a9e3f1097dc56840e61a280a6e" "BasicReadingExampleWorkFlow.cs" >}}

## How to Use This Example

1. **Copy the Code**: Use the copy button in the code block above to copy the complete example
2. **View Full Gist**: Visit the [complete example on GitHub Gist](https://gist.github.com/fahadadeel/0d5c65a9e3f1097dc56840e61a280a6e) for additional files and documentation
3. **Download**: Clone the gist directly to your machine:
   ```bash
   git clone https://gist.github.com/0d5c65a9e3f1097dc56840e61a280a6e.git
   ```
4. **Integration**: Add the code to your Aspose.BarCode for .NET project and ensure proper license setup
