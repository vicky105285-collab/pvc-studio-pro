---
name: PVC Studio Pro Design System
description: Windows 11 Fluent Design tokens, bilingual ergonomics, and print fidelity system for PVC Studio Pro
colors:
  primary-light: "#0067B8"
  primary-dark: "#38BDF8"
  primary-hover-light: "#005DA6"
  primary-hover-dark: "#0EA5E9"
  primary-pressed-light: "#004C87"
  primary-pressed-dark: "#0284C7"
  window-bg-light: "#F8FAFC"
  window-bg-dark: "#0B0F19"
  card-bg-light: "#FFFFFF"
  card-bg-dark: "#1E293B"
  card-subtle-light: "#F1F5F9"
  card-subtle-dark: "#334155"
  preview-canvas-light: "#E2E8F0"
  preview-canvas-dark: "#0B0F19"
  border-subtle-light: "#E2E8F0"
  border-subtle-dark: "#334155"
  border-strong-light: "#CBD5E1"
  border-strong-dark: "#475569"
  text-primary-light: "#0F172A"
  text-primary-dark: "#F8FAFC"
  text-secondary-light: "#475569"
  text-secondary-dark: "#94A3B8"
  text-muted-light: "#64748B"
  text-muted-dark: "#64748B"
  status-success-bg: "#ECFDF5"
  status-success-fg: "#047857"
  status-warning-bg: "#FFFBEB"
  status-warning-fg: "#B45309"
  status-error-bg: "#FEF2F2"
  status-error-fg: "#B91C1C"
  status-info-bg: "#F0F9FF"
  status-info-fg: "#0369A1"
typography:
  display:
    fontFamily: "Segoe UI Variable Display, Nirmala UI, Segoe UI, sans-serif"
    fontSize: "22px"
    fontWeight: 700
    lineHeight: 1.2
  section-header:
    fontFamily: "Segoe UI Variable Display, Nirmala UI, Segoe UI, sans-serif"
    fontSize: "16px"
    fontWeight: 600
    lineHeight: 1.25
  body:
    fontFamily: "Segoe UI Variable Text, Nirmala UI, Segoe UI, sans-serif"
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1.4
  form-label:
    fontFamily: "Segoe UI Variable Text, Nirmala UI, Segoe UI, sans-serif"
    fontSize: "12px"
    fontWeight: 600
    lineHeight: 1.2
  form-help:
    fontFamily: "Segoe UI Variable Text, Nirmala UI, Segoe UI, sans-serif"
    fontSize: "11px"
    fontWeight: 400
    lineHeight: 1.3
rounded:
  sm: "4px"
  md: "8px"
  lg: "12px"
  pill: "16px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "12px"
  lg: "16px"
  xl: "20px"
  xxl: "24px"
components:
  button-primary:
    backgroundColor: "{colors.primary-light}"
    textColor: "#FFFFFF"
    rounded: "{rounded.sm}"
    height: "42px"
    padding: "0 18px"
  button-secondary:
    backgroundColor: "{colors.card-bg-light}"
    textColor: "{colors.text-primary-light}"
    rounded: "{rounded.sm}"
    height: "38px"
    padding: "0 14px"
  surface-card:
    backgroundColor: "{colors.card-bg-light}"
    rounded: "{rounded.md}"
    padding: "20px"
  subtle-well:
    backgroundColor: "{colors.card-subtle-light}"
    rounded: "{rounded.sm}"
    padding: "14px"
---

# PVC Studio Pro Design System

## Overview
PVC Studio Pro is an offline Windows 11 desktop production suite engineered for fast-paced commercial print shops, CSC kiosks, and e-Sevai centres. The UI follows Windows 11 Fluent Design principles via `WPF-UI` (v4.3.0), utilizing Mica backdrop translucent materials, clean geometric hierarchy, and high-contrast typography optimized for rapid counter operations.

