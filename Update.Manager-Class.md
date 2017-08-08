Class fo work with update of application

## Syntax
```csharp
public class Manager
```

## Constructors
|               | Name          | Description   | 
|---------------| ------------- |:-------------:|
|📦| Manager (string)      | Initializes a new instance of the Manager class |

## Properties
|               | Name          | Description   | 
|---------------| ------------- |:-------------:|
|📛| Elements          | List with all versions of app|
|📛| Last              | Newest update |
|📛| Url               | Url to *.ini file with update info |

## Methods
|                | Name           | Description   | 
|----------------| -------------  |:-------------:|
|📦| LoadFromWeb()                              | Load information about versions from web |
|📦| LoadFromPath()                             | Load information about versions from path, Edit mode is enabled |
|📦| IsAvailable([Version](Version-Class))      | Compares your version with the newest|
|📦| IsAvailable(System.Version)                | Compares your version with the newest|
|📦| IsAvailable(int,int,int,int)               | Compares your version with the newest|
|📦| AddElement()                               | Add new update to *.ini file|
|📦| RemoveElement([UpdateElement](UpdateElement-Class))  | Remove update from *.ini file by [UpdateElement](UpdateElement-Class) |
|📦| RemoveElement([Version](Version-Class))              | Remove update from *.ini file by [Version](Version-Class)|
|📦| RemoveElement(string)                                | Remove update from *.ini file by guid|
|📦| Save()                                     | Save changes to *.ini file |
|📦| Close()                                    | Close 'stream' |

## Events
|               | Name          | Description   | 
|---------------| ------------- |:-------------:|
|⚡| LoadError        | Occurs when file can not load |
|⚡| DataLoaded       | Occurs when data of update was loaded |
|⚡| WebException     | Occurs when any exception by WebClient |

## Examples
```csharp
//TODO
```

# Version Information
### .NET Framework
Available since 4.5