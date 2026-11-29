# AuroraControls

[![NuGet](https://img.shields.io/nuget/v/AuroraControls.svg)](https://www.nuget.org/packages/AuroraControls)

A modern, highly customizable UI component library for .NET WinForms. Designed to deliver clean, flat, and responsive visual enhancements to standard Windows Forms controls.

![Demo Project Showcase](https://raw.githubusercontent.com/rgunawans/AuroraControls/master/docs/images/demo_project.png)

---

### Target Frameworks
* **.NET 10.0+** (`net10.0-windows`)
* **.NET Framework 4.7.2+** (`net472`)
* **.NET Framework 4.5** (`net45`)

---

### Installation (NuGet)

**.NET CLI:**
```bash
dotnet add package AuroraControls
```

**Package Manager Console:**
```powershell
Install-Package AuroraControls
```

**Quick Usage:**
```csharp
using AuroraControls;

// Modern dialog & toast
AMessageBox.ShowInfo("Data berhasil disimpan.", "Informasi");
AMessageBox.ShowToast(this, "Tersimpan!", ToastType.Success);

// QR Code / Barcode
var qr = new ABarcode { Text = "https://github.com/rgunawans/AuroraControls" };
```

---

### Components Showcase

#### 1. AButton
Enhanced button with async spinner loading, badge notification, progress bar overlay, and custom focus/hover palette.

![AButton](https://raw.githubusercontent.com/rgunawans/AuroraControls/master/docs/images/component_abutton.png)

* **Async Loading**: `IsLoading = true` renders a smooth spinner and locks user interactions.
* **Badge Notification**: `BadgeText` & `BadgeBackColor` for top-right notification badges.
* **Progress Bar**: `ProgressValue` (0-100) and `ProgressColor` for inline task feedback.
* **Custom Styling**: `FocusedColor`, `UnfocusedColor`, `FocusedTextColor`, `UnfocusedTextColor`.

---

#### 2. ACheckBox
Supports traditional checkbox and modern toggle switch styling.

![ACheckBox](https://raw.githubusercontent.com/rgunawans/AuroraControls/master/docs/images/component_acheckbox.png)

* **Display Styles**: `Style = CheckBoxStyle.Standard` or `CheckBoxStyle.Switch`.
* **Switch Customization**: `SwitchOnColor`, `SwitchOffColor`.
* **Standard Customization**: `CheckColor`, `UnCheckColor`, `CheckTextColor`, `UnCheckTextColor`.

---

#### 3. ATextBox
Input field with cue banner placeholder, debounced search triggers, text casing, and validation indicators.

![ATextBox](https://raw.githubusercontent.com/rgunawans/AuroraControls/master/docs/images/component_atextbox.png)

* **Cue Banner**: `PlaceholderText` for watermark/placeholder support.
* **Debounced Text Changed**: `DebounceDelay` (in ms) and `DebouncedTextChanged` event for real-time search without excessive queries.
* **Mandatory Validation**: `Mandatory = true`, `MandatoryColor`, and `IsValid` property.
* **Text Formatting**: `TextCasing` (`Normal`, `LowerCase`, `UpperCase`, `CapitalizeEachWord`, `SentenceCase`).
* **Focus Selection**: `SelectAllOnFocus = true` highlights text automatically on entry.

---

#### 4. ATabControl
Flat, borderless, container-aware tab control supporting custom header fonts and dark/light palettes.

![ATabControl](https://raw.githubusercontent.com/rgunawans/AuroraControls/master/docs/images/component_atabcontrol.png)

* **Container Color Sync**: `ContainerColor` automatically propagates to child tab page backgrounds.
* **Header Customization**: `HeaderFont` and `ItemSize` for customized tab sizes.
* **Color States**: `ActiveTabColor`, `InactiveTabColor`, `HoverTabColor`, `IndicatorColor`, and `BorderColor`.

---

#### 5. AMessageBox
Modern card-style dialog replacing standard WinForms MessageBox.

![AMessageBox](https://raw.githubusercontent.com/rgunawans/AuroraControls/master/docs/images/component_amessagebox.png)

* **Prebuilt Dialog Styles**: Info, Success, Warning, Error (with collapsible error logs/details).
* **Input Dialog**: `AMessageBox.ShowInput()` for quick prompt dialogs.
* **Floating Toast**: `AMessageBox.ShowToast()` for non-blocking notifications.
* **Theming & Countdown**: Supports Light/Dark themes and auto-close timers (`AutoCloseSeconds`).

---

#### 6. ALabelTimer
Live clock and interval timer label with real-time formatting.

![ALabelTimer](https://raw.githubusercontent.com/rgunawans/AuroraControls/master/docs/images/component_alabeltimer.png)

* **Format Patterns**: `FormatText` (e.g. `HH:mm:ss`, `dddd, dd MMMM yyyy`).
* **Culture Support**: `Culture` property for localized date and time formats.
* **Interval**: Configurable update frequency.

---

#### 7. ALabelBox
Modern web-like label with hover effects, URL navigation, and one-click clipboard copying.

![ALabelBox](https://raw.githubusercontent.com/rgunawans/AuroraControls/master/docs/images/component_alabelbox.png)

* **Hover Effects**: `HoverForeColor`, `HoverBackColor`, `HoverUnderline`, and `HoverCursor`.
* **Hyperlink Navigation**: `IsLink = true`, `Url`, and `LinkClicked` event.
* **Clipboard Copy**: `EnableCopyOnClick = true`, `CopyText`, context menu, and tooltip feedback.

---

#### 8. ABarcode
Lightweight 1D and 2D barcode generator with custom colors and logo embedding. Zero external dependencies.

![ABarcode](https://raw.githubusercontent.com/rgunawans/AuroraControls/master/docs/images/component_abarcode.png)

* **Symbologies**: 2D `QRCode` (ISO/IEC 18004) and 1D `Code128`, `Code39`, `EAN13`.
* **Color Customization**: Custom `ForeColor` (bars/modules) and `BackColor`.
* **Logo Embedding**: `Logo` image in center with customizable `LogoShape` (`Rectangle`, `RoundedRectangle`, `Circle`), padding, and border.
* **Error Correction**: `ErrorCorrection` levels (Low, Medium, Quartile, High) with auto-high protection for logos.
* **Exporting**: `GenerateImage()`, `SaveImage()`, and `CopyToClipboard()`.

---

### Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/rgunawans/AuroraControls.git
   cd AuroraControls
   ```

2. **Build solution:**
   ```bash
   dotnet build src/AuroraControls.sln
   ```

3. **Run tests:**
   ```bash
   dotnet test src/AuroraControls.sln
   ```

4. **Run demo application:**
   ```bash
   dotnet run --project src/DemoProject/DemoProject.csproj -f net10.0-windows
   ```

5. **Generate NuGet package:**
   ```bash
   dotnet pack src/AuroraControls/AuroraControls.csproj -c Release
   ```

---

### License
Licensed under the [MIT License](LICENSE).

---

### Support
Support future development: https://paypal.me/rgunawans
