# Blazor Linear Gauge Getting Started

A comprehensive example demonstrating how to create and configure the [Blazor Linear Gauge](https://www.syncfusion.com/blazor-components/blazor-linear-gauge) component in a Blazor Server application.

## Overview

This sample project showcases the core functionality of the Blazor Linear Gauge component within a modern Blazor Server application. Linear gauges are ideal for displaying single values within a defined range and are commonly used for metrics like temperature, pressure, speed, or progress indicators.

The example includes a fully functional temperature gauge that demonstrates:

- **Axis Configuration**: Setting minimum and maximum values with custom label formatting
- **Pointer Management**: Displaying a pointer at a specific value  
- **Range Visualization**: Using multiple color-coded ranges to represent different states
- **Interactive Layout**: Responsive gauge rendering within a Blazor component

## Features

- **Add Interactivity**: Bind the pointer value to user input or real-time data
- **Integrate Real Data**: Connect to APIs or databases for live metrics
- **Create Dashboards**: Combine multiple gauges for comprehensive monitoring
- **Explore Other Gauges**: Try Circular Gauge or Radial Gauge components
- **Customize Styling**: Adjust colors, fonts, and sizes to match your brand
- **Add Animation**: Implement smooth transitions for value changes

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`LinearGaugeSample.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `LinearGaugeSample.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## References

**Documentation**: https://help.syncfusion.com/chart-sdk/blazor/linear-gauge/getting-started-with-server-app

**Online examples**: https://blazor.syncfusion.com/demos/linear-gauge/default-functionalities?theme=fluent2
