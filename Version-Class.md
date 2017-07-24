Class to store information about the update version number

## Syntax
```csharp
public class Version 
```

## Constructors
|  | Name          | Description   | 
|------------------|----------- |:-------------:|
|📦| Version()                                 | Initializes a new instance of the Version class |
|📦| Version(string,string,string,string)      | Initializes a new instance of the Version class |
|📦| Version(int,int,int,int)                  | Initializes a new instance of the Version class |
|📦| Version([Version](Version-Class))         | Initializes a new instance of the Version class |

## Methods
|                | Name           | Description   | 
|----------------| -------------  |:-------------:|
|📦| GetMajor()                   | Get Major number |
|📦| GetMinor()                   | Get Minor number |
|📦| GetBuild()                   | Get Build number |
|📦| GetRevision()                | Get Revision number |
|📦| SetMajor()                   | Set Major number |
|📦| SetMinor()                   | Set Minor number |
|📦| SetBuild()                   | Set Build number |
|📦| SetRevision()                | Set Revision number |

## Examples
```csharp
Version v1 = new Version(1,2,3,4);
Version v2 = new Version("1","2","3","4");
Version v3 = new Version(new Version(1,2,3,5));

v1 == v2;      //true
v3 > v1;       //true
```

# Version Information
### .NET Framework
Available since 4.5