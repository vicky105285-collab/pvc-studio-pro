# Product

<!-- impeccable:product-schema 1 -->

## Platform

adaptive

## Users

Primary users are counter operators, small business owners, and kiosk attendants at commercial e-Sevai centres, Common Service Centres (CSC), photo studios, and digital print shops across Tamil Nadu and India.

**User Situation & Environment:**
- Busy retail counter with walk-in citizens requiring immediate physical PVC card copies of government identity credentials or ICAO passport photos.
- Operators work under time pressure, often handling dozens of customer documents daily on standard Windows 10/11 desktop workstations.
- Operators range from bilingual professionals to non-English native speakers who rely on Tamil (தமிழ்) interface labels.

**Primary Jobs to be Done:**
1. Ingest citizen identity PDFs (often password-protected e-Aadhaar) or raw scanned images.
2. Automatically or manually crop front and back card faces with exact aspect ratio and perspective unwarping.
3. Align and lay out cards onto standard paper sheets (A4 single, fold, 6-card grid) or direct PVC tray attachments.
4. Spool jobs directly to photo/inkjet printers (Epson L805/L8050, Canon CD tray) with sub-millimeter mechanical offset calibration.
5. Record cash or UPI transactions into a daily business ledger with zero citizen PII retention.

## Product Purpose

PVC Studio Pro exists to provide a 100% offline, privacy-compliant, zero-subscription Windows desktop production workstation that completely eliminates reliance on proprietary subscription-locked software (such as Real PVC Card Pro).

**Success Definition:**
- Sub-minute end-to-end turnaround: load document -> detect/crop -> print spool in under 60 seconds.
- Zero citizen PII persistence: volatile memory leasing (`IAssetLease<SKBitmap>`) with immediate disposal upon job completion.
- Exact physical print geometry: millimeter-perfect CR80 ($85.60 \times 53.98\text{ mm}$) and passport photo ($35 \times 45\text{ mm}$) sizing.
- Zero color degradation: lossless 32bpp BGRA pipeline from PDFium rasterization to GDI print driver output.

## Positioning

Unlike cloud-dependent web converters or subscription-locked print utilities:
- **100% Offline & Zero-PII:** Never sends citizen identity documents over the network. Zero unencrypted citizen records touch disk.
- **Direct Unmanaged GDI Spooler:** Directly communicates via `Gdi32.StretchDIBits` and `winspool.drv` to bypass Windows print dialog color compression and card scaling distortions.
- **Indian Government ID Engine:** First-class out-of-the-box recognition and layout templates for 29+ official Indian ID formats across 5 national categories.
- **Native Windows 11 Desktop Craft:** Pure .NET 11 WPF desktop application utilizing Fluent Design and Mica backdrops via `WPF-UI`, avoiding clumsy web-wrapper/Electron overhead.

## Operating Context

- **Host Environment:** Windows 10 (1809+) and Windows 11 64-bit desktop PCs.
- **Presentation Layer:** WPF with `WPF-UI` v4.3.0, Mica backdrop, vector iconography, and Material 3 design token parity.
- **Hardware Ecosystem:**
  - Inkjet printers equipped with dedicated PVC/CD trays (Epson EcoTank L805, L8050, L18050; Canon G-series).
  - Thermal receipt printers (ESC/POS) and flatbed scanners.
- **Document Portfolio:**
  - *Identity:* e-Aadhaar (UIDAI), NSDL PAN, UTIITSL PAN, e-EPIC Voter ID (Modern & Legacy).
  - *Healthcare:* Ayushman Bharat (PM-JAY), ABHA Digital Health Card.
  - *Labour & Social:* e-Shram National Database, State Labour Welfare cards.
  - *State Rations:* Tamil Nadu Smart Ration Card (TNPDS) and regional PDS cards.
  - *Transport:* Parivahan Driving Licence (DL) and Vehicle Registration Certificate (RC).
  - *Custom:* Student IDs, employee badges, membership cards, and ICAO biometric passport photos.
- **Interaction Model:** Heavy reliance on keyboard accelerators (`Ctrl+O` Open, `Ctrl+P` Print, `Ctrl+T` Templates, `Ctrl+L` Ledger) and tactile 8-handle crop manipulation.

