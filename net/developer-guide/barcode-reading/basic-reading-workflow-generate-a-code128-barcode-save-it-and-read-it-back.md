---
title: 'Basic Reading Workflow – Generate a Code128 barcode, save it, and read it back'
type: docs
description: >-
  This example shows how to programmatically generate a Code‑128 barcode image,
  store it on disk, and then read the same image using the Aspose.BarCode for
  .NET barcode reader. It demonstrates a complete end‑to‑end workflow useful for
  unit‑tests, sample data creation, or simple automation scenarios.
keywords:
  - Aspose.BarCode .NET
  - barcode generation
  - barcode reading
  - Code128 barcode
  - BarCodeReader
  - BarcodeGenerator
  - PNG barcode image
  - DecodeType.AllSupportedTypes
  - end‑to‑end barcode workflow
  - .NET Core barcode example
ai_search_scope: barcode_dotnet_doc
ai_search_endpoint: 'https://docsearch.api.aspose.cloud/ask'
weight: 10
feedback: BARCODECOM
notoc: true
url: >-
  /net/barcode-reading/basic-reading-workflow-generate-a-code128-barcode-save-it-and-read-it-back/
---
The program first sets the Aspose license, then builds absolute paths for the output folder. It creates a Code‑128 barcode containing the text "Workflow Test 123" with a 2‑pixel X‑Dimension and 300 dpi resolution, saving it as a PNG file. Afterwards a BarCodeReader is instantiated for the saved image with DecodeType.AllSupportedTypes, which scans the image and returns all detected barcodes. Each result’s text and symbology name are printed to the console.

## Key Features

- License activation via LicenseHelper
- Barcode generation with custom X‑Dimension and resolution
- Saving barcode image to PNG format
- Reading barcodes from an image file using BarCodeReader
- Decoding all supported barcode symbologies with DecodeType.AllSupportedTypes
- Iterating over multiple detection results

[object Object],[object Object],[object Object],[object Object],[object Object]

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

Console.WriteLine($"✅ Workflow test completed successfully... final");
    }
{{< /highlight >}}
