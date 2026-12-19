# Sys Revive

### Windows System Analysis, Diagnostics & Optimization

**Understand your PC. Identify bottlenecks. Improve responsiveness.**

Sys Revive is a Windows system maintenance and optimization utility designed to identify performance bottlenecks, analyze hardware health, manage background activity, and optimize selected Windows settings.

Built with a focus on older computers and systems with limited hardware resources, Sys Revive combines system diagnostics, resource monitoring, and user-controlled optimization in one application.

---

## Overview

A computer can become sluggish for several reasons, including excessive background activity, memory pressure, unnecessary startup applications, storage-related bottlenecks, and inefficient system configurations.

Sys Revive helps identify these issues instead of relying on generic optimization routines.

It provides detailed system analysis, hardware health indicators, optimization recommendations, and performance comparisons to help users understand their PC's condition and make informed decisions.

## Features

### 1. System Optimization

Multiple optimization modes provide different levels of control:

- **Automatic Mode:** Applies recommended optimization steps automatically.
- **Custom Mode:** Allows users to review and select individual optimization actions.
- **Boost Mode:** Applies temporary performance-focused settings.

Optimization options include:

- Windows power plan adjustments.
- Startup application management.
- Background process management.
- Unnecessary visual effects reduction.
- Fast Startup configuration.
- Page file management.
- Temporary file cleanup.
- Drive maintenance.
- Large file management.
- Installed application management.

### 2. Performance Bottleneck Diagnosis

An analytical engine that examines system activity to identify potential causes of sluggishness.

It evaluates and correlates:

- CPU utilization and frequency.
- Physical memory availability.
- Memory commitment and paging.
- Disk activity and response latency.
- Background process activity.
- Application crashes and system events.
- Windows boot performance.

The objective is to identify actual resource-related bottlenecks rather than simply recommending generic cleanup.

### 3. Hardware Health

Examines available Windows hardware health indicators and categorizes components into four statuses:

- Healthy
- Warning
- Critical
- Unknown

Hardware assessment covers:

- Storage drives and available health indicators.
- Memory.
- Processor.
- Graphics.
- Battery.
- Cooling.
- Power supply symptoms.

It also provides supporting observations, evidence, and recommendations.

**Note:** These are software-accessible health indicators, not a substitute for physical hardware testing. Some readings may be unavailable depending on hardware and system permissions.

### 4. Memory Pressure Analysis

Examines memory utilization and related system conditions to help identify memory-related performance limitations.

### 5. Background Task Analysis

Identifies resource-intensive processes and evaluates their CPU, memory, and disk activity.

Helps distinguish between normal Windows processes, resource-intensive applications, and potential background bottlenecks.

### 6. Startup Management

Analyzes applications configured to launch with Windows.

Startup entries are categorized into:

- **Protected:** Essential drivers, security software, runtimes, and Windows components.
- **Suggested:** Applications that generally do not need to launch automatically.
- **Review:** Unrecognized or potentially necessary entries that require user attention.

Startup impact is also estimated to help users understand the potential effect on boot time and background resource consumption.

### 7. Before & After Performance Benchmarking

Measures system performance before and after optimization.

Measurements include:

- CPU load.
- Memory utilization.
- Free memory.
- Committed memory.
- Page file usage.
- Disk activity.
- Disk response time.
- Running processes.
- Enabled startup entries.
- System drive free space.
- Windows boot time.

Measurements use averaged samples to reduce the influence of individual readings.

Users can compare results and review recorded optimization activity.

### 8. Storage Management

Scans personal folders for large files and helps users identify files that may no longer be needed.

Selected files are moved to the Windows Recycle Bin rather than being permanently deleted.

### 9. Installed Programs Management

Lists installed applications and Microsoft Store apps, helping users identify unnecessary software.

Important system components, drivers, security software, and required runtimes are protected from selection.

### 10. System Repair & History

Additional utilities include:

- Access to Windows System File Checker (SFC).
- Access to DISM system image repair.
- Optimization change history.
- Available restoration of recorded reversible changes.
- Windows boot-time history.

---

## Download & Installation

Sys Revive is distributed as a standalone Windows executable.

1. Visit the [Releases](../../releases) page.
2. Download the latest Sys Revive `.exe` file.
3. Open the downloaded executable.
4. Allow administrator permissions when prompted.
5. Start analyzing and optimizing your system.

**No separate Python installation or manual dependency setup is required when using the prebuilt executable.**

### System Requirements

| Requirement | Specification |
|---|---|
| Operating System | Windows 10 / Windows 11 |
| Architecture | 64-bit |
| Application Format | Standalone `.exe` |
| Permissions | Administrator privileges recommended |
| Internet Connection | Not generally required for local system analysis |

Some hardware readings and system-level operations depend on Windows exposing the relevant information and permissions.

---

## Safety & User Control

Sys Revive is designed with user control and transparency in mind.

- Essential Windows components and hardware drivers are protected by the classification system.
- Optimization actions are reviewed and categorized before application.
- Custom optimization provides control over individual actions.
- Reversible changes are recorded in the application's history.
- Selected reversible changes can be restored.
- Application removal and file cleanup actions display confirmation warnings.

**Important:** Not every operation is reversible. Uninstalled applications and closed processes cannot be restored through the undo history. Review selected actions before confirming them.

---

## Compatibility

Sys Revive is currently designed for 64-bit Windows 10 and Windows 11 systems.

It is particularly intended to help users understand and manage performance limitations on older computers and systems with constrained hardware resources.

---

## Technology

Developed using:

- Python
- Tkinter / ttk
- Windows Registry interfaces
- Windows PowerShell
- Windows Management Instrumentation (WMI) and CIM
- Windows system utilities

---

## Developer

**Kapil Jatav**

Diploma in Computer Science & Engineering

**Project:** Sys Revive  
**Version:** 1.2.2

© 2026 Kapil Jatav. All rights reserved.
