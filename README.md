# Blazor DataGrid Bind Complex Data to Grid

## Overview

This sample demonstrates how to bind complex object data to a Syncfusion [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid). Instead of using a collection that contains only primitive properties, the Grid is configured to consume records that contain nested or related objects and display values from those complex structures. This pattern is useful when application data is represented through rich domain models and Grid columns must access values from object hierarchies rather than flat data sources.

## Key Features

- Demonstrates binding complex object data to a Syncfusion Blazor DataGrid.
- Shows how Grid columns can display values originating from nested object structures.
- Uses a dedicated data source defined within the project to populate Grid records.
- Provides a reference implementation for displaying non-flat business models inside a Grid.
- Demonstrates DataGrid rendering with object-based data rather than simple primitive collections.
- Includes supporting model and data-generation classes used by the sample.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`BindComplexDataToGrid.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `BindComplexDataToGrid.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Support and feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- For official documentation related to complex data binding in the DataGrid, see https://help.syncfusion.com/grid-sdk/blazor/data-grid/column-rendering#complex-data-generation

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