## Capabilities and Constraints

**Core Capabilities:**
- 600 DPI vector PDF rasterization via Docnet.Core (PDFium) with interactive password decryption dialog.
- 5-stage adaptive card recognition with confidence scoring and heuristic fallback.
- Crop Studio with $\pm45^\circ$ fine tilt straighten ($0.1^\circ$ precision), lossless $90^\circ$ rotation, and OpenCV 4-point homography perspective unwarping.
- Physical layout generator: SingleSideA4, DoubleSideFoldA4, SixCardSheetA4, and Direct Tray modes.
- Mechanical tray calibration studio with millimeter $X/Y$ offset adjustments and test prints.
- ICAO biometric passport photo engine with facial alignment and customizable grid layouts.
- Integer-paise financial ledger stored in local SQLite (`Microsoft.Data.Sqlite` + Dapper) with Cash/UPI split and IST day boundaries.
- Thread-safe `IAssetLease<SKBitmap>` reference counting to eliminate unmanaged memory leaks during high-DPI operations.
- Dynamic runtime language switching between English and Tamil (தமிழ்).

**Technical Constraints:**
- **Strictly Windows Desktop:** Built with `net11.0-windows` and WPF. Must not be treated as a web, hybrid, or mobile application.
- **Zero Cloud Dependency:** No external network requests, analytics, or remote API calls.
- **Thread Safety:** Unmanaged SkiaSharp bitmaps and OpenCV Mat handles must be leased and disposed explicitly.

**Explicitly Open / Roadmap Features (Documented in `docs/FEATURES.json`):**
- Automated first-8-digits UIDAI Aadhaar number redaction in the adaptive pipeline.
- Automated batch physical multi-tray queue spooling.
- Raw ESC/POS thermal receipt printer output.

## Brand Commitments

- **Product Name:** PVC Studio Pro
- **Visual Identity:** Modern Windows 11 Fluent Design with Mica backdrop, semi-transparent surface treatments, and clean dark/light theme token parity.
- **Voice & Tone:** Fast, professional, utilitarian, trustworthy, and bilingual. Direct error messages without vague tech jargon.
- **Language Support:** Equal prominence and complete translation parity for English and Tamil (தமிழ்).

## Evidence on Hand

- **Codebase:** Full implementation in `src/PVCStudioPro.Core/` (services and domain models) and `src/PVCStudioPro.App/` (WPF views, viewmodels, controls, converters).
- **Features Inventory:** `docs/FEATURES.json` cataloging all 26+ working and verified features with code and test references.
- **Localization Files:** `src/PVCStudioPro.App/I18n/Strings.en.xaml` and `src/PVCStudioPro.App/I18n/Strings.ta.xaml`.
- **Test Suite:** `tests/PVCStudioPro.Tests/` containing 179 passing automated unit and integration tests covering card detection, geometry, color preservation, and ledger math.

## Product Principles

1. **Zero Citizen Data Footprint:** Citizen identity documents exist exclusively in volatile leased memory during active processing; zero unencrypted citizen PII touches local disk or network.
2. **Physical Geometry Exactness:** Card dimensions ($85.60 \times 53.98\text{ mm}$), 600 DPI vector rasterization, and millimeter tray offsets are physical absolutes that must never be distorted or approximated.
3. **Sub-Minute Kiosk Velocity:** The primary workflow (Open $\to$ Detect $\to$ Crop $\to$ Print) must remain fluid, fast, and operable in under 60 seconds with keyboard accelerators.
4. **Absolute Local Autonomy:** The software must function indefinitely without internet access, external license servers, or cloud dependencies.
5. **Exact Financial Integrity:** Accounting records are stored and calculated strictly in integer paise with zero floating-point rounding errors.

## Accessibility & Inclusion

- Complete bilingual localization: full runtime parity between English and Tamil across all navigation, buttons, labels, and dialogs.
- High-contrast visual tokens adhering to Material 3 / WCAG standards (minimum 4.5:1 text contrast).
- Keyboard accessibility: all primary production actions accessible via standard Windows hotkeys (`Ctrl+O`, `Ctrl+P`, `Ctrl+T`, `Ctrl+L`).
- Visual feedback: explicit color badges, confidence meters, and clear physical tray outlines for error-free production.
