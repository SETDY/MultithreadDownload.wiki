# Architecture


This document provides a comprehensive overview of the  MultithreadDownload library's architectural design. It explains the key  components and their interactions, focusing on how the system achieves  efficient parallel downloading through multithreading.  For installation  instructions, see [Installation and Setup]().

## System Overview

MultithreadDownload is built around a modular architecture that separates concerns between  task management, protocol implementation, and thread coordination.  The  system employs a layered design that allows for protocol extensibility  while maintaining a consistent interface for client applications.

![Untitled Diagram.drawio](C:\Users\DengYang\Downloads\Untitled Diagram.drawio.svg)

## Key Components

### 1. MultiDownload Manager

The `MultiDownload` class serves as the primary entry point for the library. It provides a  facade pattern for interacting with the underlying components and  manages the lifecycle of download tasks.

![MultiDownload Class](C:\Users\DengYang\Downloads\MultiDownload Class.svg)

The MultiDownload Manager:

- Controls the maximum number of parallel tasks
- Propagates events from the underlying scheduler
- Manages the download service instance
- Provides task management methods (add, pause, resume, cancel)

### 2. Task Management System

The task management system consists of several components that work together to create, schedule, and execute download tasks.

![Untitled Diagram.drawio(1)](C:\Users\DengYang\Downloads\Untitled Diagram.drawio(1).svg)

#### Download Task

The `DownloadTask` class represents a single download operation. It contains:

- Unique task identifier
- Current state (Waiting, Running, Completed, Cancelled)
- Download context with URL and file information
- Thread manager for handling parallel downloads
- Speed monitor for tracking download speeds

#### Download Context

The `IDownloadContext` interface and its implementations (such as `HttpDownloadContext`) provide metadata about the download:

- Target file path
- Source URL
- Range positions for segment downloads
- Validation methods

### 3. Protocol Service Layer

The protocol service layer provides an abstraction for different download  protocols. Currently, HTTP is the only implemented protocol, but the  architecture is designed to support FTP and BitTorrent in the future.

![Untitled Diagram.drawio(2)](C:\Users\DengYang\Downloads\Untitled Diagram.drawio(2).svg)

The current implementation provides HTTP download capabilities with:

- Range request support for segmented downloads
- Retry mechanisms for failed downloads
- Stream-based download operations

### 4. Threading Model

The threading model is responsible for managing multiple download threads for parallel downloading of file segments.The threading model:

- Divides the file into segments based on the maximum thread count
- Creates and manages multiple download threads
- Tracks progress and completion status of each thread
- Coordinates with the file segmentation utilities

## Download Process Flow

The following sequence diagram illustrates how these components interact during a typical download operation:

> The diagram has been simplified that some processes and classes. For example validate parameter and  HttpNetworkHelper has been ignore in the diagram as its readability.

```mermaid
sequenceDiagram
    participant User
    participant MultiDownload
    participant HttpDownloadContext
    participant IDownloadTaskScheduler
    participant DownloadTask
   	participant IDownloadThreadManager
    participant IDownloadTaskWorkProvider
    participant IDownloadService
    participant FileSegmentHelper

    User->>HttpDownloadContext: GetDownloadContext()
    HttpDownloadContext-->>User: return context
    User->>MultiDownload: AddTask(context)
    MultiDownload->>IDownloadTaskScheduler: AddTask(context)
    User->>MultiDownload: StartAllocator()
    IDownloadTaskScheduler->>DownloadTask: Start download for the whole task
   	IDownloadTaskScheduler-->>MultiDownload: event TaskQueueProgressChanged
	MultiDownload-->>User: event TaskQueueProgressChanged
    DownloadTask->>IDownloadThreadManager: Start download for each of threads
    IDownloadThreadManager->>IDownloadTaskWorkProvider: Download each of file segements
    IDownloadTaskWorkProvider->>IDownloadService: Request and get the data from the ur
    IDownloadService->>IDownloadTaskWorkProvider: Download each file segement
	IDownloadService-->>IDownloadThreadManager: Notify a download process complete
	IDownloadThreadManager-->IDownloadThreadManager: Repeat to wait all thread complete process
	IDownloadThreadManager->>DownloadTask: Notify all thread complete
    DownloadTask->>IDownloadTaskWorkProvider: Combine file segements
    IDownloadTaskWorkProvider->>IDownloadService: PostDownloadProcessing()
	IDownloadService->>FileSegmentHelper: Combine file segements into a final file
    FileSegmentHelper-->>IDownloadService: return combination result
    IDownloadService->>IDownloadTaskWorkProvider: return post download processing result
    IDownloadTaskWorkProvider->>DownloadTask: Notify download cpmplete
    DownloadTask-->>IDownloadTaskScheduler: Notify a task has completed download
	IDownloadTaskScheduler-->MultiDownload: TasksProgressCompleted event
    MultiDownload-->>User: TasksProgressCompleted event
```

## Error Handling and Progress Monitoring

The system implements comprehensive error handling and progress monitoring through:

1. **Result Pattern**: Methods return a `Result<T>` object that encapsulates success/failure states and error messages
2. **Event-based Progress Updates**: Events like `TaskQueueProgressChanged` and `SpeedUpdated` provide real-time progress information
3. **State Management**: Tasks maintain state information (Waiting, Running, Completed, Cancelled)Extensibility Points

The architecture is designed with extensibility in mind:

1. **Protocol Extensions**: New download protocols can be added by implementing the `IDownloadService` interface and adding a corresponding enum to `DownloadServiceType`
2. **Custom Task Work**: The `IDownloadTaskWorkProvider` interface allows for customization of how tasks are executed
3. **Thread Management**: Custom thread management can be implemented through the `IDownloadThreadManager` interface

## Connection with Client Applications

Client applications interact with the MultithreadDownload library primarily through the `MultiDownload` class:A typical usage flow involves:

1. Creating a download context with file information
2. Adding the task to the MultiDownload manager
3. Starting the allocator to begin downloads
4. Optionally monitoring progress via events
5. Managing tasks (pause, resume, cancel) as needed