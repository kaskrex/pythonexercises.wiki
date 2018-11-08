In the previous tutorial, we successfully ran a line of code, `print("Hello World!")`, but what exactly does it do, and how did that happen? Let's break it down.
***
## **print()**
As you can see, it has a pair of circular brackets. This indicates that it's a **function**. A function manipulates whatever you give it (as known as the **input**) within the bracket according to what it was supposed to do. Later on, you'll learn how to create your own function.  
However, in here, you didn't specify what the function should do, so how did the computer know that it should display (or in other words, **print**) the things that you typed within the open-inverted commas?  
This is because it's a predefined function, so Python immediately knows what to do with your input.  
Thus, the `print()` function prints your input to the terminal. 
***
##  **"": Open-Inverted Commas**
Don't be deceived by the seemingly trivial open-inverted commas! These open-inverted commas form an integral part of programming. These open-inverted commas signal to the computer that you are creating a **string**.  
### What exactly is a string?  
A string is a set of characters. You can think of it as a sentence that is joined together. But how about numbers that are enclosed within the open-inverted commas? Can we perform any mathematical calculations unto them? Well, let's give it a try, shall we?  
### Mini Exercise 1
1. Open up your code editor
2. Create a file named `M1.py`
3. Type `print ("12" + "13")`  
4. Run `python M1.py`
_What is the output of `print ("12" + "13")`?_
5. Delete the previous line of code
6. Type `print ("Hello" + "World")`  
7. Run `python M1.py`
_What is the output of `print ("Hello" + "World")`?_  

Notice how when you ran `print ("12" + "13")`, the output is `1213`, and not 25, meaning no mathematical calculations were performed. Additionally, did you notice how when you ran `print ("Hello" + "World")`, the output was `HelloWorld`, without any spacing in between? This is an example of **string concatenation**, where you join 2 strings together. Think of it as joining 2 lego bricks together.