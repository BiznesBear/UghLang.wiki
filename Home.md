Welcome to the UghLang wiki! Ugh is interpreted language 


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

## How brackets work in UghLang
Brackets creates new expression which returns somthing (0 by defalut).

Don't do:
```ugh
print "Hello " + "world!" # This won't work, because ugh (currently) doesn't know that there's a calculation #
```
Do:
```ugh
print("Hello " + "world!") # print keyword prints one single value, not a list of them # 
```

