# ZXing.Net.LiMa

The successor to ZXing.Net.Mobile: barcode scanning and generation for .NET MAUI applications

<img src="https://user-images.githubusercontent.com/271950/129272315-b3f5a468-c585-49f2-bbab-68a884618b94.png" width="300" />

## Barcode Scanning

### Install ZXing.Net.LiMa

The `ZXing.Net.LiMa` packages keep the original `ZXing.Net.MAUI` assembly names and `ZXing.Net.Maui` namespaces.

For Linux, follow the [GTK4 setup](#linux-gtk4) instead of the two steps below.

1. Install [ZXing.Net.LiMa.Controls](https://www.nuget.org/packages/ZXing.Net.LiMa.Controls) NuGet package on your .NET MAUI application

1. Make sure to initialize the plugin first in your `MauiProgram.cs`, see below

    ```csharp
    // Add the using to the top
    using ZXing.Net.Maui.Controls;
    
    // ... other code 
    
    public static MauiApp Create()
    {
    	var builder = MauiApp.CreateBuilder();
    
    	builder
    		.UseMauiApp<App>()
    		.UseBarcodeReader(); // Make sure to add this line
    
    	return builder.Build();
    }
    ```

Now we just need to add the right permissions to our app metadata. Find below how to do that for each platform.

### Check Device Support

Before using barcode scanning, you can check if the device supports it (i.e., has a camera available):

```csharp
if (ZXing.Net.Maui.BarcodeScanning.IsSupported)
{
  // Device has a camera, safe to use barcode scanning
}
else
{
  // No camera available, show alternative UI or message
}
```

This is useful for handling devices without cameras gracefully, avoiding runtime exceptions.

#### Android

For Android go to your `AndroidManifest.xml` file (under the Platforms\Android folder) and add the following permissions inside of the `manifest` node:

```xml
<uses-permission android:name="android.permission.CAMERA" />
```

#### iOS

For iOS go to your `info.plist` file (under the Platforms\iOS folder) and add the following permissions inside of the `dict` node:

```xml
<key>NSCameraUsageDescription</key>
<string>This app uses barcode scanning to...</string>
```

Make sure that you enter a clear and valid reason for your app to access the camera. This description will be shown to the user.

#### Windows

Windows is not supported at this time for barcode scanning. You can however use the barcode generation. No extra permissions are required for that.

#### Linux (GTK4)

In your `net10.0` Linux app project, reference **`ZXing.Net.LiMa.Gtk4`** and [LiMa](https://www.nuget.org/packages/LiMa). The add-on brings in the `ZXing.Net.LiMa.Controls` package, so shared views and XAML do not change. Keep both GTK4 references in the Linux project: the core and Controls packages alone do not pull in GTK or GirCore.

Use `UseBarcodeReaderGtk4()` **instead of** `UseBarcodeReader()` in the Linux app:

```csharp
using Microsoft.Maui.Platforms.Linux.Gtk4.Hosting;
using ZXing.Net.Maui.Gtk4;

builder
    .UseMauiAppLinuxGtk4<App>()
    .UseBarcodeReaderGtk4();
```

This registers `BarcodeGeneratorView`, image generation and still-image decoding. Camera scanning is not supported: `BarcodeScanning.IsSupported` returns `false`, both camera views stay empty and no camera permission is requested.

For **headless** generation or decoding, reference `ZXing.Net.LiMa.Gtk4` and call `GtkBarcodeImages.Register()` once at startup. Register before calling `BarcodeGenerator` or `BarcodeReader` and before creating any `BarcodeWriter` instances. This requires the native GdkPixbuf library, but not a display or a running MAUI application. `UseBarcodeReaderGtk4()` already does this for MAUI apps.

For more information on permissions, see the [Microsoft Docs](https://docs.microsoft.com/dotnet/maui/platform-integration/appmodel/permissions).

### Using ZXing.Net.Maui

If you're using the controls from XAML, make sure to add the right XML namespace in the root of your file, e.g: `xmlns:zxing="clr-namespace:ZXing.Net.Maui.Controls;assembly=ZXing.Net.MAUI.Controls"`

```xaml
<zxing:CameraBarcodeReaderView
  x:Name="cameraBarcodeReaderView"
  BarcodesDetected="BarcodesDetected" />
```

Configure Reader options
```csharp
cameraBarcodeReaderView.Options = new BarcodeReaderOptions
{
  Formats = BarcodeFormats.OneDimensional,
  AutoRotate = true,
  Multiple = true,
  DelayBetweenAnalyzingFrames = 150,
  InitialDelayBeforeAnalyzingFrames = 300,
  DelayBetweenContinuousScans = 1000,
  CameraResolutionSelector = availableResolutions =>
    availableResolutions
      .OrderBy(resolution => Math.Abs((resolution.Width * resolution.Height) - (1280 * 720)))
      .ThenBy(resolution => Math.Abs(resolution.Width - 1280) + Math.Abs(resolution.Height - 720))
      .First()
};
```

The delay options are expressed in milliseconds and default to the Xamarin plugin cadence: `150` milliseconds between frame analyses, `300` milliseconds before initial analysis, and `1000` milliseconds between continuous scan detections. Set a delay to `0` to analyze as soon as the camera pipeline provides frames. `CameraResolutionSelector` receives the resolutions supported by the active camera and should return the preferred resolution.

The selected camera resolution is also the frame size passed to the barcode decoder. Higher resolutions provide more pixels but increase the amount of work needed for every frame, so selecting the largest available resolution can reduce scan throughput. Prefer the lowest resolution that reliably decodes for your use case, such as a size close to `1280x720` or `640x480`, instead of always ordering by the highest pixel count.

QR codes with international characters (e.g., £, €, ¥, or non-Latin scripts) are supported by default with UTF-8 encoding. You can override this if needed:
```csharp
cameraBarcodeReaderView.Options = new BarcodeReaderOptions
{
  Formats = BarcodeFormats.TwoDimensional,
  CharacterSet = "ISO-8859-1"  // Override default UTF-8 if needed
};
```

### Decode barcodes from image files or streams

Still-image decoding is available on Android, iOS, MacCatalyst, Windows, and Linux (GTK) without starting the camera. The same `BarcodeReaderOptions` used by the camera reader also apply to image streams.

```csharp
using ZXing.Net.Maui;
using var stream = await fileResult.OpenReadAsync();

var results = await BarcodeReader.DecodeAsync(
  stream,
  new BarcodeReaderOptions
  {
    Formats = BarcodeFormats.All,
    AutoRotate = true,
    TryHarder = true,
    Multiple = true
  });

foreach (var result in results ?? [])
  Console.WriteLine($"{result.Format}: {result.Value}");
```

You can also decode directly from a file path with `BarcodeReader.DecodeFromFileAsync(...)`.

EXIF orientation is respected before decoding when the platform image APIs expose it. On plain `net10.0`, image generation, export and stream decoding throw `PlatformNotSupportedException` unless you register a backend such as [GTK4 on Linux](#linux-gtk4).

Toggle Torch
```csharp
cameraBarcodeReaderView.IsTorchOn = !cameraBarcodeReaderView.IsTorchOn;
```

Set zoom
```csharp
// 0 = minimum zoom, 1 = maximum zoom. Values outside this range are clamped.
cameraBarcodeReaderView.ZoomFactor = 0.5f;
```

The zoom factor is normalized from `0` to `1` across platforms. Android uses CameraX linear zoom, iOS maps the value to the active device zoom range capped at `5x`, and Windows maps it to the device `ZoomControl` range when supported.

Flip between Rear/Front cameras
```csharp
cameraBarcodeReaderView.CameraLocation
  = cameraBarcodeReaderView.CameraLocation == CameraLocation.Rear ? CameraLocation.Front : CameraLocation.Rear;
```

Select a specific camera
```csharp
// Get available cameras
var cameras = await cameraBarcodeReaderView.GetAvailableCameras();

// Select a specific camera by setting the SelectedCamera property
if (cameras.Count > 0)
{
  cameraBarcodeReaderView.SelectedCamera = cameras[0];
}

// Or loop through available cameras and select one by name
foreach (var camera in cameras)
{
  Console.WriteLine($"Camera: {camera.Name} ({camera.Location})");
  // Select the first rear camera found
  if (camera.Location == CameraLocation.Rear)
  {
    cameraBarcodeReaderView.SelectedCamera = camera;
    break;
  }
}
```

Handle detected barcode(s)
```csharp
protected void BarcodesDetected(object sender, BarcodeDetectionEventArgs e)
{
  foreach (var barcode in e.Results)
    Console.WriteLine($"Barcodes: {barcode.Format} -> {barcode.Value}");
}
```

## Barcode Generator View
```xaml
<zxing:BarcodeGeneratorView
  HeightRequest="100"
  WidthRequest="100"
  ForegroundColor="DarkBlue"
  Value="https://dotnet.microsoft.com"
  Format="QrCode"
  BarcodeMargin="3" />
```

### Programmatic Barcode Image Export

Use `BarcodeGenerator` when you need to create barcode images without a `BarcodeGeneratorView`, or when you want to write the generated image directly to a file or stream.

```csharp
var filePath = Path.Combine(FileSystem.AppDataDirectory, "barcode.png");

await BarcodeGenerator.WriteToFileAsync(
  "https://dotnet.microsoft.com",
  filePath,
  new BarcodeGeneratorOptions
  {
    Format = BarcodeFormat.QrCode,
    Width = 512,
    Height = 512,
    Margin = 2,
    ForegroundColor = Colors.DarkBlue,
    BackgroundColor = Colors.White
  });
```

You can also write to an existing stream and choose PNG or JPEG output:

```csharp
await using var stream = File.Create(filePath);

await BarcodeGenerator.WriteToStreamAsync(
  "https://dotnet.microsoft.com",
  stream,
  imageOptions: new BarcodeImageOptions
  {
    Format = BarcodeImageFormat.Png
  });
```

`BarcodeGenerator.Generate(...)` and `GenerateAsync(...)` return the platform-native image type on Android (`Bitmap`), iOS/MacCatalyst (`UIImage`) and Windows (`WriteableBitmap`).

On Linux, the returned `NativePlatformImage` holds managed pixels and needs no disposal. Each call to `ToPixbuf()` creates a new `GdkPixbuf.Pixbuf` that you must dispose. `WriteToStreamAsync` and `WriteToFileAsync` handle this for you.

```csharp
using ZXing.Net.Maui;
using ZXing.Net.Maui.Gtk4;

GtkBarcodeImages.Register(); // Omit this if the app uses UseBarcodeReaderGtk4().
var image = BarcodeGenerator.Generate("https://dotnet.microsoft.com");
using var pixbuf = image.ToPixbuf();
```

### Character Encoding

If you need to encode international characters (e.g., Chinese, Japanese, Arabic, or other non-ASCII characters), you can specify a character encoding using the `CharacterSet` property:

```xaml
<zxing:BarcodeGeneratorView
  HeightRequest="100"
  WidthRequest="100"
  Value="测试中文 Test UTF-8"
  Format="QrCode"
  CharacterSet="UTF-8" />
```

The `CharacterSet` property is not set by default, which lets the barcode encoder use its native encoding. This avoids adding ECI (Extended Channel Interpretation) headers that some barcode scanners may not support. Common values include "UTF-8", "ISO-8859-1", "Shift_JIS", etc., depending on your barcode format requirements.
