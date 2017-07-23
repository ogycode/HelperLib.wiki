Class for store all content of *.ini file

## Syntax
```csharp
public class Content
```

## Constructors
|               | Name          | Description   | 
|---------------| ------------- |:-------------:|
|📦| Manager (string)      | Initializes a new instance of the Content class |

## Properties
|               | Name          | Description   | 
|---------------| ------------- |:-------------:|
|📛| Sections          | List with all [Section](Section-Class)s in opened *.ini file|
|📛| Root              | Root  [Section](Section-Class), section without name|

## Methods
|                | Name           | Description   | 
|----------------| -------------  |:-------------:|
|📦| Write(string, object)             | Write value by key to content of file |
|📦| RemoveKey(string)                 | Remove key from content of file |
|📦| RemoveSection(string)             | Remove [Section](Section-Class) from content of file|
|📦| Read<T>(string)                   | Read value from content of file with converting to T type |
|📦| ContainsKeyFile(string)           | Indicates the presence of a key in file |
|📦| ContainsKeySection(string, string)| Indicates the presence of a key in concrete [Section](Section-Class)|
|📦| GetSection(string)                | Return [Section](Section-Class) by name |
|📦| ToDictionary()                    | Convert all content of file to Dictionary<string, object> |

# Version Information
### .NET Framework
Available since 4.5