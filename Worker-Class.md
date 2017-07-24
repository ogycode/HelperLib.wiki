Class for store all content of *.ini file

## Syntax
```csharp
public static class Worker
```

## Methods
|                | Name           | Description   | 
|----------------| -------------  |:-------------:|
|📦| Archive(string, string)             | Create archive (zip files) |
|📦| Unarchive(string, string)           | Unarchive archive(unzip files) |

## Examples
```csharp
//Zip files in 'C:\\folder\' and save achive to 'C:\\archive.zip'
await Worker.Archive(@"C:\\folder\", @"C:\\archive.zip");

//Unzip files in 'C:\\archive.zip' and save they in 'C:\\folder1\"'
await Worker.Unarchive(@"C:\\archive.zip", @"C:\\folder1\");
```

# Version Information
### .NET Framework
Available since 4.5