Key system characteristics:
- **Presentation Architecture:** Windows Presentation Foundation (WPF) targeting .NET 11.
- **Theme Dual-Parity:** True live switching between Light and Dark themes via `DynamicResource` bindings.
- **Bilingual Typographic Scaling:** Equal first-class citizenship for English and Tamil (தமிழ்), combining `Segoe UI Variable` with `Nirmala UI` glyph metrics.
- **Hardware & Print Grounding:** Strict canvas contrast separation between the software chrome and physical paper/PVC media (white CR80 cards and A4 sheets).

## Colors

### Surface & Canvas Roles
- **Window Background:** Light `#F8FAFC`, Dark `#0B0F19` (`WindowBackgroundBrush`, `AppBackgroundBrush`).
- **Cards & Containers:** Light `#FFFFFF`, Dark `#1E293B` (`CardBackgroundBrush`, `CardSurfaceBrush`).
- **Subtle Wells / Inset Trays:** Light `#F1F5F9`, Dark `#334155` (`CardSubtleBackgroundBrush`).
- **Print Preview Canvas:** Light `#E2E8F0`, Dark `#0B0F19` (`PreviewCanvasBgBrush`). Acts as a high-contrast backing backdrop so white CR80 ($85.6 \times 54\text{ mm}$) cards and A4 paper sheets never blend into the application background.

### Brand & Interactive Accents
- **Primary Accent:** Light `#0067B8` (Windows Blue), Dark `#38BDF8` (Sky Blue) (`AccentPrimaryBrush`, `PrimaryAccentBrush`).
- **Primary Hover:** Light `#005DA6`, Dark `#0EA5E9` (`AccentPrimaryHoverBrush`).
- **Primary Pressed:** Light `#004C87`, Dark `#0284C7` (`PrimaryAccentPressedBrush`).
- **Accent Contrast Text:** Light `#FFFFFF`, Dark `#0F172A` (`AccentTextBrush`).

### Status & Verification Roles
- **Success (Green):** Background `#ECFDF5` / `#064E3B`, Foreground `#047857` / `#34D399` (`StatusSuccessBgBrush`, `StatusSuccessFgBrush`). Used for verified card detection, online printer readiness, and balanced ledger balance.
- **Warning (Amber):** Background `#FFFBEB` / `#78350F`, Foreground `#B45309` / `#FBBF24` (`StatusWarningBgBrush`, `StatusWarningFgBrush`). Used for low-confidence card scans and uncalibrated trays.
- **Error (Red):** Background `#FEF2F2` / `#7F1D1D`, Foreground `#B91C1C` / `#F87171` (`StatusErrorBgBrush`, `StatusErrorFgBrush`). Used for password-protected PDFs, corrupt images, and hardware disconnects.
- **Info (Blue):** Background `#F0F9FF` / `#0C4A6E`, Foreground `#0369A1` / `#38BDF8` (`StatusInfoBgBrush`, `StatusInfoFgBrush`).

## Typography

### Font Families
- **Display & Section Headers:** `Segoe UI Variable Display, Nirmala UI, Segoe UI, sans-serif` (`AppDisplayFontFamily`).
- **Text & Form Elements:** `Segoe UI Variable Text, Nirmala UI, Segoe UI, sans-serif` (`AppFontFamily`).

### Type Scale
- **Workspace Title:** 22px / Bold / 700 (`WorkspaceTitleStyle`)
- **Section Header:** 16px / SemiBold / 600 (`SectionHeaderStyle`)
- **Metric Value (KPI):** 20px / Bold / 700 (`MetricValueStyle`)
- **Body & Controls:** 13px / Regular / 400
- **Form Labels:** 12px / SemiBold / 600 (`FormLabelStyle`)
- **Form Helper & Captions:** 11px / Regular / 400 (`FormHelpStyle`)

### Tamil (தமிழ்) Typographic Constraints
- Tamil glyphs in `Nirmala UI` require approximately 20% to 35% more horizontal physical advance width than Latin characters.
- Fixed container widths (`Width="120"`) on labels, buttons, and status pills are strictly forbidden. Containers must use `Width="Auto"`, `MinWidth`, or proportional star sizing (`*`), paired with `TextWrapping="Wrap"` on all text blocks.

