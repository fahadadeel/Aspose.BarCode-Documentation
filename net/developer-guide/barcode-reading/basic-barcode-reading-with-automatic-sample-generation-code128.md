---
title: Basic Barcode Reading with Automatic Sample Generation (Code128)
type: docs
description: >-
  Demonstrates how to read barcodes from an image using Aspose.BarCode for .NET.
  If the sample image is missing, the example creates a Code‑128 barcode
  on‑the‑fly, saves it, and then reads it back with the BarCodeReader using the
  "AllSupportedTypes" decode mode.
keywords:
  - Aspose.BarCode for .NET
  - barcode reading example
  - BarCodeReader
  - Code128 generation
  - decode all supported types
  - .NET console barcode sample
  - automatic barcode generation
  - read multiple barcodes
  - barcode detection tutorial
ai_search_scope: barcode_dotnet_doc
ai_search_endpoint: 'https://docsearch.api.aspose.cloud/ask'
weight: 10
feedback: BARCODECOM
notoc: true
url: >-
  /net/barcode-reading/basic-barcode-reading-with-automatic-sample-generation-code128/
---
The program first applies the Aspose license, then builds an absolute path to a sample PNG file. If the file does not exist, it creates a Code‑128 barcode with the text "Workflow Test 123" using the BarcodeGenerator class and saves it as PNG. Afterwards, a BarCodeReader is instantiated with the sample file and the DecodeType.AllSupportedTypes flag, which enables detection of any barcode format present in the image. The reader iterates over all detected barcodes, outputting each barcode's decoded text and its type name to the console.

## Key Features
- Setting the Aspose.BarCode license programmatically
- Resolving file paths relative to the application base directory
- Generating a barcode image on demand when the sample file is absent
- Saving the generated barcode in PNG format
- Using BarCodeReader with DecodeType.AllSupportedTypes to detect any barcode type
- Iterating through multiple detection results
- Displaying barcode text and type in the console

1. **LicenseHelper.SetLicense();** – Loads the Aspose.BarCode license to remove evaluation restrictions.,2. **Path resolution** – Constructs `baseDir` by moving three directories up from the executable location and builds `sampleFile` pointing to `data/inputs/test-barcode.png`.,3. **File existence check** – If `test-barcode.png` is missing, the code enters the block that generates a barcode:,   - `new Aspose.BarCode.Generation.BarcodeGenerator(EncodeTypes.Code128, "Workflow Test 123")` creates a generator for a Code‑128 barcode with the specified text.,   - `generator.Save(sampleFile, BarCodeImageFormat.Png);` writes the barcode image to the previously computed path.,4. **BarCodeReader initialization** – `new BarCodeReader(sampleFile, DecodeType.AllSupportedTypes)` creates a reader that will attempt to decode any barcode format found in the image.,5. **Reading loop** – `foreach (var result in reader.ReadBarCodes())` iterates over all detection results:,   - `result.CodeText` contains the decoded string.,   - `result.CodeTypeName` provides the human‑readable name of the barcode symbology.,   - The console prints a success message for each detected barcode.,6. **Resource cleanup** – Both `generator` and `reader` are wrapped in `using` statements, ensuring proper disposal of unmanaged resources.

## Source Code

The following code sample demonstrates the implementation:

{{< highlight csharp>}}
    {
LicenseHelper.SetLicense();

var baseDir = Path.GetFullPath(Path.Combine(AppContext.BaseDirectory, "..", "..", ".."));
var sampleFile = Path.Combine(baseDir, "data", "inputs", "test-barcode.png");

if (!File.Exists(sampleFile))
{
    Console.WriteLine("⚠️ Sample barcode file not found. Generating one....");

        Aspose.BarCode.Generation.EncodeTypes.Code128, "Workflow Test 123"
    );

    generator.Save(sampleFile, Aspose.BarCode.Generation.BarCodeImageFormat.Png);
}

foreach (var result in reader.ReadBarCodes())
{
    Console.WriteLine($"✅ Found barcode: {result.CodeText} ({result.CodeTypeName})");
}
    }
{{< /highlight >}}
