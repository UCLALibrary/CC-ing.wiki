This wiki page is to document what the files under Image Uploader does and how to run it.


# image-uploader/django_rest_imageupload_backend/

## backend_app
  This is where you can add in additional hosts. You can do this by going into the settings folder.

## imageupload_frontend/static/
  This is where you can edit the frontend aspects of the image uploader.  

## imageupload
  This is where you can modify the extensions that the image uploader uses. Right now it is set as JPG extensions only. You can see this in models.py

## How do I view the image uploader? 
Go to http://ec2-54-173-153-28.compute-1.amazonaws.com:3000 
The password as of right now is password123

Note: Python 3.4+ must be installed in addition to Django 1.10 and Django Rest Framework 3.5

## Image uploader tutorial

1. Clone the repository recursively.

2. cd django-rest-imageupload-example

3. mkdir uploaded_media # create a directory for the uploaded images

4. virtualenv -p python3.4 venv # Note: python3.5 should also work

5. source venv/bin/activate

6. pip install -r requirements.txt

7. cd django_rest_imageupload_backend
 
8. python manage.py migrate

9. python manage.py runserver # starts the server 