## Layout

### Spatial Rhythm
- **Base Grid:** 4px baseline, 8px rhythm.
- **Form Item Gaps:** 12px vertical spacing between field groups.
- **Section Margin:** 20px to 24px between visual cards.
- **Sidebar Navigation:** 240px expanded navigation rail (`ui:NavigationView`) with icon + label pairings and collapsible behavior.

### High-Volume Ergonomics
- Two-column asymmetric split for production workstations:
  - **Left / Center (65%–70%):** Large visual preview canvas (`PreviewCanvasBgBrush`) with responsive zoom/pan and interactive crop handles.
  - **Right Panel (30%–35%):** Tactile action column containing card metadata, tray selection, physical offset spinners, and the prominent `PRINT` action.

## Elevation & Depth
- **Level 0 (App Shell):** Flat mica material with system tint (`WindowBackgroundBrush`).
- **Level 1 (Surface Cards):** Inset 1px border (`BorderSubtleBrush`) with solid fill (`CardBackgroundBrush`) and 8px corner radius.
- **Level 2 (Dropdowns & Flyouts):** Fluent elevation shadow with `BorderStrongBrush` outline and elevated background fill.
- **Level 3 (Modal Dialogs):** Semi-transparent `#80000000` dark backdrop with centered card container.

## Shapes
- **Small (4px):** Buttons, text boxes, number boxes, combo boxes (`RadiusSmall`).
- **Medium (8px):** Content cards, toolbars, info panels (`RadiusMedium`).
- **Large (12px):** Modal dialogs, major layout containers (`RadiusLarge`).
- **Pill (16px):** Status badges, count pills, language chips (`RadiusPill`).

## Components

### Action Buttons
- **Primary Action (`PrimaryActionButtonStyle`):** 42px height, 18px horizontal padding, bold accent fill. Reserved strictly for primary production triggers (e.g., `PRINT PVC CARD`, `UNLOCK PDF`, `START BATCH`).
- **Secondary Action (`SecondaryActionButtonStyle`):** 38px height, 14px horizontal padding, subtle card background with 1px `BorderStrongBrush`. Used for adjustments, resets, and navigations.

### Numeric & Measurement Inputs
- All physical offsets, angles, and financial amounts must use `ui:NumberBox` or formatted input controls.
- Numeric boxes must explicitly display their physical engineering units:
  - Millimeters: `mm` (step: `0.5mm` or `0.1mm`)
  - Angle: `°` (step: `0.1°` or `90°`)
  - Currency: `₹` (formatted as Rupees from integer paise)

### Print Preview Canvas
- Canvas backdrop must never be pure white (`#FFFFFF`) or transparent.
- It must render with `PreviewCanvasBgBrush` (`#E2E8F0` in Light, `#0B0F19` in Dark) so that white paper/card substrates stand out with clean, unmistakable physical boundaries.

## Do's and Don'ts

### Do:
- Always use `{DynamicResource <TokenName>}` instead of static brush definitions so runtime theme changes update immediately.
- Use `ui:SymbolIcon` or Segoe Fluent Icons with explicit accessible tooltips.
- Add keyboard shortcuts (`Ctrl+O`, `Ctrl+P`, `Ctrl+R`, `Ctrl+Z`) to all repetitive print-shop actions.
- Provide a non-blocking `ui:ProgressRing` during 600 DPI PDF vector rasterization.
- Provide clear empty state callouts (dashed drop-zone border with icon and instructions) when no document is loaded.

### Don't:
- Never use hardcoded hex colors (`#FFFFFF`, `#000000`, `#0067B8`) inside view XAML files.
- Never set fixed `Width` on buttons or TextBlocks containing localized strings.
- Never allow citizen documents to be saved or cached unencrypted to disk.
- Never place white card previews against an unbordered white background.
