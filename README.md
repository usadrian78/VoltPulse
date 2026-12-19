# ⚡ Volt Pulse – Advanced Android Battery Monitor

**Real battery insights. No ads. No subscriptions. Completely free.**

Volt Pulse is a modern Android battery monitoring and diagnostic application that provides detailed battery health, charging performance, cycle count and hardware-reported battery information.

Built with Kotlin and Jetpack Compose, Volt Pulse combines standard Android battery APIs with optional Shizuku integration to access extended battery diagnostics without requiring root access.

## Features

### 🔋 Battery Health
- Battery health percentage
- Battery charge cycle count
- Full charge capacity (FCC)
- Design battery capacity
- Battery wear percentage
- Remaining battery charge
- Battery temperature and voltage
- Android battery health status

### ⚡ Charging Monitor
- Real-time battery current
- Net battery charging and discharging power
- Maximum recorded charging and discharging power
- Average current
- USB input voltage and current, where supported
- Calculated USB input power
- Firmware-reported charging power
- Charging voltage and current limits

### 📊 Live Monitoring
- Real-time power graphs
- Current, voltage and temperature monitoring
- Minimum, average and maximum session statistics
- Resettable monitoring sessions

### 🔍 Advanced Diagnostics
- Android BatteryManager information
- Extended battery service information through Shizuku
- Raw dumpsys battery output
- Linux power_supply information, where accessible
- Individual data source identification
- Copy and share diagnostic information

### 🎨 Modern Interface
- Material 3 design
- Dark, light and system themes
- English and Romanian language support
- Clean and intuitive navigation

## Shizuku Integration

Volt Pulse works with standard Android battery APIs without Shizuku.

Enabling Shizuku unlocks additional battery information on compatible devices, depending on manufacturer firmware and system permissions.

Root access is not required.

## Accuracy and Transparency

Volt Pulse distinguishes between system-reported values, calculated measurements and estimates.

Battery health may exceed 100% when the reported full charge capacity exceeds the design capacity.

Firmware-reported charging power and theoretical charging limits should not be confused with instantaneous USB input power or net battery charging power.

Some battery properties may be unavailable or reported differently depending on the device and manufacturer.

## Tested Devices

- Motorola Edge 30 Fusion – Android 14
- Motorola Moto G75 5G – Android 16

Battery cycle count on the Moto G75 has been verified against the official Android battery information screen.

## Privacy

- No advertisements
- No subscriptions
- No account required
- No analytics or tracking
- No internet connection required for battery monitoring

## Download

Volt Pulse is available completely free of charge.

## Developer

Developed by Adrian Us.

Feedback, bug reports and device compatibility reports are welcome.
