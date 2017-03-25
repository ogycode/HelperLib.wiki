Class for working with app's settings

## Syntax
```csharp
public class RegSettings
```

## Constructors
| |  Name          | Description   | 
|------------------|----------- |:-------------:|
|📦| RegSettings(string)      | Initializes a new instance of the RegSettings class |

## Properties
|                  | Name          | Description   | 
|------------------| ------------- |:-------------:|
|📛| AppName       | Gets or sets the application name |

## Methods
|                | Name          | Description   | 
|----------------| ------------- |:-------------:|
|📦| DeleteValue(string)      | Remove setting from settings and register |
|📦| GetValue<T>(string)      | Return setting by name |
|📦| GetValue<T>(string, T)   | Return setting by name or if not contains create defaul setting |
|📦| SetValue<T>(string, T)   | Edit conatains setting or add new |
|📦| Clear()                  | Clear all settings |
|📦| Dispose()                | Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources |
|📦| GetEnumerator()          | Returns an enumerator that iterates through a collection |

## Examples
```csharp
using(RegSettings rgs = new RegSettings("Your app name"))
{
    //set
    rgs["text"] = "Hello World!";
    rgs["number"] = 48;
    rgs["number 2"] = 4.8;
    //get
    int i = rgs.GetValue<int>("number");
    string s = rgs.GetValue<string>("text");
    double d = rgs.GetValue<double>("number 2");
    //get or create default
    float f = rgs.GetValue<float>("number 3", 4.8f);
}
```

# Version Information
### .NET Framework
Available since 4.5