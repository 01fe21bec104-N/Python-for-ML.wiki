def natural(x):

   print(x)

for i in range(0,11):
  natural(i)

  
#print fibonacci series

def fibb(x):

   print(x)

   return x
   
n=0

n1=1

print(n)

print(n1)

for i in range(0,11):

   s=n+n1

   n=n1

   n1=s

   fibb(s)
   

   
#print factorial of a first 10 odd number

def f(x):

    if(i%2!=0):

       print("factorial of num is",fact)
      
fact=1

for i in range(1,20):

   fact=fact*i

   f(i)
          
       
    
#print 1st 10 odd number

def odd(x):

  if(i%2!=0):

      print(i)
  
for i in range(1,20):

    odd(i)
      
#print 1st 10 even number in reverse order

def reverse(x):

      if(i%2==0):

           print(i)
      

for i in range(1,21):

  while(i>0): 
 
    reverse(i)

    i=i-1
      
#Accept 10 numbers from user and display their averages

def average(x):

     sum1=0

     for i in lst:

       sum1=sum1+i

     print(sum1)

     average=sum1/m

     print(average)


lst=[]

n=int(input("enter the array size"))

m=n

for i in range(n):

   x=int(input("enter the elements"))

   lst.append(x)

print(lst)

average(x)

 
#half ascending and half descending order

def order(x):

  half=arr[size//2:]

  half.sort(reverse=True)

  out=arr[:size//2]+half

  print("Sorted first half in ascending order and second half in descending",*out,sep="\n")

arr=[]

size=int(input("ENTER ARRAY SIZE "))

print("Enter the array elements")

for i in range(size):

    element=int(input())

    arr.append(element)

arr.sort()

order(x)



#write a program to display all the numbers which are divisible by 11 but not by 2 between 100 and 500

def num(x):

   if((i%11==0) and (i%2!=0)):

      print(i)
      
for i in range(100,501):

  num(i)
  


#Write a program that keep on accepting numbers from the user until user enters 00. Display factorial of entered numbers

lst=[]

n=int(input("enter the array size"))

for i in range(n):

    x=int(input("enter the elements"))

    if(x==00):

     break

    else:
     lst.append(x)

print(lst)

fact=1

for i in lst:

    fact=fact*i

    print(fact)