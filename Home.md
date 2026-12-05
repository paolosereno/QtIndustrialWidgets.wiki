# QtIndustrialWidgets Wiki

Welcome to the **QtIndustrialWidgets** Wiki!

**QtIndustrialWidgets** is a C++17 widget library for Qt Widgets (`Qt 6.2+`) providing **12 instrumentation widgets** — gauges, displays, indicators, switches, an alarm annunciator, a live strip chart, and an offline analysis chart — designed for test benches, SCADA, and telemetry applications.

<p align="center">
  <img src="images/tab-dashboard.png" alt="Dashboard tab of the QtIndustrialWidgets gallery" width="95%">
</p>

---

## Documentation Index

- **[Getting Started](Getting-Started)** — Requirements, CMake `FetchContent`, `find_package`, `.deb` packages, vcpkg, Conan 2, and a minimal C++ example.
- **[Examples](Examples)** — Beginner-friendly 1-widget and 2-widget examples showing how to configure and connect widgets.
- **[Widgets Reference](Widgets)** — Feature overview of all 12 widgets with showcase previews.
- **[StripChart Guide](StripChart-Guide)** — Live, scrolling multi-channel chart, M4 decimation, gaps/dropouts, and autoscale.
- **[AnalysisChart Guide](AnalysisChart-Guide)** — Offline analysis chart for recorded data, zoom/pan, and multi-rate traces.
- **[Theming & Styling](Theming)** — Built-in color properties and Dark/Light theme examples.
- **[Qt Designer Plugin](Qt-Designer-Plugin)** — Building and installing `QtIndustrialWidgetsPlugin` for Qt Designer and Qt Creator.
- **[Benchmarks](Benchmarks)** — Performance measurement methodology, hardware, and raw benchmark tables.
- **[Gallery Images](Gallery-Images)** — How the showcase images are generated deterministically (`--export-gallery`).

---

## The 12 Widgets

| Widget | Description | Guide |
|---|---|---|
| `RadialGauge` | Circular gauge with threshold bands and optional digital readout | [RadialGauge](Widgets#radialgauge) |
| `LinearGauge` | Bar gauge and thermometer mode with dynamic/gradient liquid | [LinearGauge](Widgets#lineargauge) |
| `SevenSegmentDisplay` | Vector seven-segment numeric/text display | [SevenSegmentDisplay](Widgets#sevensegmentdisplay) |
| `LedIndicator` | Circular or rectangular LED lamp with blinking and click support | [LedIndicator](Widgets#ledindicator) |
| `IndustrialKnob` | Continuous or discrete rotary knob with serrated grip | [IndustrialKnob](Widgets#industrialknob) |
| `StripChart` | Live scrolling multi-channel chart with M4 decimation | [StripChart](StripChart-Guide) |
| `IndustrialSwitch` | Toggle lever or rocker switch (2/3 positions) with optional safety guard | [IndustrialSwitch](Widgets#industrialswitch) |
| `LevelMeter` | Multi-channel segmented or continuous meter with peak hold | [LevelMeter](Widgets#levelmeter) |
| `AnnunciatorPanel` | ISA-18.1 alarm annunciator grid (Sequences A & M) | [AnnunciatorPanel](Widgets#annunciatorpanel) |
| `Compass` | Heading-up or North-up heading indicator with heading bug | [Compass](Widgets#compass) |
| `CircularBargraph` | Curved segmented arc bargraph with peak hold | [CircularBargraph](Widgets#circularbargraph) |
| `AnalysisChart` | Offline recorded data analysis chart | [AnalysisChart](AnalysisChart-Guide) |

---

## External Links

- [GitHub Repository](https://github.com/paolosereno/QtIndustrialWidgets)
- [Doxygen API Reference (GitHub Pages)](https://paolosereno.github.io/QtIndustrialWidgets/)
- [Releases & Prebuilt Packages](https://github.com/paolosereno/QtIndustrialWidgets/releases)
- [Contributing Guide](https://github.com/paolosereno/QtIndustrialWidgets/blob/main/CONTRIBUTING.md)
