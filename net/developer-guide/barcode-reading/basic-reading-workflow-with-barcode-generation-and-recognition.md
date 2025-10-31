---
title: Basic Reading Workflow with Barcode Generation and Recognition
type: docs
description: >-
  This example shows how to programmatically generate a Code128 barcode image,
  save it as PNG, and then read the same image using Aspose.BarCode for .NET. It
  demonstrates a complete end‑to‑end workflow that includes license activation,
  file handling, barcode generation settings, and barcode recognition with all
  supported decode types.
keywords:
  - Aspose.BarCode for .NET
  - barcode generation
  - barcode reading
  - Code128 barcode
  - BarCodeGenerator
  - BarCodeReader
  - DecodeType.AllSupportedTypes
  - PNG barcode image
  - XDimension
  - resolution settings
  - example workflow
ai_search_scope: barcode_dotnet_doc
ai_search_endpoint: 'https://docsearch.api.aspose.cloud/ask'
weight: 10
feedback: BARCODECOM
notoc: true
url: >-
  /net/barcode-reading/basic-reading-workflow-with-barcode-generation-and-recognition/
gist_url: 'https://gist.github.com/fahadadeel/95ffc30bff800be65626ad3a21be66ad'
gist_id: 95ffc30bff800be65626ad3a21be66ad
---
The program first sets the Aspose license, then builds absolute paths for the data folder and an output sub‑folder. It creates a Code128 barcode with the text "Workflow Test 123", configures the X‑Dimension to 2 pixels and the image resolution to 300 dpi, and saves the image as a PNG file. Afterwards, a BarCodeReader is instantiated for the generated file with the decode mode set to all supported types. The reader scans the image, returns a collection of BarCodeResult objects, and the example prints each detected barcode’s text and type to the console.

## Key Features

- License activation via LicenseHelper
- Dynamic creation of output directories
- Barcode generation using BarcodeGenerator
- Custom X‑Dimension (pixel width of bars) and image resolution settings
- Saving generated barcode to PNG format
- Barcode recognition using BarCodeReader with DecodeType.AllSupportedTypes
- Iterating over multiple recognition results
- Console logging of workflow steps and results

[object Object],[object Object],[object Object],[object Object],[object Object],[object Object]

## Source Code

The following code sample demonstrates the implementation:

{{< gist "fahadadeel" "95ffc30bff800be65626ad3a21be66ad" "BasicReadingExampleWorkFlow.cs" >}}

## How to Use This Example

1. **Copy the Code**: Use the copy button in the code block above to copy the complete example
2. **View Full Gist**: Visit the [complete example on GitHub Gist](https://gist.github.com/fahadadeel/95ffc30bff800be65626ad3a21be66ad) for additional files and documentation
3. **Download**: Clone the gist directly to your machine:
   ```bash
   git clone https://gist.github.com/95ffc30bff800be65626ad3a21be66ad.git
   ```
4. **Integration**: Add the code to your Aspose.BarCode for .NET project and ensure proper license setup
