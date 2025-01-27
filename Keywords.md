# Keywords list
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
- repeat
- while
- foreach
- insert
- local
- module 
- assembly
- as
- from
- const
- unsigned 
- null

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
pi = π; # PI number is aviable also in std or Math module as `PI` #
```

### If and else and elif
```ugh
if(5 > 3){
    print "5 is higher than 3";
}
elif(5 == 3){
    print "5 equals 3";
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

### Modules and As keyword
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

### Converting types
```ugh
module Convert;
myVar = "10";
print(Convert.Int(myVar) + 5);
```

### Lists
```ugh
module List as list;

myList = list.New({"foo", "trash"});

list.Add(myList, "orzech");

foreach item, myList {
    print item;
}
print list.Count(myList);
```
