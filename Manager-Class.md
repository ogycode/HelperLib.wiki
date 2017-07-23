Class fo work with localization of application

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
|📛| Current           | Current [Language](Language-Class)|
|📛| Path              | Path to file with locales |
|📛| AvailableLanguages| List<[Language](Language-Class)> of available languages in locale file |

## Methods
|                | Name           | Description   | 
|----------------| -------------  |:-------------:|
|📦| Load()                            | Loading locales from file |
|📦| UpdateAvailableLanguages()        | Update List<[Language](Language-Class)> of available languages in locale file |
|📦| SetCurrent(string)                | Setup current [Language](Language-Class) by code|
|📦| Keys()                            | Return all keys in [Language](Language-Class)|
|📦| GetValueByLanguage(string,string) | Return value by [Language](Language-Class) name and key of the value |
|📦| AddKey(string)                    | Adding key in all [Language](Language-Class)s in AvailableLanguages |
|📦| EditKey(string,string,string)     | Edit a value by [Language](Language-Class) name and key of value|
|📦| AddLocale(string,string)          | Add new [Language](Language-Class) by name and code |
|📦| RemoveKey(string)                 | Remove a key from all [Language](Language-Class)s in AvailableLanguages |
|📦| RemoveLocale(string)              | Remove [Language](Language-Class) by name |
|📦| RenameLocale(string,string)       | Renane [Language](Language-Class) by name |
|📦| Save()                            | Save locales data to file|

## Events
|               | Name          | Description   | 
|---------------| ------------- |:-------------:|
|⚡| LanguageChanged  | Occurs when current [Language](Language-Class) was change |
|⚡| LoadError        | Occurs when can not load a file of locales |

## Examples
App.xaml.cs like example or in other entry point of your app
```csharp
Manager Lang = new Manager("locales.ini");
Lang.Load();                         //1
Lang.SetCurrent("en-us");            //2

/*
* 1. Always need load data
* 2. And setting current (ex. from settings)
*/
```
Any *.cs file when need localization string
```csharp
private void SetLocaleWpf()
{
    tbExample.Text = App.Lang["Example"];
    tbExample2.Text = App.Lang["ExmapleTwo"];
}
```

# Version Information
### .NET Framework
Available since 4.5