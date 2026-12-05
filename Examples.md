# Examples

Short, beginner-friendly examples showing how to configure individual widgets and connect them together using Qt signals and slots.

All examples use `namespace qiw = QtIndustrialWidgets;` (the built-in short namespace alias).

---

## Minimal "Hello World" (`main.cpp`)

If you are using **QtIndustrialWidgets** for the first time, here is a complete, compilable `main.cpp`. Every snippet below can be placed inside a `QWidget` or `QMainWindow` in the same way.

```cpp
#include <QApplication>
#include <QHBoxLayout>
#include <QWidget>
#include <QtIndustrialWidgets/RadialGauge.h>

int main(int argc, char *argv[])
{
    QApplication app(argc, argv);

    QWidget window;
    auto *layout = new QHBoxLayout(&window);

    auto *gauge = new qiw::RadialGauge(&window);
    gauge->setRange(0.0, 8000.0);
    gauge->setUnit(QStringLiteral("RPM"));
    gauge->setWarningThreshold(6000.0);
    gauge->setErrorThreshold(7000.0);
    gauge->setValue(3500.0);

    layout->addWidget(gauge);
    window.resize(320, 320);
    window.show();

    return app.exec();
}
```

---

## Single-Widget Examples

### 1. `RadialGauge` — Gauge with Thresholds

```cpp
#include <QtIndustrialWidgets/RadialGauge.h>

auto *gauge = new qiw::RadialGauge(this);
gauge->setRange(0.0, 8000.0);
gauge->setWarningThreshold(6000.0);
gauge->setErrorThreshold(7000.0);
gauge->setPrecision(0);
gauge->setUnit(QStringLiteral("RPM"));
gauge->setValue(6400.0); // needle in the warning zone
```

### 2. `LinearGauge` — Vertical Thermometer

```cpp
#include <QtIndustrialWidgets/LinearGauge.h>

auto *thermo = new qiw::LinearGauge(this);
thermo->setOrientation(Qt::Vertical);
thermo->setThermometerMode(true);
thermo->setRange(0.0, 120.0);
thermo->setWarningThreshold(95.0);
thermo->setErrorThreshold(108.0);
thermo->setPrecision(1);
thermo->setUnit(QStringLiteral("°C"));
thermo->setValue(88.0);
```

### 3. `SevenSegmentDisplay` — Numeric and Text Readout

```cpp
#include <QtIndustrialWidgets/SevenSegmentDisplay.h>

auto *display = new qiw::SevenSegmentDisplay(this);
display->setDigitCount(6);
display->setDecimalPlaces(1);
display->setValue(142.6);

// You can also show short status text (e.g. "Err", "PASS", "oFF"):
// display->setText(QStringLiteral("Err"));
```

### 4. `AnnunciatorPanel` — Basic Alarm Grid

```cpp
#include <QtIndustrialWidgets/AnnunciatorPanel.h>

auto *panel = new qiw::AnnunciatorPanel(this);
panel->setGridSize(2, 2);

panel->setTileText(0, 0, QStringLiteral("STEAM\nPRESS HIGH"));
panel->setTileSeverity(0, 0, qiw::AnnunciatorPanel::Severity::Critical);

panel->setTileText(0, 1, QStringLiteral("OIL TEMP\nWARNING"));
panel->setTileSeverity(0, 1, qiw::AnnunciatorPanel::Severity::Warning);

// Trigger an unacknowledged alarm (fast flash)
panel->setAlarmActive(0, 0, true);

// Acknowledge tile 0 (steady lit)
panel->acknowledge(0);
```

### 5. `StripChart` — Live Streaming with `QTimer`

```cpp
#include <QTimer>
#include <QtIndustrialWidgets/StripChart.h>
#include <chrono>
#include <cmath>

auto *chart = new qiw::StripChart(this);
chart->setTimeSpan(std::chrono::seconds(10));
chart->setYRange(-1.5, 1.5);
const int ch = chart->addChannel(QStringLiteral("Sine"), QColor(0, 229, 255), 1.8);

auto *timer = new QTimer(this);
const auto t0 = std::chrono::steady_clock::now();
connect(timer, &QTimer::timeout, this, [=]() {
    const auto now = std::chrono::steady_clock::now();
    const auto dt = std::chrono::duration_cast<std::chrono::nanoseconds>(now - t0);
    const double seconds = std::chrono::duration<double>(dt).count();
    chart->addSample(ch, dt, std::sin(2.0 * M_PI * 0.5 * seconds));
});
timer->start(50); // 20 Hz
```

### 6. `AnalysisChart` — Offline Recorded Data

```cpp
#include <QtIndustrialWidgets/AnalysisChart.h>
#include <chrono>
#include <cmath>
#include <vector>

auto *chart = new qiw::AnalysisChart(this);
const int ch = chart->addChannel(QStringLiteral("Pressure"), QColor(0, 229, 255), 1.8);

std::vector<std::chrono::nanoseconds> timestamps;
std::vector<double> values;
for (int i = 0; i < 500; ++i) {
    timestamps.push_back(std::chrono::milliseconds(i * 20));
    values.push_back(std::sin(i * 0.05));
}

chart->setChannelData(ch, timestamps.data(), values.data(), static_cast<qsizetype>(timestamps.size()));
chart->resetView();
```

