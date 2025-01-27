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

# Using module
```ugh
module String;

while true {
	print String.Calc(input); # Calculate input #
}
```