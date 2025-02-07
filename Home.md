> [!NOTE]
> This wiki is under construction. Some of pages may have missing content.

Welcome to the UghLang wiki! Ugh is interpreted language created fully in C# for educational purpose. 
Wiki version: 0.1dev

# Running script
```
ughlang master.ugh
```

### Console arguments
- `--debug` (enters debug mode)
- `--version` (prints version)
- `--info` or `--help` (displays info about the language)
- `--nowarns` (disables warnings)
- `--noload` (prevents AST from being loaded and executed)

## How things work in UghLang
- **Brackets** creates new expression which returns value (null by defalut). The way how ugh parses expressions may change in the future. For example this will print 5 instead of 10: ```print 5+5;```. Right way: ```print(5+5);```
- **:** works similar as **()**. Example: 
```ugh 
fun Five() => return 5;
def CONST: Five();
print CONST;
```

# UGH
![clown](https://github.com/user-attachments/assets/f947d574-a809-4061-90b9-41b27077a6c1)
