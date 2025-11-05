---
title: Barcode Workflow Example
type: docs
description: >-
  Demonstrates a complete workflow that generates a Code128 barcode, saves it as
  a PNG image, and then reads the barcode back using Aspose.BarCode for .NET.
keywords:
  - barcode
  - Code128
  - generation
  - reading
  - Aspose.BarCode
  - .NET
  - workflow
  - example
ai_search_scope: barcode_dotnet_doc
ai_search_endpoint: 'https://docsearch.api.aspose.cloud/ask'
weight: 10
feedback: BARCODECOM
notoc: true
url: /net/barcode-reading/barcode-workflow-example/
gist_url: 'https://gist.github.com/fahadadeel/f8cd78984f6fc4a7493c847412ac7a16'
gist_id: f8cd78984f6fc4a7493c847412ac7a16
---
The example first sets the Aspose license, then creates a temporary output directory. It generates a Code128 barcode with the text "Workflow Test 123", configures the X‑dimension to 2 pixels and the image resolution to 300 dpi, and saves the image as PNG. Afterwards, a `BarCodeReader` is instantiated with `DecodeType.AllSupportedTypes` to read any barcode present in the saved image. The reader iterates through all detected barcodes, outputting the decoded text and type to the console.

## Key Features

- License initialization
- Barcode generation
- Custom X‑dimension and resolution settings
- Saving barcode to PNG file
- Reading barcodes from file
- Decoding all supported types
- Iterating over detection results
- Console logging of progress

1. **License Setup** – `LicenseHelper.SetLicense();` ensures the Aspose library runs in licensed mode.
2. **Path Preparation** – Determines the project base directory, creates an `outputs` folder, and builds the full path for the test barcode image.
3. **Barcode Generation** – Uses `BarcodeGenerator` with `EncodeTypes.Code128` and the sample text. Sets `XDimension.Pixels = 2` and `Resolution = 300` to control size and quality, then saves the image as PNG.
4. **Logging Generation** – Writes a console message confirming the barcode file creation.
5. **Barcode Reading** – Instantiates `BarCodeReader` for the generated PNG, requesting all supported decode types.
6. **Result Iteration** – Loops through `reader.ReadBarCodes()`; for each `result`, prints the decoded `CodeText` and `CodeTypeName`.
7. **Completion Message** – Outputs a final console line indicating successful workflow execution.

## Source Code

The following code sample demonstrates the implementation:

{{< gist "fahadadeel" "f8cd78984f6fc4a7493c847412ac7a16" "BasicReadingExampleWorkFlow.cs" >}}

## How to Use This Example

1. **Copy the Code**: Use the copy button in the code block above to copy the complete example
2. **View Full Gist**: Visit the [complete example on GitHub Gist](https://gist.github.com/fahadadeel/f8cd78984f6fc4a7493c847412ac7a16) for additional files and documentation
3. **Download**: Clone the gist directly to your machine:
   ```bash
   git clone https://gist.github.com/f8cd78984f6fc4a7493c847412ac7a16.git
   ```
4. **Integration**: Add the code to your Aspose.BarCode for .NET project and ensure proper license setup
