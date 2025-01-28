# Fibonacci sequence 
```ugh
fun Fib(len){
    r = [len];
    a = 0;
    b = 1;
    c = 0;
    
    repeat 0, len, index { 
        c = (a + b);
        a = b;
        b = c;
        
        r[index] = c;
        index += 1;
    }
    
    return r;
}

foreach item, Fib(10){
    print item;
}
```
### Converting types
```ugh
module Convert;
myVar = "10";
print(Convert.Int(myVar) + 5);
```

# Lists
```ugh
module List as list;

myList = list.New({"foo", "trash"});

list.Add(myList, "orzech");

foreach item, myList {
    print item;
}
print list.Count(myList);
```