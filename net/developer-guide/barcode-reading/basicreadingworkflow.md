---
title: BasicReadingWorkFlow
type: docs
description: Demonstrates reading functionality in Aspose.BarCode for .NET
keywords: 'Aspose.BarCode, .NET, Reading, Barcode, C#'
ai_search_scope: barcode_dotnet_doc
ai_search_endpoint: 'https://docsearch.api.aspose.cloud/ask'
weight: 10
feedback: BARCODECOM
notoc: true
url: /net/barcode-reading/basicreadingworkflow/
---
This example shows how to use Aspose.BarCode for .NET for reading

## Key Features

- Barcode Generation
- File Output
- Custom Parameters

The example demonstrates basic usage patterns of the Aspose.BarCode library.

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

Console.WriteLine($"✅ Workflow test completed successfully.....");
    }
{{< /highlight >}}
