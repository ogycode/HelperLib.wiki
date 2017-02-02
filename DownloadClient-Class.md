Download update files

## Syntax
```csharp
public class DownloadClient
```

## Constructors
|               | Name          | Description   | 
|---------------| ------------- |:-------------:|
|📦| DownloadClient(List<string>,string)      | Initializes a new instance of the DownloadClient class |

## Methods
|                | Name           | Description   | 
|----------------| -------------  |:-------------:|
|📦| Start()| Start download all files from list |
|📦| DownloadFile(string, string)| Download single file |
|📦| Dispose()|  Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources |

## Events
|               | Name          | Description   | 
|---------------| ------------- |:-------------:|
|⚡| DownloadProgress | Occurs when download progress was changed |
|⚡| DownloadCompleted| Occurs when download all files is completed |

## Examples
```csharp
using(DownloadClient dc = new DownloadClient(Files, "C:\\temp")
{
     dc.DownloadProgress += DcDownloadProgress;
     dc.DownloadCompleted += DcDownloadCompleted;
     dc.Start();
}
    
//Occurs when download progress was changed
private void DcDownloadProgress(string name, int perc, double speed)
{
     textBlockSpeed.Text = $"{speed.ToString("0")} Kb/s";
     progressBar.Value = perc;
     textBlockFileName.Text = name;
}

//Occurs when download all files is completed
private void DcDownloadCompleted()
{
     progressBar.IsIndeterminate = true;
     textBlockSpeed.Text = "Completed";
}
```

# Version Information
### .NET Framework
Available since 4.5