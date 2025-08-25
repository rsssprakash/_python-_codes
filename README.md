# _python_codes

## multiplication

def mult(n):   # pass n as a parameter
    i = 1
    while i <= 20:
        print(n, "x", i, "=", n * i)
        i += 1

# Take input
n = int(input("Enter a number :  "))
mult(n)
