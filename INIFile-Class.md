Class fo work with *.ini files (ini-parser if simply)

## Syntax
```csharp
public class INIFile
```

## Constructors
|               | Name          | Description   | 
|---------------| ------------- |:-------------:|
|📦| INIFile(string)                             | Initializes a new instance of the INIFile class |
|📦| INIFile(string,string,string)               | Initializes a new instance of the INIFile class |
|📦| INIFile(string,string,string,string,string) | Initializes a new instance of the INIFile class |

## Properties
|               | Name          | Description   | 
|---------------| ------------- |:-------------:|
|📛| Separator         | Separate Key and Value in [Section](Section-Class)|
|📛| Comment           | Char for show commentaries |
|📛| Path              | Path to *.ini file |
|📛| LeftBracket       | Char of left bracket |
|📛| RightBracket      | Char of right bracket |
|📛| Sections          | List fo all [Section](Section-Class)s |

## Methods
|                | Name           | Description   | 
|----------------| -------------  |:-------------:|
|📦| Read<T>(string)                   | Read value from file with converting to T type |
|📦| Write(string, object)             | Write value by key to content of file |
|📦| Remove(string key)                | Remove key from file |
|📦| RemoveSection(string)             | Remove [Section](Section-Class) from content of file|
|📦| ToDictionary()                    | Convert file to Dictionary<string, object> |
|📦| Save()                            |  Save all changes to file |
|📦| GetDictionary(string)                                      | Get converted *.ini file to Dictionary<string, object>|
|📦| GetDictionary(string,string,string)                        | Get converted *.ini file to Dictionary<string, object>|
|📦| GetDictionary(string,string,string,string,string)          | Get converted *.ini file to Dictionary<string, object>|
|📦| GetDictionaryText(string)                                  | Get converted *.ini text to Dictionary<string, object> |
|📦| GetDictionaryText(string,string,string)                    | Get converted *.ini text to Dictionary<string, object> |
|📦| GetDictionaryText(string,string,string,string,string)      | Get converted *.ini text to Dictionary<string, object> |

## Events
|               | Name          | Description   | 
|---------------| ------------- |:-------------:|
|⚡| IsNotFound       | Occurs when class can not find file, key, [Section](Section-Class) |
|⚡| SaveException    | Occurs when class can not save file right |

## Examples
```csharp
/* File.ini before
  *
  *   simpleText = hello
  *   simpleInt = 4 
  *   key = value
  *
  *   [sectionForRemove]
  *   simpleText = hello
  *
  *   [sectionForEdit]
  *   simpleText = hello
  *   simpleInt = 8 
  *   key = value
  *
*/

INIFile file = new INIFile("File.ini");
int a = file.Read<int>("simpleInt");                    //a = 4
int b = file.Read<int>("sectionForEdit.simpleInt");     //b = 8

/*  Equals
  * int a = file.Root["simpleInt"];
  * int b = file["sectionForEdit"]["simpleInt"];
*/

file.Write("simpleInt", b);
file.Write("sectionForEdit.simpleInt", a);

/*  Equals
  * file.Root["simpleInt"] = b;
  * file["sectionForEdit"]["simpleInt"] = a;
*/

file.RemoveSection("sectionForRemove");    //Remove section by name sectionForRemove

file.Remove("key");                        //Remove key from Root section
file.Remove("sectionForEdit.key");         //Remove from sectionForEdit section

/*  Equals
  * file.["sectionForEdit"].Remove("key");
*/

file.Save();                              //Save all changes


/* File.ini after
  *
  *   simpleText = hello
  *   simpleInt = 8 
  *
  *   [sectionForEdit]
  *   simpleText = hello
  *   simpleInt = 4 
  *
*/
```

# Version Information
### .NET Framework
Available since 4.5