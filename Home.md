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
- `--onlyload` (prevents AST from being executed)

## How things work in UghLang
- **Brackets** creates new expression which returns value (null by defalut). The way how ugh parses expressions may change in the future. For example this will print 5 instead of 10: ```print 5+5;```. Right way: ```print(5+5);```. But in new version print parses expression automaticlly so both options will work as well. But this still won't work: ```MyFun(5+5, 10+10); ```. Version for now ```MyFun:(5+5), (10+10); ``` 
    
- **Colon** works similar as **brackets**. Example: 
```ugh 
fun Num(num) => return num;
def CONST: Num(5);
print CONST; # Will print 5 #
print Num: 10; # Will print 10 #
```

# UGH
![clown](https://github.com/user-attachments/assets/f947d574-a809-4061-90b9-41b27077a6c1)
