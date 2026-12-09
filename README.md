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
<img width="1102" height="332" alt="Screenshot 2026-12-09 114027" src="https://github.com/user-attachments/assets/d56d5a85-4827-466d-94ed-66e90d4053d7" />
<img width="1918" height="910" alt="Screenshot 2026-12-09 113752" src="https://github.com/user-attachments/assets/afa48e6c-6d2a-455d-a291-f59480e149d2" />
<img width="1920" height="968" alt="Screenshot 2026-12-09 113811" src="https://github.com/user-attachments/assets/cc7db0dc-93f0-48bf-a163-42692bcb6549" />
<img width="1918" height="967" alt="Screenshot 2026-12-09 113829" src="https://github.com/user-attachments/assets/366b2da4-bfbf-41dc-ac14-0bbc6cb8b6b8" />
<img width="1919" height="963" alt="Screenshot 2026-12-09 113843" src="https://github.com/user-attachments/assets/ecae7781-1cb3-45bd-92a2-a7076f1cdee9" />




## Result
Thus, the multi-page Restaurant Website has been designed, developed, and executed successfully using Django.
