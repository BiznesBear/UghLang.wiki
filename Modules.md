# Modules from standard library
* Array
* Convert
* File
* Environment
* String
* Random
* Time
* Math
* List
* Process

[Check refrence here](https://github.com/BiznesBear/UghLang/tree/main/UghLang/Modules)

# Creating own module
## Without attribute
You need to create new C# library project.
Remember to always mark class as static. Example of custom module:
```cs
namespace MyNamespace;
public static class CustomModule 
{
    public const int MyConst = 10;
    public static void MyFun() => Console.WriteLine("Hello, world!");
}
```
### Implementing custom module in the script
```ugh
assembly "path/to/your/dll" as A_CUSTOM;
unsigned module "Custom" as custom from A_CUSTOM;

custom.MyFun();
print custom.MyConst;
```
## With attribute (old way)
```cs
using UghLang.Modules;

[Module("Custom")]
public static class CustomModule 
{
    public const int MyConst = 10;
    public static void MyFun() => Console.WriteLine("Hello, world!");
}
```
### Implementing custom module in the script
```ugh
assembly "path/to/your/dll" as A_CUSTOM;
module "Custom" as custom from A_CUSTOM;

custom.MyFun();
print custom.MyConst;
```

