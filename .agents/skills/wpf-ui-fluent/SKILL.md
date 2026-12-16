---
name: wpf-ui-fluent
description: Enforces WPF-UI (lepoco/wpfui v4.3.0) Fluent Design, DynamicResource theme parity, Tamil/English text expansion safety, and high-efficiency desktop ergonomics for PVC Studio Pro.
---

# PVC Studio Pro — WPF-UI & Production UX Rules

When auditing or refining XAML inside `src/PVCStudioPro.App/`:

1. **WPF-UI Controls & Theme Parity (`lepoco/wpfui`)**
   - Prefer native `ui:` controls (`ui:FluentWindow`, `ui:NavigationView`, `ui:Card`, `ui:CardControl`, `ui:Button`, `ui:NumberBox`, `ui:InfoBar`, `ui:SymbolIcon`) over raw unstyled WPF controls.
   - Never use hardcoded hex colors for backgrounds, borders, or text. Use `WPF-UI` `DynamicResource` brushes (`ApplicationBackgroundBrush`, `ControlFillColorDefaultBrush`, `TextFillColorPrimaryBrush`, `TextFillColorSecondaryBrush`, `CardStrokeColorDefaultBrush`) so Light and Dark themes switch cleanly.
   - Maintain crisp contrast on print-preview canvases (use a neutral dark-gray or subtle checkerboard backdrop behind white CR80/A4 sheets so card edges are always visible in both Light and Dark themes).

2. **Bilingual English & Tamil (`I18n/`) Layout Resilience**
   - Never hardcode visible UI strings in XAML—always bind to `DynamicResource` keys from `I18n/` so live switching between English and Tamil (`தமிழ்`) updates instantly without restarting.
   - Tamil labels and button text are typically **20%–35% wider** than English. Never lock buttons, tabs, or form labels to fixed `Width` values—use `MinWidth`, `Padding`, `Grid` auto/star columns (`Width="Auto"` / `Width="*"`), and `TextWrapping="Wrap"` where appropriate so Tamil text never clips or truncates.

3. **Production Kiosk & Print Shop Ergonomics**
   - Optimize for fast, repetitive operator workflows (CSC / e-Sevai / print shop speed):
     - Clear visual distinction between primary print/export actions (`Appearance="Primary"`) and secondary/destructive actions (`Appearance="Secondary"` / `Appearance="Caution"`).
     - Support keyboard shortcuts (`InputBindings` / `KeyGesture`) for common actions: Open/Ingest (`Ctrl+O`), Rotate $90^\circ$ (`Ctrl+R`), Print (`Ctrl+P`), and Undo/Reset Crop (`Ctrl+Z`).
     - Ensure `ui:NumberBox` inputs (for millimeter tray offsets, tilt angle, and ledger paise/rupee amounts) have clear unit suffixes (`mm`, `°`, `₹`), proper step increments, and right-aligned numeric formatting.
   - Include clear empty states (e.g., drop-zone callout when no PDF/ID is loaded in CropStudio) and non-blocking loading indicators (`ui:ProgressRing`) during 600 DPI PDF rasterization.

4. **MVVM, SkiaSharp & Memory Safety**
   - Preserve all `CommunityToolkit.Mvvm` `{Binding}` paths, `RelayCommand` bindings, and `WriteableBitmap` / Skia converters—never move business logic into `.xaml.cs` code-behind.
   - Ensure image preview surfaces set `RenderOptions.BitmapScalingMode="HighQuality"` and `SnapsToDevicePixels="True"` so 600 DPI ID card previews stay razor-sharp without blurry sub-pixel artifacts.
