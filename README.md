# Ex02 Django ORM Web Application
# Date:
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
models.py
from django.db import models

class FoodOrder(models.Model):
    order_id = models.AutoField(primary_key=True)
    customer_name = models.CharField(max_length=100)
    platform = models.CharField(max_length=20)
    restaurant_name = models.CharField(max_length=100)
    food_item = models.CharField(max_length=100)
    quantity = models.IntegerField()
    total_amount = models.DecimalField(max_digits=8, decimal_places=2)
    order_status = models.CharField(max_length=30)

    def __str__(self):
        return str(self.order_id)
  urls.py
  
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('app.urls')),
]
views.py

from django.shortcuts import render
from .models import FoodOrder

def home(request):
    orders = FoodOrder.objects.all()
    return render(request, 'app/home.html', {'orders': orders})
admin.py

from django.contrib import admin
from .models import FoodOrder

admin.site.register(FoodOrder)
# OUTPUT
Include the screenshot of your admin page.
<img width="1917" height="1032" alt="Screenshot 2026-11-20 190013" src="https://github.com/user-attachments/assets/8a4d9ee9-33fc-4b27-8cb4-00ae1897d310" />


# RESULT
Thus the program for creating a database using ORM hass been executed successfully
