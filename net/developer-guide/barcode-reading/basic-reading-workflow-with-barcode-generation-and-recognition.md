---
title: Basic Reading Workflow with Barcode Generation and Recognition
type: docs
description: >-
  This example shows how to generate a Code‑128 barcode image, save it to disk,
  and then read the same image using Aspose.BarCode for .NET. It demonstrates a
  complete end‑to‑end workflow: licensing, file handling, barcode generation,
  image saving, and barcode recognition with DecodeType.AllSupportedTypes.
keywords:
  - Aspose.BarCode for .NET
  - C# barcode generation
  - C# barcode reading
  - Code128 barcode example
  - BarCodeGenerator
  - BarCodeReader
  - DecodeType.AllSupportedTypes
  - barcode workflow
  - generate and read barcode
  - barcode image PNG
ai_search_scope: barcode_dotnet_doc
ai_search_endpoint: 'https://docsearch.api.aspose.cloud/ask'
weight: 10
feedback: BARCODECOM
notoc: true
url: >-
  /net/barcode-reading/basic-reading-workflow-with-barcode-generation-and-recognition/
---
The program first applies the Aspose license, then builds absolute paths for the output folder. It creates a Code‑128 barcode containing the text "Workflow Test 123" with a 2‑pixel X‑dimension and 300 dpi resolution, saving it as a PNG file. Afterwards, a BarCodeReader is instantiated for the generated image, configured to decode every supported symbology. The reader scans the image, returns a collection of BarCodeResult objects, and the example prints each decoded value and its type to the console.

## Key Features

- Setting Aspose.BarCode license programmatically
- Generating a barcode with BarcodeGenerator
- Customizing barcode dimensions (XDimension) and image resolution
- Saving barcode to PNG format
- Reading barcodes from an image using BarCodeReader
- Decoding all supported barcode symbologies via DecodeType.AllSupportedTypes
- Iterating through multiple recognition results

1. **License Setup** – `LicenseHelper.SetLicense();` loads the Aspose license so that the library runs without evaluation restrictions.,2. **Path Preparation** – Determines the project base directory, creates an `outputs` folder, and builds the full path for the test barcode image (`outputBaseName_test_barcode.png`).,3. **Barcode Generation** –
   ```csharp
   using (var generator = new BarcodeGenerator(EncodeTypes.Code128, "Workflow Test 123"))
   ```
   * Sets `XDimension.Pixels = 2` to control the narrow bar width.
   * Sets `Resolution = 300` DPI for high‑quality output.
   * Saves the image as PNG with `generator.Save(testBarcodeFile, BarCodeImageFormat.Png);`.,4. **Console Output** – Prints messages indicating the generation step and the file name of the created barcode.,5. **Barcode Reading** –
   ```csharp
   using var reader = new BarCodeReader(testBarcodeFile, DecodeType.AllSupportedTypes);
   ```
   * The reader is configured to attempt decoding every barcode type supported by Aspose.
   * `reader.ReadBarCodes()` returns an enumerable of `BarCodeResult` objects.
   * For each result, the code prints the decoded text and the human‑readable barcode type (`result.CodeText` and `result.CodeTypeName`).,6. **Completion Message** – Signals successful execution of the workflow.,7. **Resource Management** – `using` statements ensure that both the `BarcodeGenerator` and `BarCodeReader` are disposed properly, releasing file handles and unmanaged resources.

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

Console.WriteLine($"✅ Workflow test completed successfully....");
    }
{{< /highlight >}}
