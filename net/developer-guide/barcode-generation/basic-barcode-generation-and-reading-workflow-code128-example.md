---
title: Basic Barcode Generation and Reading Workflow (Code128) Example
type: docs
description: >-
  Demonstrates a complete end‑to‑end workflow where a Code‑128 barcode is
  generated, saved as a PNG image, and then read back using the Aspose.BarCode
  for .NET library. The example shows how to configure barcode parameters,
  handle file paths, and iterate through detection results.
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
  - end‑to‑end barcode workflow
ai_search_scope: barcode_dotnet_doc
ai_search_endpoint: 'https://docsearch.api.aspose.cloud/ask'
weight: 10
feedback: BARCODECOM
notoc: true
url: >-
  /net/barcode-generation/basic-barcode-generation-and-reading-workflow-code128-example/
---
The program first sets the Aspose license, then builds absolute paths for the project base and output directories. It creates the output folder, generates a Code‑128 barcode with a custom X‑Dimension of 2 pixels and a 300 dpi resolution, and saves it as a PNG file. Afterwards, a BarCodeReader is instantiated for the generated image with the DecodeType set to AllSupportedTypes, allowing detection of any barcode present. The reader iterates through all detected barcodes, outputting the decoded text and type to the console.

## Key Features

- License activation via LicenseHelper
- Dynamic resolution of project base directory
- Creation of output folder if it does not exist
- Barcode generation with custom X‑Dimension and resolution settings
- Saving barcode to PNG format
- Reading barcodes from an image using BarCodeReader
- Decoding all supported barcode types (DecodeType.AllSupportedTypes)
- Iterating over multiple detection results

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

Console.WriteLine($"✅ Workflow test completed successfully..");
    }
{{< /highlight >}}
