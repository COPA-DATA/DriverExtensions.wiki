To allow a text based configuration of a driver extension, a configuration file may used. This file must be placed in the Files\Driver area of the project. 

![](https://github.com/COPA-DATA/DriverExtensions/blob/master/images/DriverConfigurationFileInFiles.png)

It is important to define the configuration file name in the corresponding GenericNet's assembly settings.

![](https://github.com/COPA-DATA/DriverExtensions/blob/master/images/AssemblySettingsWithConfigurationFile.png)

During loading of the driver extension, the full path to the configuration file is passed to the argument `configFilePath` of the `InitializeAsync` method. The sample here loads the configuration file by using Microsoft's `Microsoft.Extensions.Configuration.Json` library available on NuGet.

```csharp
public Task InitializeAsync(ILogger logger, IValueCallback valueCallback, string configFilePath)
{
  _logger = logger;
  _valueCallback = valueCallback;

  var configurationBuilder = new ConfigurationBuilder()
      .AddJsonFile(configFilePath, optional: true);
  var configuration = configurationBuilder.Build();
  var serverAddress = configuration["MqttServerAddress"] ?? "localhost";

  return Task.CompletedTask;
}

```