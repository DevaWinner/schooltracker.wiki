# Backend Wiki for Schooltracker

This document outlines how to structure, set up, and build the Schooltracker backend. Follow these guidelines to ensure consistency across API endpoints, database models, utility functions, and project organization. This wiki also includes instructions for setting up the virtual environment, generating the `.env` file, and integrating Supabase and Cloudinary. Currently, the project includes two apps (`users` and `schools`) which may or may not be sufficient for all the project's logic. Feel free to add new Django applications as needed.

---

## 1. Folder Structure

The backend is organized in a modular and scalable manner. Below is the folder structure:

```
backend/
├── schooltracker/                  # Django project root
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings/                   # Split settings for different environments
│   │   ├── __init__.py
│   │   ├── base.py                # Common settings
│   │   ├── development.py         # Development-specific settings
│   │   └── production.py          # Production-specific settings
│   ├── urls.py                    # Main project URLs
│   ├── wsgi.py
├── apps/                           # Django apps for modular functionality
│   ├── user/                       # Handles user authentication and profiles (Supabase integration)
│   │   ├── migrations/
│   │   ├── __init__.py
│   │   ├── admin.py
│   │   ├── apps.py
│   │   ├── models.py
│   │   ├── serializers.py
│   │   ├── tests.py
│   │   ├── urls.py
│   │   └── views.py
│   └── schools/                   # Manages the international schools directory
│       ├── migrations/
│       ├── __init__.py
│       ├── admin.py
│       ├── apps.py
│       ├── models.py
│       ├── serializers.py
│       ├── tests.py
│       ├── urls.py
│       └── views.py
├── utilities/                     # Utility functions and helpers
│   ├── __init__.py
│   ├── formatters.py              # Data formatting utilities
│   ├── helpers.py                 # General helper functions
│   └── supabase_client.py         # Supabase client initialization
├── requirements.txt               # Python dependencies
├── .env                           # Environment variables
├── .env.example                   # Example environment variables file
├── .gitignore                     # Git ignore file
├── manage.py                      # Django management script
├── pyproject.toml                 # Python project configuration
└── README.md                      # Project documentation
```

---

## 2. Setting Up the Virtual Environment

To isolate dependencies, use a virtual environment. Follow these steps for all operating systems:

### **Windows**
1. Open a terminal (Command Prompt or PowerShell).
2. Navigate to the project directory:
   ```bash
   cd path\to\backend
   ```
3. Create a virtual environment:
   ```bash
   python -m venv venv
   ```
4. Activate the virtual environment:
   ```bash
   venv\Scripts\activate
   ```

### **macOS/Linux**
1. Open a terminal.
2. Navigate to the project directory:
   ```bash
   cd path/to/backend
   ```
3. Create a virtual environment:
   ```bash
   python3 -m venv venv
   ```
4. Activate the virtual environment:
   ```bash
   source venv/bin/activate
   ```

---

## 3. Installing Dependencies

Once the virtual environment is activated, install the required dependencies:

```bash
pip install -r requirements.txt
```

---

## 4. Generating the `.env` File

The project uses environment variables for sensitive configuration. Follow these steps to set up the `.env` file:

1. Rename the `.env.example` file to `.env`:
   ```bash
   mv .env.example .env
   ```
2. Open the `.env` file and add the required values for each key. For example:
   ```plaintext
   SECRET_KEY=your_django_secret_key
   SUPABASE_URL=your_supabase_url
   SUPABASE_KEY=your_supabase_key
   DATABASE_URL=your_supabase_postgres_url
   CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
   CLOUDINARY_API_KEY=your_cloudinary_api_key
   CLOUDINARY_API_SECRET=your_cloudinary_api_secret
   ```

---

## 5. Setting Up Supabase

Supabase is used for authentication, social login, and PostgreSQL. Follow these steps to integrate Supabase:

