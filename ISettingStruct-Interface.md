Interface for saving custom struct and classes to register

## Syntax
```csharp
public interface ISettingStruct
```

## Methods
|               | Name          | Description   | 
|---------------| ------------- |:-------------:|
|📦| GetValue()       | Return all fields as string |
|📦| SetValue(string) | Setting fields from input string |

## Examples
How to create custom struct
```csharp
public class TestStruct : ISettingStruct
{
    public int a, b, c, g;
        
    public TestStruct(){}
    public TestStruct(string str) => SetValue(str); 
 
    public string GetValue() => return $"{a}|{b}|{c}|{g}"; 
    public void SetValue(string value)
    {
        var str = value.Split('|');

        a = Convert<int>(str[0]);
        b = Convert<int>(str[1]);
        c = Convert<int>(str[2]);
        g = Convert<int>(str[3]);
    }
}
```
How to use custom struct
```csharp
using(RegSettings rgs = new RegSettings("Your app name"))
{
    //set
    rgs["custom"] = new TestStruct();
    //get
    TestStruct tStruct = rgs.GetValue<TestStruct>("custom");
}
```

# Version Information
### .NET Framework
Available since 4.5