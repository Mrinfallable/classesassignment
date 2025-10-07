What is a number system?  
Per [this](https://medium.com/coderscorner/number-systems-decimal-binary-octal-and-hexadecimal-5e567e55ab28) medium article: “In mathematics, a ‘base’ or a ‘radix’ is the number of different digits or combination of digits and letters that a system of counting uses to represent numbers. \~Wiki\~”. 

A number system can also be characterized as having X number of possible combinations per digit. or “base X”. 

These are the different types of number systems from that same article:

* Decimal  
  * A system that represents 10 characters (0-9) per digit.  
* Binary  
  * A system that represents 2 characters (0-1) per digit.   
* Octal   
  * A system that represents 8 characters (0-7) per digit.  
* Hexadecimal  
  * A system that represents 16 characters (0-f) per digit. 

The standard formula to compute the raw value for a given number in a number system is:  
![][image1]  
Credit to [code cogs](https://editor.codecogs.com/)  for generating the image.   
with,  
i=index  
n=number of characters  
d=current digit in number  
b=base  
How do we make a number system?  How do we know how to write it? The way we have written numbers for hundreds of years comes down to something known as “positional notation”. The process for using positional notation for writing numeric values goes as follows: add 1 to the rightmost digit when you reach the highest digit in a position (e.g. 9 in decimal) reset that digit to 0 and add 1 to the left digit, if that digit is a 9 (in decimal) simply repeat the process until you either don’t have to, or you have to add a 1 (or whatever character indicates the lowest value) to the very left. So let’s use this process for every type of aforementioned number system.

* starting out with the number 47199:  
  * so we add 1 \-\> this now becomes 47199 \+ 1  
  * because 9 is the highest possible number as a single digit it becomes a 0   
  * so now we have 47190  
  * when adding a 1 to the next digit it comes 10 as well, effectively making it a 0  
  * so 47100 is the current number  
  * and the final step is to add 1 to whatever digit stops the process and that is 1 so that becomes a 2, making the final number 47200  
* the Binary number 1101 \-\> 13 in decimal:  
  * We can see that the highest possible number in the system here on the far right is 1, so we simply turn it into a 0\. This makes the number become 1100\.  
  * Then we go to the next number to the left, this one is not at its maximum value so we add a 1 to it, and because it’s binary, we simply turn it from 0 to 1, making the final value: 1110 \-\> 14 in decimal form.   
* Given the octal number 4717  
  * As we can see just like in the other examples, 7 is the highest value for a single digit.  
  * When adding a 1 to it the 7 becomes a 0, making the number now 4710   
  * Moving left, 1+1 \= 2 so the final number is 4720\.  
* Given the Hexadecimal Number 0xdeadbeef  
  * A we can see again the rightmost number happens to be the highest possible number in the number system of (0-f) or 15 in decimal notation  
  * so this number becomes a 0 and the e turns into an f, producing a final result of 0xdeadbef0

Binary to Hexadecimal conversion:

Because the decimal number 15 is 1111, you can separate the binary number into groups of four and easily convert those numbers into hex. If we have the binary number 1010110110111101001110, we can simply split it into 1010, 1101, 1011, 1101, 0011, 00+10, and if there is a remainder, pad it with zeros to the left. From here we can take each one and easily convert it, and then reassemble the converted values. 1010 becomes “a”, 1101 becomes “d”, 1011 becomes “b”, 1101 becomes “d”, 0011 becomes “3”, and finally 0010 becomes “2”. so the final value becomes 0xadbd32. 

Signed and unsigned integers:   
	Signed and unsigned integers in binary are a solution to the problem of “how do we represent negative integers?” The answer lies in what we call the Least Significant Bit or the LSB and whether it is a 0 or a 1\. Although there are various problems that arise with this situation. For example; What should 0 be? Should it be 00000000 or 10000000? Additionally a problem arises when you attempt to add numbers, such as \-3 and 5 or 10000011 and 00000101, respectively what you will end up with is \-8 which doesn’t work. The outcome of numerical operations shouldn’t depend on the numbers themselves\! What we need is a universal scheme, this is a must for efficiency. The solution to this problem is called two’s complement. Two’s complement is a system that takes the left most bit. and flips everything else. Providing a range of \-128 to 127 because when you add 128 which is the sign bit you get the maximum of 2^8 \- 1 possible numbers. Our goal is to have a situation where say the \-x of a system with 2^n equals 2^n \- x. This means when must add a 1 to the least significant 7 bits before doing the subtraction to determine what the actual negative number is. or else the difference will be one less than it should be. There is a shortcut for this which is noted on this [site](https://mathcenter.oxford.emory.edu/site/cs170/twosComplement/) where when adding the 1 if all the bits are zero and then they flip they will all flip to 1 so all you have to do is find the right most one and flip everything to the left of that. This will ensure you can subtract 128 from what you have and the result will be the correct negative number.

The formula i came up with for determining the value of a signed integer is:  
![][image2]  
Credit to [code cogs](https://editor.codecogs.com/) again.  
d represents a set of digits while b represents the base  
also we’re indexing at 1  
so if a number has six digits we will count up to 6 and the magnitude of that set will be 6\.   
Zero Extension  
To fit a number into an address space, for example 32 bits, it is as simple as adding zeros to the left until it matches your bit target. 

The signed extension  
	To fit a signed number such as \-4 or 111111100 to adjust for the intended bit size simply add more sign bits until you reach the target. 

 

[image1]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAHkAAABFCAYAAABuQkmfAAADkklEQVR4Xu2Z7a3DIAxFM0kn6SRdpIt0kk7SSbpCn+6T7pPlB/kAGgz2j6M2JCFRTmwwWd7v9yeYm0U3BPMRkh0Qkh0Qkh0wveTH4/G53W6f1+v1b58XppcMrtdrSLYIpFDM8/mskhSSE429gRCIhRykW2zXpNyQnGjsDSP3crn8tUEU2uUxObTQkJxotMD9fv+F21I4Iz2H7iskJxotAMEUhl9sy3H6CCE50WgBGbkYlyFKRvYeIBbnLsvyO6anotwDZiXryNPbwX7MSg7aEZIdEJIdEJIdYFIya+SWYJatr+MFk5JRLqHsYekDQXuBUJwj+wCyJPOGSckol6Sc0vKJdTKF94hm3ANePN1+JiYlAy5iMJr1/qPgQfeK5t6LMGYlA8il6BbRgD56P/AemJbML1FM27WC+GFDt+fAsUj1a5kEfXIOoPdxflA63LTCtGSgx2e9/9tw4qfbJZCpJfMcCx9HzEsGeIgtx+cj7Jn45T6eMBPp9rMZQjIeliyJjqTcGnAdXE+3a3L3xBo9te9MhpAMdNreiq4a2DdS7lbmkNGK//K+OB5vpftvM4xkIMsqPQa2ABHH784UvCWIpRl+KVRGbu8oBkNJBnJ8To2DpXAmzW1mjq2MwRm07Gcr+s9mOMlMj63KKoK+ZNTmxmO0S/F6PM6d15PhJAM5PreQzGFAt6UiUr4IvA+5v+fKWo4hJQM8yJSEEri+Ldv2jMfYr4XmyqmeDCk5tfhQQypq5Qwe+/GfJVHuvL3j+NkMJxnpWUdPLZAiXxpO7mT5w9mzvDa2pWT00WL4aM1Qkjmp+caDZNlEqfwvr6UjWbbpYy0xjGSmwp4PsnUGOYthJPdOhUzV+O15HyUMIbnljLWmH8speQ3zknPfakvgkqVunx3TklvNpDkLbvWyjIZZyRRcU3OytuXq2NbixqyYlMyZNCIPEbgHHEu4tq2peWFGxqRkrv+2RK9oecKk5KAtIdkBIdkBIdkBQ0gunRWjDCs9dyaGkFyyiIHZNNeZvdbHZAjJR9GfBClcH+cF05K5YnVUEL/vchuSPUezackUzHTNNeg1cByOl1LRTyyGGAXjqU69e0hJPtrHTJiWDLAkKbchfg0co9NzSE40WoGpmrNk/q6B8/ArpeJFOTquz4RpyQBRSXlH4OSr9PyZMC85qCckOyAkOyAkOyAkOyAkOyAkOyAkOyAkOyAkOyAkOyAkO+AHpZnfdcD8Rz0AAAAASUVORK5CYII=>

[image2]: <data:image/png;base64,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>