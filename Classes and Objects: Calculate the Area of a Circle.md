# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm
1. **Get user input**: Take the radius of the circle as input from the user.
2. **Define the class**: Create a class named `cse`.
3. **Define the method**: Inside the class, define the method `mech` to calculate the area of the circle using the formula:  
   Area = pi *r^2 
4. **Execute the program**: Create an object of the class and call the method with the radius value.

## 🧾 Program

import math

class cse:
   
    def mech(self, r):
    
        area = math.pi * r * r
        
        print("Area of circle:", area)


r = float(input("Enter radius: "))

obj = cse()

obj.mech(r)

## Output
Enter radius: 5

Area of circle: 78.53981633974483


<img width="405" height="180" alt="Screenshot 2026-12-19 195045" src="https://github.com/user-attachments/assets/7f98c34e-8e7f-4728-88e1-32ee86fb21ff" />

## Result
Thus, the Python program to calculate the area of a circle using a class and object was executed successfully.
