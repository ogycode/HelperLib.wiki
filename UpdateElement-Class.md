Class for store information about update (version number, title, changenote etc.)

## Syntax
```csharp
public class UpdateElement 
```

## Constructors
|               | Name          | Description   | 
|---------------| ------------- |:-------------:|
|📦| UpdateElement ()      | Initializes a new instance of the UpdateElement class |

## Methods
|                | Name           | Description   | 
|----------------| -------------  |:-------------:|
|📦| GetTitle()                   | Get title of update |
|📦| GetChangeNote()              | Get changenote of update |
|📦| GetVersionNumber()           | Get [Version](Version-Class) of update |
|📦| GetEXE()                     | Get url to setup.exe|
|📦| GetZIP()                     | Get url to zip archive with files of update |
|📦| GetDate()                    | Get date when update created |
|📦| GetGUID()                    | Get guid of update |
|📦| SetTitle()                   | Set title of update |
|📦| SetChangeNote()              | Set changenote of update |
|📦| SetVersionNumber()           | Set [Version](Version-Class) of update |
|📦| SetEXE()                     | Set url to setup.exe|
|📦| SetZIP()                     | Set url to zip archive with files of update |
|📦| SetDate()                    | Set date when update created |
|📦| SetGUID()                    | Set new guid of update |
|📦| SetGUID(string)              | Set guid of update |

# Version Information
### .NET Framework
Available since 4.5