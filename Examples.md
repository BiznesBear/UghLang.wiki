# Fibonacci sequence 
```ugh
# Fibonacci sequence example #

n = 10; # Lenght #
a = 0;
b = 1; 

repeat 0, n { 
    c = (a + b);
    print c;
    a = b; 
    b = c;   
}
```
# Basic calculator
```ugh
module "String";

while true {
	print String.Calc(input); # Calculate input #
}
```