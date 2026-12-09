# Ex.No: 05 - Restaurant Website
## Date: 09.12.2026  
## Register Number: 26018361
---

## Aim
To design and develop a multi-page Restaurant Website with Home, Menu, Administration, and Contact Us pages using HTML, CSS, and Django framework.

---

## Design Steps

### Step 1:
Create a Django project named `ex5` and an application named `restapp`.

### Step 2:
Register `restapp` inside `INSTALLED_APPS` in `settings.py`.

### Step 3:
Create `templates` and `static` folders inside the `restapp` directory and store all required food and banner images inside `static`.

### Step 4:
Create four HTML templates (`home.html`, `menu.html`, `admin_page.html`, and `contact.html`) styled with custom CSS without external frameworks, including 12 food items, 6 administration members, contact details, and the developer's name in the footer.

### Step 5:
Define view functions in `views.py` and configure URL routing in `urls.py`.

### Step 6:
Run the Django server and verify all four web pages in the browser.

---

## Program

### `views.py`
```python
from django.shortcuts import render

def home(request):
    return render(request, 'home.html')

def menu(request):
    return render(request, 'menu.html')

def admin_page(request):
    return render(request, 'admin_page.html')

def contact(request):
    return render(request, 'contact.html')
```

### `urls.py`
```python
from django.contrib import admin
from django.urls import path
from restapp import views

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', views.home, name='home'),
    path('menu/', views.menu, name='menu'),
    path('administration/', views.admin_page, name='admin_page'),
    path('contact/', views.contact, name='contact'),
]
```

---

## Output
~~~
ex5/ex5/Screenshot 2026-12-09 114027.png
ex5/ex5/Screenshot 2026-12-09 113752.png
ex5/ex5/Screenshot 2026-12-09 113811.png
ex5/ex5/Screenshot 2026-12-09 113829.png
ex5/ex5/Screenshot 2026-12-09 114027.png
~~~


### 1. Home Page
![Home Page](home.png)

### 2. Menu Page
![Menu Page](menu.png)

### 3. Administration Page
![Administration Page](admin.png)

### 4. Contact Us Page
![Contact Us Page](contact.png)

---

## Result
Thus, the multi-page Restaurant Website has been designed, developed, and executed successfully using Django.