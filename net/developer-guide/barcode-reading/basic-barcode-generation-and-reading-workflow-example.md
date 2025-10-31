---
title: Basic Barcode Generation and Reading Workflow Example
type: docs
description: >-
  Shows how to generate a Code128 barcode, save it as a PNG image, and then read
  the same barcode using BarCodeReader with all supported decode types.
keywords:
  - Aspose.BarCode
  - C#
  - .NET
  - barcode generation
  - barcode reading
  - Code128
  - BarCodeReader
  - DecodeType.AllSupportedTypes
  - example workflow
ai_search_scope: barcode_dotnet_doc
ai_search_endpoint: 'https://docsearch.api.aspose.cloud/ask'
weight: 10
feedback: BARCODECOM
notoc: true
url: /net/barcode-reading/basic-barcode-generation-and-reading-workflow-example/
gist_url: 'https://gist.github.com/fahadadeel/626a711e314057c6f6327bad467ce679'
gist_id: 626a711e314057c6f6327bad467ce679
---
The example first sets the Aspose.BarCode license, then constructs absolute paths for input/output folders. It creates a Code128 barcode with the text "Workflow Test 123", configures the X‑dimension to 2 pixels and the image resolution to 300 dpi, and saves the image as PNG. Afterwards, a BarCodeReader is instantiated for the saved file using DecodeType.AllSupportedTypes, and all detected barcodes are enumerated and printed to the console.

## Key Features

- License initialization
- Dynamic directory resolution
- Barcode generation (Code128)
- Custom X‑dimension and image resolution settings
- Saving barcode to PNG format
- Reading barcode with BarCodeReader
- Decoding all supported barcode types
- Iterating over detection results

1. **LicenseHelper.SetLicense()** – Activates the Aspose.BarCode license so that the library works without evaluation restrictions.\n\n2. **Path resolution** – Calculates the project root (`baseDir`) and creates an `outputs` folder where the generated image will be stored.\n\n3. **Barcode generation** – Creates a `BarcodeGenerator` for `EncodeTypes.Code128` with the data "Workflow Test 123".\n   - `XDimension.Pixels = 2` sets the narrow bar width.\n   - `Resolution = 300` defines the DPI of the output image.\n   - `Save(..., BarCodeImageFormat.Png)` writes the barcode to a PNG file.\n\n4. **Reading the barcode** – Instantiates `BarCodeReader` with the generated PNG file and `DecodeType.AllSupportedTypes` to enable detection of any barcode format present.\n   - `reader.ReadBarCodes()` returns an enumerable of `BarCodeResult` objects.\n   - The loop prints each detected barcode's text (`CodeText`) and type name (`CodeTypeName`).\n\n5. **Console output** – Provides status messages for each step, confirming successful generation, detection, and completion of the workflow.

## Source Code

The following code sample demonstrates the implementation:

{{< gist "fahadadeel" "626a711e314057c6f6327bad467ce679" "BasicReadingExampleWorkFlow.cs" >}}

## How to Use This Example

1. **Copy the Code**: Use the copy button in the code block above to copy the complete example
2. **View Full Gist**: Visit the [complete example on GitHub Gist](https://gist.github.com/fahadadeel/626a711e314057c6f6327bad467ce679) for additional files and documentation
3. **Download**: Clone the gist directly to your machine:
   ```bash
   git clone https://gist.github.com/626a711e314057c6f6327bad467ce679.git
   ```
4. **Integration**: Add the code to your Aspose.BarCode for .NET project and ensure proper license setup
