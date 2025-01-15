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

[Check functions here](https://github.com/BiznesBear/UghLang/tree/main/UghLang/Modules)

# Creating own module
## With attribute
You need to create new C# library project and add UghLang.dll to dependencies.
 Remember to always mark class as static. Example of custom module:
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
unsealed module "Custom" as custom from A_CUSTOM;

custom.MyFun();
print custom.MyConst;
```
