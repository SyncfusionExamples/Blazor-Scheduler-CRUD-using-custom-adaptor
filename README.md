# How to perform CRUD operations in Blazor Scheduler using Custom Adaptor

This application demonstrates how to perform CRUD operations in the [Blazor Scheduler](https://www.syncfusion.com/scheduler-sdk/blazor-scheduler) using a Custom Adaptor. It showcases implementing custom data-binding logic for Create, Read, Update, and Delete actions, enabling flexible data handling and integration of business logic. The sample serves as a practical guide for managing scheduler events efficiently and building dynamic Blazor applications with advanced data interaction.

## Features

- **Custom adaptor implementation** - Demonstrates how to integrate the Scheduler with custom data services using a custom DataManager adaptor.
- **Custom CRUD operations** - Implements Create, Read, Update, and Delete operations tailored to specific business and backend requirements.
- **Flexible data source integration** - Connects the Scheduler to APIs, databases, or third-party services that do not follow standard adaptor formats.
- **Custom data processing logic** - Enables developers to handle request and response processing according to application-specific needs.
- **Remote appointment management** - Loads, creates, updates, and deletes appointment data through custom service endpoints.
- **Advanced data mapping** - Demonstrates mapping Scheduler event fields to custom backend data models and structures.
- **Seamless data synchronization** - Ensures scheduling data remains synchronized between the Scheduler UI and the server.
- **Extensible architecture** - Provides a foundation for integrating complex business workflows, validation rules, and service layers.
- **Syncfusion DataManager integration** - Showcases how to extend Syncfusion DataManager with a custom adaptor for Scheduler data operations.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`syncfusion-blazor-app.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the (`syncfusion-blazor-app.csproj`) file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Documentation

Refer to the following Syncfusion Blazor Scheduler documentation for more information:

* [Blazor Scheduler Introduction](https://blazor.syncfusion.com/documentation/introduction)
* [Blazor Scheduler Getting Started](https://help.syncfusion.com/scheduler-sdk/blazor/schedule/getting-started-with-server-app)
* [Custom Adaptor Documentation](https://help.syncfusion.com/scheduler-sdk/blazor/schedule/data-binding#custom-binding)

## Support

For more information and support, visit the [Syncfusion Blazor documentation](https://help.syncfusion.com/).