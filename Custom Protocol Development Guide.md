# Custom Protocol Development Guide

This guide describes how to implement and integrate a custom download protocol with the `MultithreadDownload` library. If you wish to support protocols beyond the built-in HTTP (e.g., FTP, SFTP, or in-house protocols), this document will walk you through the necessary steps.

## Overview

MultithreadDownload supports protocol extensibility via interfaces `IDownloadService`, `IDownloadContext` and `IDownloadTaskWorkProvider`, along with the `MultiDownload` class constructor that accepts a custom `IDownloadService` and `IDownloadTaskWorkProvider` instances. This pattern allows advanced users to define and inject their own download strategies.

## Project Structure for Protocols

All protocol-specific logic resides in the `Protocols/` directory. Built-in HTTP support is implemented under `HttpDownloadService.cs`, `HttpDownloadContext.cs`, and associated context definitions.

Your custom protocol can follow a similar structure:

```
Protocols/
├── MyCustomService.cs
└── MyCustomContext.cs
```

## Step-by-Step: Creating a Custom Protocol

### 1. Define a Context Class

Create a context class that inherits from `IDownloadContext`. This should contain any metadata your protocol needs (e.g., credentials, server info).

```csharp
public class MyCustomContext : IDownloadContext
{
    public string CustomToken { get; set; }

    public bool IsPropertiesVaild()
    {
        return !string.IsNullOrEmpty(TargetPath) && !string.IsNullOrEmpty(Link);
    }
}
```

### 2. Implement Your Protocol Service

Implement a class that derives from `HttpDownloadService` and provides your protocol logic.

```csharp
public class MyCustomService : IDownloadService
{
	public Result<Stream[]> GetStreams(IDownloadContext downloadContext)
    {
        //Your protocol logic 
    }
	
	public Result<int> DownloadFile(Stream inputStream, Stream outputStream, IDownloadThread downloadThread)
	{
         //Your protocol logic        
	}
	public Result<bool> PostDownloadProcessing(Stream outputStream, DownloadTask task)
    {
		//Your protocol logic 
    }
}
```

### 3. Implement Your Task Work Provider (Unnecessary)

The library has included a work provider to manage the relation between the implement of Download Task  and the Download Service. However, you can define a custom task work provider if you have a more complicating process between them.

To do that, you need to inherit from `IDownloadTaskWorkProvider` and provides your relational logic:

```csharp
public class MyDownloadTaskWorkProvider : IDownloadTaskWorkProvider
{
	public Result<bool> Execute_MainWork(IDownloadService downloadService, DownloadTask task)
	{
		//your code
    }
    
	public Result<Stream> GetTaskFinalStream(IDownloadContext downloadContext);
	{
		//your code
    }
    
	public Result<bool> Execute_FinalizeWork(Stream outStream, IDownloadService downloadService, DownloadTask task)
	{
		//your code
    }
}
```

### 4. Use `MultiDownload` with a Custom Protocol

You must use the advanced constructor of `MultiDownload` to inject your custom service:

```csharp
var myService = new MyProtocolDownloadService();
var workProvider = new DownloadTaskWorkProvider();
// If you want to use your task worker provider, use your own provider class to replace DownloadTaskWorkProvider.
var downloadManager = new MultiDownload(maxParallelTasks: 2, myService, workProvider);
```

You also need to provide at least one download context to start the download process.

```csharp
var context = new MyCustomContext
{
    CustomToken = "123456789",
    TargetPath = "output.txt"
};
downloadManager.AddTask(context);
downloadManager.StartAllocator();
```

## Testing & Debugging

- Ensure your custom context passes validation via `IsPropertiesVaild()`.
- Implement logging if your protocol involves network I/O.
- Test with both small and large files to validate segmenting logic.
- Always handle cancellation and retries gracefully.

## Limitations

- Custom protocols cannot be used with the `DownloadServiceType` enum or the default `DownloadServiceFactory`.
- You must use the `MultiDownload(byte maxParallelTasks, IDownloadService downloadService, IDownloadTaskWorkProvider workProvider)` constructor explicitly.

## Best Practices

- Keep context and service logic decoupled.
- Avoid blocking calls in your `DownloadSegmentAsync`.
- Store temporary segments in a safe path (e.g., `Path.GetTempPath()` and `PathHelper.GetUniqueFileName(directoryPath, fileName)`.
- Document any protocol-specific configuration or dependencies.