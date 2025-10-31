---
title: 'Basic Reading Workflow: Generate and Read a Code128 Barcode'
type: docs
description: >-
  This example shows an end‑to‑end workflow for Aspose.BarCode for .NET: it sets
  the license, creates a Code128 barcode image, saves it as PNG, and then reads
  the barcode back using the BarCodeReader with all supported decode types. The
  console output confirms successful generation and detection.
keywords:
  - Aspose.BarCode .NET generate barcode
  - Aspose.BarCode .NET read barcode
  - Code128 barcode generation
  - barcode reading example
  - BarCodeReader AllSupportedTypes
  - BarcodeGenerator XDimension
  - save barcode as PNG
  - end‑to‑end barcode workflow
ai_search_scope: barcode_dotnet_doc
ai_search_endpoint: 'https://docsearch.api.aspose.cloud/ask'
weight: 10
feedback: BARCODECOM
notoc: true
url: >-
  /net/barcode-reading/basic-reading-workflow-generate-and-read-a-code128-barcode/
gist_url: 'https://gist.github.com/fahadadeel/3f49b14c776353e0c31a718746ff1d0f'
gist_id: 3f49b14c776353e0c31a718746ff1d0f
---
The program determines the project base directory, creates an output folder, and generates a Code128 barcode image ("Workflow Test 123") with a 2‑pixel X‑dimension and 300 dpi resolution. The image is saved as PNG. Afterwards, a BarCodeReader is instantiated for the saved file with DecodeType.AllSupportedTypes, which scans the image for any barcode. Each detected barcode's text and type are printed to the console. The example demonstrates both generation and reading capabilities in a single workflow.

## Key Features

- LicenseHelper.SetLicense – applying a commercial license programmatically
- BarcodeGenerator – creating a barcode image on the fly
- Custom X‑Dimension and image resolution settings
- Saving barcode to PNG format
- BarCodeReader – reading barcodes from an image file
- DecodeType.AllSupportedTypes – automatic detection of any supported symbology
- Iterating over ReadBarCodes() results to obtain CodeText and CodeTypeName

1. **License initialization** – `LicenseHelper.SetLicense();` loads the Aspose.BarCode license to avoid evaluation limitations.,2. **Path preparation** – Computes the base directory of the project, builds an `outputs` folder under `data`, and ensures the folder exists.,3. **Console header** – Writes a descriptive message indicating the start of the workflow.,4. **Barcode generation** –
   • Creates a `BarcodeGenerator` for `EncodeTypes.Code128` with the text "Workflow Test 123".
   • Sets `XDimension.Pixels = 2` to control bar width.
   • Sets `Resolution = 300` DPI for high‑quality output.
   • Saves the image as PNG to `testBarcodeFile`.
   The `using` block disposes the generator after saving.,5. **Generation confirmation** – Prints the generated file name to the console.,6. **Barcode reading** –
   • Instantiates `BarCodeReader` with the generated PNG file and `DecodeType.AllSupportedTypes` to enable detection of any barcode type present.
   • Calls `ReadBarCodes()` which returns an enumerable of `BarCodeResult` objects.
   • Iterates through each result, outputting the decoded `CodeText` and the human‑readable `CodeTypeName`.,7. **Completion message** – Signals successful execution of the workflow.,8. **Resource cleanup** – Both `BarcodeGenerator` and `BarCodeReader` are wrapped in `using` statements, guaranteeing proper disposal of unmanaged resources.

## Source Code

The following code sample demonstrates the implementation:

{{< gist "fahadadeel" "3f49b14c776353e0c31a718746ff1d0f" "BasicReadingExampleWorkFlow.cs" >}}

## How to Use This Example

1. **Copy the Code**: Use the copy button in the code block above to copy the complete example
2. **View Full Gist**: Visit the [complete example on GitHub Gist](https://gist.github.com/fahadadeel/3f49b14c776353e0c31a718746ff1d0f) for additional files and documentation
3. **Download**: Clone the gist directly to your machine:
   ```bash
   git clone https://gist.github.com/3f49b14c776353e0c31a718746ff1d0f.git
   ```
4. **Integration**: Add the code to your Aspose.BarCode for .NET project and ensure proper license setup
