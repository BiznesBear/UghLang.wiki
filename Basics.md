### Keywords list
- print
- input
- free
- true
- false
- fun
- break
- return 
- if
- else
- elif
- not
- repeat
- while
- foreach
- insert
- local
- assembly
- module 
- as
- from
- const
- unsigned
- null
- def

### Print and input
```ugh
print "Hello, world!";
input "Enter your name: "; 
```

### Declaring variable and releasing resources 
```ugh
myVar = 5;
print "myVar equals " + myVar;
free myVar;
```

### Math operations
```ugh
myVar = 5; # Set #
myVar + 5; myVar += 5;# Add #
myVar - 5; myVar -= 5;# Subtract #
myVar * 5; myVar *= 5;# Multiply #
myVar / 5; myVar /= 5;# Divide #
myVar % 5; myVar %= 5;# Rest of divide #
myVar ** 2; # Power #
myVar // 2; # Square root #

# PI number #
pi = π; # PI number is aviable also in Math module as `PI` #
```

### If, else, elif, not
```ugh
if(5 > 3){
    print "5 is higher than 3";
}
elif(5 == 3){
    print "5 equals 3";
}
elif(not(5 != 3)){
    print "5 is 3";
}   
else {
    print "5 is lower than 3";
}
```

### Repeat
Repeats somthing X times and always changes i variable by 1 or -1.

```ugh
# Basic repeat #
repeat 0, 10 { # This loop will repeat 10 times #
    print "Hello";
}

# Counts from 0 to 10 #
repeat 0, 10, i {
    print i;
}

# Reversed repeat. Counts from 10 to 0 #
repeat 10, 0, i {
    print i;
}
```

### While
```ugh
myVar = 0;
while(myVar < 10) {
    myVar + 1;
    print myVar;
}
```

### Foreach and arrays
```ugh
myArray = [3]; # Creating empty array with 3 buffer size #
myArray = { "foo", "somthing", "trash" }; # Quick array initialization #

foreach item, myArray {
    print item;
}
```

### Fun, return
Remember that every name in UghLang is variable. There's no exception for functions.
```ugh
fun Hello(){
    return "Hello";
}

Hello();
print(Hello + " world!"); # Get value from last hello execution #


myVar = Hello();
print(myVar + " world!");

# The fastest way to do all above #
print(Hello() + " world!");

# This somehow works #
module Random as r;

print r.RandInt: 0, 10;
print r.RandInt: 0, 10;
```

### Insert and local
IMPORTANT: Local is the only keyword that executes on load by defalut.
```ugh
insert "std"; # You can put any name of ugh file here (or directory which contains master.ugh) #
Helloworld();

local fun Foo(){ # Nodes marked as local won't load when inserted from other file # 
    print "Hello, world!";
} 

local { # Example of nested local #

    repeat 100 {
        print "Hello, world!";
    }
}

unsigned local { # Loads only when file is inserted #
    print "Hello, world!";
}

```

### Constants
```ugh
const MYNUM = 100;
MYNUM += 900; # This operation is readonly #
```

### Module, assembly, as, from
```ugh
# Modules from std #
module File as f;
myFile = f.Read("myFile.txt");
print myFile;

# Importing custom modules #
assembly "path/to/your/dll" as A_CUSTOM;
module Custom as custom from A_CUSTOM;
custom.Foo();

# Unsigned modules # 
assembly "path/to/your/dll" as A_CUSTOM;
unsigned module CustomModule as custom from A_CUSTOM; # Unsealed disables rule which forces you to create class with Module attribute # 
custom.Foo();

# Removing prefix #
module File as null;
myFile = Read("myFile.txt");
print myFile;
```
### Def and preprocessor ($)
```ugh
$def MYFILE; # Defines new name. $ executes instruction on load #
if not(def(MYFILE)) { # Checks if MYFILE is not defined #
	print "HELLO"; 
}
```


