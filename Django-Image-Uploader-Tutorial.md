Note: Python 3.4+ must be installed in addition to Django 1.10 and Django Rest Framework 3.5

1. Clone the repository recursively.

2. cd django-rest-imageupload-example

3. mkdir uploaded_media # create a directory for the uploaded images

4. virtualenv -p python3.4 venv # Note: python3.5 should also work

5. source venv/bin/activate

6. pip install -r requirements.txt

7. cd django_rest_imageupload_backend
 
8. python manage.py migrate

9. python manage.py runserver # starts the server 