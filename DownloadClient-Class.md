Class for download files (single and multiple)

## Syntax
```csharp
public class DownloadClient
```

## Constructors
|               | Name          | Description   | 
|---------------| ------------- |:-------------:|
|📦| DownloadClient()                         | Initializes a new instance of the DownloadClient class |
|📦| DownloadClient(List<string>,string)      | Initializes a new instance of the DownloadClient class |

## Methods
|                | Name           | Description   | 
|----------------| -------------  |:-------------:|
|📦| Start()                         | Start download all files from list |
|📦| DownloadFile(string, string)    | Download single file |
|📦| Close()                         | Dispose and close object of [DownloadClient](DownloadClient-Class) |

## Events
|               | Name          | Description   | 
|---------------| ------------- |:-------------:|
|⚡| DownloadProgress | Occurs when download progress was changed |
|⚡| DownloadCompleted| Occurs when download all files is completed |
|⚡| WebException|      Occurs when there are exceptions by WebClient |

## Examples
```csharp
//TODO
```

# Version Information
### .NET Framework
Available since 4.5