Class to check for program updates

## Syntax
```csharp
public class UpdateClient
```

## Constructors
|               | Name          | Description   | 
|---------------| ------------- |:-------------:|
|📦| UpdateClient(string)      | Initializes a new instance of the UpdateClient class |

## Properties
|               | Name          | Description   | 
|---------------| ------------- |:-------------:|
|📛| Url           | Url address of json file with updated information |

## Methods
|                | Name           | Description   | 
|----------------| -------------  |:-------------:|
|📦| Check([Version](Version-Class)) | Check for new version of the application |
|📦| Deserialize<T>(string)          | Deserializes the resulting json file with information about updates and create  the new instance of the [UpdateItem](UpdateItem-Class) class with information for latest release |
|📦| Serialize(object)               | Serialize instance of the [UpdateItem](UpdateItem-Class) to json string if you create information about latest release |
|📦| Dispose()                       | Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources |

## Events
|               | Name          | Description   | 
|---------------| ------------- |:-------------:|
|⚡| NewVersion    | Occurs when on server the version of app is higher |
|⚡| WebException  | Occurs when any errors with download json information from url |

## Examples
```csharp
using(UpdateClient update = new UpdateClient("https://example.com/update.json"))
{
    update.NewVersion += UpdateNewVersion;
    update.Check(new Version(1,0,0,0));
}

//Occurs when on server the version of app is higher
private void UpdateNewVersion(UpdateItem upd)
{
    //update your application using DownloadClient if you wanna
}
```

# Version Information
### .NET Framework
Available since 4.5