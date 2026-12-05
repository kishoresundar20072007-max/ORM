# Ex02 Django ORM Web Application
# Date:05-12-2026
# AIM
To develop a Django application to store and retrieve data from a Swiggy/Zomato database using Object Relational Mapping(ORM).

# DESIGN STEPS
## STEP 1:
Clone the problem from GitHub

## STEP 2:
Create a new app in Django project

## STEP 3:
Enter the code for admin.py and models.py

## STEP 4:
Execute Django admin and create details for 10 Orders

# PROGRAM
```
admin.py
from django.contrib import admin

# Refrom django.contrib import admin
from .models import Student

class StudentAdmin(admin.ModelAdmin):
    list_display = ["Ref_No", "Name", "DoJ", "Email", "Address", "Percentage"]

admin.site.register(Student, StudentAdmin)

admin.site.site_header = "Student Management"
admin.site.site_title = "Student Portal"
admin.site.index_title = "Student Details"
models.py
from django.db import models

class Student(models.Model):
    Ref_No = models.IntegerField(primary_key=True)
    Name = models.CharField(max_length=30)
    DoJ = models.DateField()
    Email = models.EmailField()
    Address = models.TextField()
    Percentage = models.FloatField()

    def __str__(self):
        return self.Name
```
# OUTPUT
![alt text](<../Screenshot 2026-12-05 201858.png>)

# RESULT
Thus the program for creating a database using ORM hass been executed successfully
