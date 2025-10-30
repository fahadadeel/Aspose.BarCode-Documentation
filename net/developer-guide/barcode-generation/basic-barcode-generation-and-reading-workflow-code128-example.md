---
title: Basic Barcode Generation and Reading Workflow (Code128) Example
type: docs
description: >-
  Demonstrates a complete end‑to‑end workflow that generates a Code‑128 barcode
  image, saves it to disk, and then reads the barcode back using the
  Aspose.BarCode for .NET library.
keywords:
  - Aspose.BarCode .NET
  - Code128 generation
  - barcode reading workflow
  - BarCodeGenerator
  - BarCodeReader
  - XDimension
  - high resolution barcode
  - decode all supported types
  - C# barcode example
ai_search_scope: barcode_dotnet_doc
ai_search_endpoint: 'https://docsearch.api.aspose.cloud/ask'
weight: 10
feedback: BARCODECOM
notoc: true
url: >-
  /net/barcode-generation/basic-barcode-generation-and-reading-workflow-code128-example/
---
The example first configures the Aspose license, then builds absolute paths for output directories. It creates a Code‑128 barcode containing the text "Workflow Test 123" with a 2‑pixel X‑Dimension and 300 dpi resolution, saving it as a PNG file. Afterwards, a BarCodeReader is instantiated for the generated image using DecodeType.AllSupportedTypes, and each detected barcode is printed to the console, showing both the decoded text and the barcode symbology.

## Key Features
- Setting a license programmatically (LicenseHelper)
- Generating a barcode with custom X‑Dimension and resolution
- Saving the barcode to PNG format
- Reading barcodes from an image file using BarCodeReader
- Decoding all supported barcode types with DecodeType.AllSupportedTypes
- Iterating through multiple detection results

[object Object],[object Object],[object Object],[object Object],[object Object],[object Object],[object Object]

## Source Code

The following code sample demonstrates the implementation:

{{< highlight csharp>}}
    {
LicenseHelper.SetLicense();

var baseDir = Path.GetFullPath(Path.Combine(AppContext.BaseDirectory, "..", "..", ".."));
var outputDir = Path.Combine(baseDir, "data", "outputs");
Directory.CreateDirectory(outputDir);

Console.WriteLine($"🔄 Workflow Test - Reading barcodes: {outputBaseName}");

// Generate a test barcode first
var testBarcodeFile = Path.Combine(outputDir, $"{outputBaseName}_test_barcode.png");
    Aspose.BarCode.Generation.EncodeTypes.Code128, "Workflow Test 123"))
{
    generator.Parameters.Barcode.XDimension.Pixels = 2;
    generator.Parameters.Resolution = 300;
    generator.Save(testBarcodeFile, Aspose.BarCode.Generation.BarCodeImageFormat.Png);
}

Console.WriteLine($"📄 Generated test barcode: {Path.GetFileName(testBarcodeFile)}");

// Read the generated barcode
foreach (var result in reader.ReadBarCodes())
{
    Console.WriteLine($"✅ Found barcode: {result.CodeText} ({result.CodeTypeName})");
}

Console.WriteLine($"✅ Workflow test completed successfully");
    }
{{< /highlight >}}
