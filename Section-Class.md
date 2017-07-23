Class for store information about single section from *.ini file

## Syntax
```csharp
public class Section
```

## Constructors
|               | Name          | Description   | 
|---------------| ------------- |:-------------:|
|📦| Section ()            | Initializes a new instance of the Section class, root section |
|📦| Section (string)      | Initializes a new instance of the Section class, concrete section with name |

## Properties
|               | Name          | Description   | 
|---------------| ------------- |:-------------:|
|📛| Name              | Name of section|
|📛| IsRoot            | Show if this section is root - do not have name |

## Methods
|                | Name           | Description   | 
|----------------| -------------  |:-------------:|
|📦| Read<T>(string)                   | Read value by key with converting this value to T type |
|📦| Add(string, object)               | Add value to section |
|📦| Remove(string)                    | Remove value from section |
|📦| SetName(string)                   | Setup name for section |
|📦| GetContent()                      | Content of section in the form of Dictionary<string, object> |
|📦| GetPureContent()                  | Content of section in the form of Dictionary<string, object>|

# Version Information
### .NET Framework
Available since 4.5