# State difference between Python 2 and Python 3 version.
* Python 3 doesn't need braces whereas python 2 requires
* Python 2 ignores the decimal values when we print the quotient value whereas the python 3 displays it

***

# Write a Python program to get the Python version you are using.
### import sys
### print (sys.version)
![](https://github.com/sakiii999/Python/blob/master/1.JPG)
***
# Write a python program to Take the user first name and last name and then print it in reverse
### first = input('Please enter first name ')
### last = input('Please enter last name ')
### print(last,'last name', first , 'first name')
![](https://github.com/sakiii999/Python/blob/master/2.JPG)
***
# To take two numbers from the user and find their quotient and remainder. Print it
### num1= input('Enter first number')
### num2 = input('Enter second number')
### n1 = int(num1)
### n2 = int(num2)
### print (n1,'/ ',n2,' gives quotient ',n1/n2)
### print(n1,'%',n2,'gives remainder', n1%n2)
![](https://github.com/sakiii999/Python/blob/master/3.JPG)
***
# This is a number guess exercise. First pick a random digit via program i.e 0,1,2,3,4,5,6,7,8,9
### import random
### numbers= ['0','1','2','3','4','5','6','7','8','9']
### print('random selected number is')
### print(random.choice(numbers))
### for x in range(1):
### n= random.randint(1,9)
### Rnumber= int (input('Enter a number'))
### if(n==Rnumber):
### print('your guess is right')
### elif(n>Rnumber):
### print('Your number is less')
### else : print('Your number is more')
![](https://github.com/sakiii999/Python/blob/master/4.JPG)
