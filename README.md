def Add(x, y):
    return x+y
    
    
def Sub(x, y):
    return x-y
    
    
def Mul(x, y):
    return x*y
    
def Div(x, y):
    return x/y
    
print("select operation:")
print("1.Add")
print("2.Sub")
print("3.Mul")
print("4.Div")

choice=input("Enter Choice(1/2/3/4):")

num1=float(input("Enter first number: "))
num2=float(input("Enter Second Number: "))

if choice=='1':
   print("Result:",Add(num1, num2))
elif choice=='2':
   print("Result:",Sub(num1, num2))
elif choice=='3':
   print("Result:",Mul(num1, num2))
elif choice=='4':
   print("Result:",Div(num1, num2))
else:
    print("Invalid Choice.")