1. **Create a Supabase Project**:
   - Go to [Supabase](https://supabase.io/) and create a new project.
   - Copy the `SUPABASE_URL` and `SUPABASE_KEY` from the Supabase dashboard and add them to the `.env` file.

2. **Configure Supabase Auth**:
   - Enable authentication providers (e.g., email/password, Google, LinkedIn) in the Supabase dashboard.
   - Use the Supabase client in your Django app to handle authentication.

3. **Set Up Supabase Postgres**:
   - Use the Supabase Postgres URL as the `DATABASE_URL` in the `.env` file.
   - Update the `DATABASES` setting in `settings/base.py` or update the details directly in the `.env.py` file:
     ```python
     import os
     from supabase import create_client

     DATABASES = {
         'default': {
             'ENGINE': 'django.db.backends.postgresql_pscopg2',
             'NAME': os.getenv('DB_NAME'),
             'USER': os.getenv('DB_USER'),
             'PASSWORD': os.getenv('DB_PASSWORD'),
             'HOST': os.getenv('DB_HOST'),
             'PORT': os.getenv('DB_PORT'),
         }
     }
     ```

---

## 6. Setting Up Cloudinary

Cloudinary is used for file storage in production. Follow these steps to integrate Cloudinary:

1. **Create a Cloudinary Account**:
   - Go to [Cloudinary](https://cloudinary.com/) and create an account.
   - Copy the `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, and `CLOUDINARY_API_SECRET` from the Cloudinary dashboard and add them to the `.env` file.

2. **Configure Cloudinary in Django**:
   - Update `.env.py` with the below details:
     ```plaintext
     # Cloudinary config
     CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
     CLOUDINARY_API_SECRET=your_cloudinary_api_secret
     CLOUDINARY_API_KEY=your_cloudinary_api_key
     ```

---

## 7. Running the Project

1. **Apply Migrations**:
   ```bash
   python manage.py migrate
   ```

2. **Create a Superuser**:
   ```bash
   python manage.py createsuperuser
   ```

3. **Run the Development Server**:
   ```bash
   python manage.py runserver
   ```

4. **Access the Admin Panel**:
   - Go to `http://127.0.0.1:8000/admin/` and log in with your superuser credentials.

5. **Access the API Schema Documentation**:
   - Go to `http://127.0.0.1:8000/api/docs/` and test out the endpoints.
---

## 8. API Endpoints

All API endpoints should be clearly defined and documented in the `urls.py` of each app. Below is an example of how to structure the endpoints for each app:

### **User App Endpoints**
```python
# apps/user/urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('auth/register/', views.register, name='register'),
    path('auth/login/', views.login, name='login'),
    path('auth/logout/', views.logout, name='logout'),
    path('auth/refresh-token/', views.refresh_token, name='refresh-token'),
    path('user/', views.get_current_user, name='me'),
    path('user/update-password/', views.update_password, name='update-password'),
]
```

### **Schools App Endpoints**
```python
# apps/schools/urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('', views.SchoolListView.as_view(), name='school-list'),
    path('<int:pk>/', views.SchoolDetailView.as_view(), name='school-detail'),
    path('search/', views.SchoolSearchView.as_view(), name='school-search'),
]
```

---

## 9. Models

Define database models for each app in the `models.py` file. Use Django's ORM to create and manage database tables.

### Example: `apps/applications/models.py`
```python
from django.db import models
from django.contrib.auth import get_user_model

User = get_user_model()

class Application(models.Model):
    STATUS_CHOICES = [
        ('IN_PROGRESS', 'In Progress'),
        ('SUBMITTED', 'Submitted'),
        ('ACCEPTED', 'Accepted'),
        ('REJECTED', 'Rejected'),
    ]

    user = models.ForeignKey(User, on_delete=models.CASCADE, related_name='applications')
    school_name = models.CharField(max_length=255)
    program_name = models.CharField(max_length=255)
    status = models.CharField(max_length=20, choices=STATUS_CHOICES, default='IN_PROGRESS')
    deadline = models.DateField()
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    def __str__(self):
        return f"{self.user.username} - {self.school_name}"
```

---

## 10. Serializers

Use Django REST Framework (DRF) serializers to convert model instances into JSON and vice versa.

### Example: `apps/applications/serializers.py`
```python
from rest_framework import serializers
from .models import Application

class ApplicationSerializer(serializers.ModelSerializer):
    class Meta:
        model = Application
        fields = ['id', 'user', 'school_name', 'program_name', 'status', 'deadline', 'created_at', 'updated_at']
```

---

## 11. Views

Define views to handle API requests. Use DRF's class-based views for better organization and reusability.

### Example: `apps/applications/views.py`
```python
from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework import status
from .models import Application
from .serializers import ApplicationSerializer

class ApplicationListCreateView(APIView):
    def get(self, request):
        applications = Application.objects.filter(user=request.user)
        serializer = ApplicationSerializer(applications, many=True)
        return Response(serializer.data)

    def post(self, request):
        serializer = ApplicationSerializer(data=request.data)
        if serializer.is_valid():
            serializer.save(user=request.user)
            return Response(serializer.data, status=status.HTTP_201_CREATED)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)

class ApplicationDetailView(APIView):
    def get(self, request, pk):
        application = Application.objects.get(pk=pk, user=request.user)
        serializer = ApplicationSerializer(application)
        return Response(serializer.data)

    def put(self, request, pk):
        application = Application.objects.get(pk=pk, user=request.user)
        serializer = ApplicationSerializer(application, data=request.data, partial=True)
        if serializer.is_valid():
            serializer.save()
            return Response(serializer.data)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)

    def delete(self, request, pk):
        application = Application.objects.get(pk=pk, user=request.user)
        application.delete()
        return Response(status=status.HTTP_204_NO_CONTENT)
```

---

## 12. Utilities

Place reusable utility functions in the `utilities/` directory. These might include helper functions, formatters, or Supabase client initialization.

### Example: `utilities/supabase_client.py`
```python
import os
from supabase import create_client, Client

SUPABASE_URL = os.getenv('SUPABASE_URL')
SUPABASE_KEY = os.getenv('SUPABASE_KEY')

supabase: Client = create_client(SUPABASE_URL, SUPABASE_KEY)
```

---

## 13. Final Notes

- **Consistency:** Use the same naming conventions and patterns across the project.
- **Documentation:** Comment your code and maintain clear documentation for each module and function.
- **Testing:** Write unit tests for each app to ensure functionality and reliability.
- **Requirements:** Remember to update the `requirements.txt` file each time a new dependency is added to the project.