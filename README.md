# Ex02 Django ORM Web Application
## Date:11/11/2026
## reg no:26012149

## AIM
To develop a Django Application to store and retrieve data from a E-Commerce Website Database for Amazon or Flipkart using Object Relational Mapping(ORM).


## ENTITY RELATIONSHIP DIAGRAM



## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Execute Django admin and create details for 10 books

## PROGRAM

### models.py
```python
from django.db import models
from django.contrib import admin


class Employee(models.Model):
    eid = models.CharField(max_length=20, help_text="Employee ID")
    name = models.CharField(max_length=100)
    salary = models.IntegerField()
    age = models.IntegerField()
    email = models.EmailField()


class EmployeeAdmin(admin.ModelAdmin):
    list_display = ('eid', 'name', 'salary', 'age', 'email')
```

### admin.py
```python
from django.contrib import admin
from .models import Employee, EmployeeAdmin

admin.site.register(Employee, EmployeeAdmin)
```

## OUTPUT

![alt text](<Screenshot 2026-12-04 211954.png>)


## RESULT
Thus the program for creating E-commerce website database using ORM has been executed successfully.