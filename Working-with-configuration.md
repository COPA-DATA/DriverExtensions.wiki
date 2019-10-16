To configure a driver extension, configuration files are used. These files must be located in the Files\Driver area of the project

![](https://github.com/CopaDataPM/DriverExtensions/blob/master/images/DriverConfigurationFileInFiles.png)

It is important to define the configuration file name in the corresponding GenericNet's assembly settings.

![](https://github.com/CopaDataPM/DriverExtensions/blob/master/images/AssemblySettingsWithConfigurationFile.png)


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