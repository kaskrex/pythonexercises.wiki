_In here, by numbers, I mean both integers & floating point numbers._
## `+` Addition
Add numbers or strings together.  
### Example:  
1. Type `print(1 + 2)`  
Output: `3`  
> In our first example, a mathematical operation was performed on the numbers. Notice that since there wasn't a pair of open-inverted commas wrapped around the numbers, the computer interpreted them as **integers**. Floating point numbers work too.

2. Type `print("1" + "2")`   
Output: `12`  
> However, in this example, since a pair of open-inverted commas were wrapped around the numbers, the computer interpreted the numbers as **strings** and joined them together instead (**string concatenation**).
## `-` Subtraction  
Subtraction is only valid for numbers, so only the mathematical operation will be performed.  
### Example:  
Type `print(3 - 2)`  
Output: `1`  
>  You can't subtract sentences, can you? That's why it's only valid for numbers.
## `*` Multiplication  
Multiplying numbers together... 
### Example:  
Type `print(3 * 2)`  
Output: `6`  
## `/` Division
And we have division of numbers. 
### Example:  
1. Type `print(4/2)`  
Output: `2`  
> In here, as the output is a whole number, the output's therefore an integer. What if we divide using 2 numbers that returns a decimal number though?  
2. Type `print(4/3)`
Output `1`  
> Oh? The output returned back to us by the computer is an integer? But why? That's because we carried out the division using 2 integers. Let's look at what'll happen if we use 2 floating point numbers instead.  
3. Type `print(4.0/3.0)`
Output `1.33333333333`  
> Ah, there we go. Looks about right now, doesn't it? The output returned to us is a floating point number.  
4. Type `print(4.0/3)`
Output `1.33333333333`  
> As you can see, even if you use a floating point number with an integer, floating point numbers take precedence over integers. _You could say, floating point numbers take precedence since they float above integers..._
## `%` Modulus
Now this is a little special. Modulus is the remainder of a division equation. 
    0 1 
    - - 
3 √ 0 4
    - -
   0 
### Example: 
Type `print(4%3)`  
Output: `1`  