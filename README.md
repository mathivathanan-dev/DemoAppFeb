# WPF Localization Using Resource Files

## Project Description
This project demonstrates localization in a WPF application using `.resx` resource files. It supports multiple languages such as English, Tamil, and Hindi.

## Technologies Used
- C#
- WPF (Windows Presentation Foundation)
- XAML
- .NET
- Resource Files (.resx)

## Languages Supported
- English (en-US)
- Tamil (ta-IN)
- Hindi (hi-IN)

## Project Structure
```text
DemoAppFeb
│
├── Properties
│   ├── Resources.resx
│   ├── Resources.ta-IN.resx
│   └── Resources.hi-IN.resx
│
├── App.xaml
├── App.xaml.cs
├── MainWindow.xaml
└── MainWindow.xaml.cs
```

## Features
- Multiple language support.
- Centralized resource management.
- Easy translation using resource files.
- Culture-based language selection.
- Separation of UI text from application logic.

## Implementation
1. Create a WPF application.
2. Add resource files for English, Tamil, and Hindi.
3. Add translated key-value pairs.
4. Configure resource access as Public.
5. Set the culture using `CultureInfo`.
6. Access localized values in XAML using `x:Static`.

## Culture Configuration
```csharp
CultureInfo culture = new CultureInfo("ta-IN");

Thread.CurrentThread.CurrentCulture = culture;
Thread.CurrentThread.CurrentUICulture = culture;
```

## How to Run
1. Open the project in Visual Studio.
2. Build the solution.
3. Run the application using F5.
4. The application displays text based on the selected culture.

## Conclusion
WPF localization using resource files makes applications multilingual, maintainable, and user-friendly. It allows developers to support different languages without changing the main application code.