### 7. `Compass` — Heading and Target Bug

```cpp
#include <QtIndustrialWidgets/Compass.h>

auto *compass = new qiw::Compass(this);
compass->setDisplayMode(qiw::Compass::DisplayMode::HeadingUp);
compass->setHeading(47.0);
compass->setTargetHeading(75.0);
compass->setHeadingBugVisible(true);
```

### 8. `CircularBargraph` — Segmented Arc with Peak Hold

```cpp
#include <QtIndustrialWidgets/CircularBargraph.h>

auto *bar = new qiw::CircularBargraph(this);
bar->setRange(0.0, 100.0);
bar->setSegmentCount(24);
bar->setWarningThreshold(70.0);
bar->setErrorThreshold(85.0);
bar->setPeakHoldEnabled(true);
bar->setUnit(QStringLiteral("%"));
bar->setValue(82.0); // sets peak
bar->setValue(54.0); // current value, peak stays held at 82%
```

---

## Two-Widget Examples (Connecting Controls & Indicators)

### 1. `IndustrialKnob` + `RadialGauge`

Turn the knob to drive the gauge needle in real time:

```cpp
#include <QtIndustrialWidgets/IndustrialKnob.h>
#include <QtIndustrialWidgets/RadialGauge.h>

auto *knob = new qiw::IndustrialKnob(this);
knob->setRange(0.0, 8000.0);
knob->setUnit(QStringLiteral("RPM"));
knob->setValue(2400.0);

auto *gauge = new qiw::RadialGauge(this);
gauge->setRange(0.0, 8000.0);
gauge->setWarningThreshold(6000.0);
gauge->setErrorThreshold(7000.0);
gauge->setUnit(QStringLiteral("RPM"));
gauge->setValue(2400.0);

connect(knob, &qiw::IndustrialKnob::valueChanged,
        gauge, &qiw::RadialGauge::setValue);
```

### 2. `IndustrialKnob` + `SevenSegmentDisplay`

Show the exact knob value on a digital readout:

```cpp
#include <QtIndustrialWidgets/IndustrialKnob.h>
#include <QtIndustrialWidgets/SevenSegmentDisplay.h>

auto *knob = new qiw::IndustrialKnob(this);
knob->setRange(0.0, 100.0);
knob->setValue(42.5);

auto *display = new qiw::SevenSegmentDisplay(this);
display->setDigitCount(5);
display->setDecimalPlaces(1);
display->setValue(42.5);

connect(knob, &qiw::IndustrialKnob::valueChanged,
        display, &qiw::SevenSegmentDisplay::setValue);
```

### 3. `IndustrialSwitch` + `LedIndicator`

Toggle a guarded switch to turn an indicator LED on and off:

```cpp
#include <QtIndustrialWidgets/IndustrialSwitch.h>
#include <QtIndustrialWidgets/LedIndicator.h>

auto *sw = new qiw::IndustrialSwitch(this);
sw->setSwitchType(qiw::IndustrialSwitch::SwitchType::ToggleLever);
sw->setHasSafetyGuard(true);
sw->setLabel(QStringLiteral("PUMP"));
sw->setLabelOff(QStringLiteral("OFF"));
sw->setLabelOn(QStringLiteral("ON"));

auto *led = new qiw::LedIndicator(QColor(46, 204, 113), this);
led->setLabelText(QStringLiteral("PUMP ACTIVE"));

connect(sw, &qiw::IndustrialSwitch::toggled,
        led, &qiw::LedIndicator::setOn);
```

### 4. `RadialGauge` + `LedIndicator` (Threshold Alarm)

Automatically light up a red warning LED whenever the gauge exceeds its error threshold:

```cpp
#include <QtIndustrialWidgets/RadialGauge.h>
#include <QtIndustrialWidgets/LedIndicator.h>

auto *gauge = new qiw::RadialGauge(this);
gauge->setRange(0.0, 120.0);
gauge->setWarningThreshold(80.0);
gauge->setErrorThreshold(100.0);
gauge->setUnit(QStringLiteral("°C"));

auto *alarmLed = new qiw::LedIndicator(QColor(235, 59, 90), this);
alarmLed->setLabelText(QStringLiteral("OVERHEAT"));

connect(gauge, &qiw::RadialGauge::errorExceeded,
        alarmLed, &qiw::LedIndicator::setOn);
```

### 5. `IndustrialKnob` + `LevelMeter`

Use a knob to simulate an audio or signal level with peak hold:

```cpp
#include <QtIndustrialWidgets/IndustrialKnob.h>
#include <QtIndustrialWidgets/LevelMeter.h>

auto *knob = new qiw::IndustrialKnob(this);
knob->setRange(-60.0, 6.0);
knob->setUnit(QStringLiteral("dB"));
knob->setValue(-12.0);

auto *meter = new qiw::LevelMeter(this);
meter->setRange(-60.0, 6.0);
meter->setWarningThreshold(-6.0);
meter->setErrorThreshold(0.0);
meter->setPeakHoldEnabled(true);
meter->setUnit(QStringLiteral("dB"));

connect(knob, &qiw::IndustrialKnob::valueChanged,
        meter, qOverload<double>(&qiw::LevelMeter::setValue));
```
