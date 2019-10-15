Driver Extensions are .NET Standard 2.0 or .NET Core 2.1 libraries (*.dll) that must be located within the zenon installation. If additional dependencies are used, they must be located in the same directory. You can use a development environment of your choice, in this document we use Visual Studio 2019.

# Create a new .NET Standard 2.0 or .NET Core 2.1 Library

With Visual Studio according project templates are available out of the box.

## Set references to Driver API

All needed types to create a driver extension are located in assembly 
`C:\Program Files (x86)\COPA-DATA\zenon 8.20\DriverFramework\CopaData.Drivers.Contracts.dll`

Hint: Use `$(registry:HKEY_LOCAL_MACHINE\SOFTWARE\COPA-DATA\DataDir@ProgramDir32_8200)DriverFramework\CopaData.Drivers.Contracts.dll` in the Visual Studio project file to target your installation directory independent of your installation.

## Create DriverExtension Class

```csharp
  using CopaData.Drivers.Contracts;
  public class DriverExtension : IDriverExtension
  {
    private ILogger _logger;
    private IValueCallback _valueCallback;

    public Task InitializeAsync(ILogger logger, IValueCallback valueCallback, string configFilePath)
    {
      _logger = logger;
      _valueCallback = valueCallback;

      return Task.CompletedTask;
    }

    public Task ShutdownAsync()
    {
      return Task.CompletedTask;
    }

    public Task<bool> SubscribeAsync(string symbolicAddress)
    {
      return Task.FromResult(true);
    }

    public Task UnsubscribeAsync(string symbolicAddress)
    {
      return Task.CompletedTask;
    }

    public Task ReadAllAsync()
    {
      return Task.CompletedTask;
    }

    public Task<bool> WriteStringAsync(string symbolicAddress, string value, DateTime dateTime, StatusBits status)
    {
      return Task.FromResult(true);
    }

    public Task<bool> WriteNumericAsync(string symbolicAddress, double value, DateTime dateTime, StatusBits status)
    {
      return Task.FromResult(true);
    }
  }
```

# Deployment
Driver Extensions must be located in a sub directory of `C:\Program Files (x86)\COPA-DATA\zenon 8.20\DriverExtensions` folder, for example `C:\Program Files (x86)\COPA-DATA\zenon 8.20\DriverExtensions\MyDriverExtension`.

The folder must contain the Driver Extension assembly (the project previously created) and all dependencies.

## Copy files to DriverExtensions-Folder by using a PostEvent-Step 
Ensure that you have write access rights to folder `C:\Program Files (x86)\COPA-DATA\zenon 8.20\DriverExtensions` (e. g. by starting Visual Studio in Admin-Mode. 

In project properties, add a Post-Build event, here a sample:

`if not exist "$(registry:HKEY_LOCAL_MACHINE\SOFTWARE\COPA-DATA\DataDir@ProgramDir32_8200)DriverExtensions\BasicSample" mkdir "$(registry:HKEY_LOCAL_MACHINE\SOFTWARE\COPA-DATA\DataDir@ProgramDir32_8200)DriverExtensions\BasicSample"
copy /y "$(TargetDir)\*.*" "$(registry:HKEY_LOCAL_MACHINE\SOFTWARE\COPA-DATA\DataDir@ProgramDir32_8200)DriverExtensions\BasicSample"`