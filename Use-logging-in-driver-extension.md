For debugging and support purposes an adequate logging increases traceability and reduces the time of troubleshooting.

For that reason, the InitializeAsync-Method passes an argument to a ILogger interface that allows add log entries to the zenon logging system.

```csharp
  private ILogger _logger;
  private IValueCallback _valueCallback;

  public Task InitializeAsync(ILogger logger, IValueCallback valueCallback, string configFilePath)
  {
    _logger = logger;
    _valueCallback = valueCallback;

    // Write Hello World to zenon Logging.
    _logger.Info("Hello World!");

    return Task.CompletedTask;
  }
```

 By using Diagnosis Viewer, by enabling module "Driver" for GenericNet client, logging messages are shown. There are also log messages created, if the driver extension cannot be loaded for whatever reason.

```csharp

namespace CopaData.Drivers.Contracts
{
  public interface ILogger
  {
    void Error(string message);
    void Info(string message);
    void Warn(string message);
    void Debug(string message);
    void DeepDebug(string message);
  }
}

```