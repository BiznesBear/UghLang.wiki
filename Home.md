> [!NOTE]
> This wiki is under construction. Some of pages can have missing content.

Welcome to the UghLang wiki! Ugh is interpreted language created fully in C# for educational purpose. This wiki is updated before update, so it is not the best source to learn this language.
Wiki created for version 0.1dev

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
Brackets creates new expression which returns somthing (0 by defalut). This can change in the future.

Don't do:
```ugh
print "Hello " + "world!"; # This won't work, because ugh (currently) doesn't know that there's a calculation #
```
Do:
```ugh
print("Hello " + "world!"); # print keyword prints one single value, not a list of them # 
```

