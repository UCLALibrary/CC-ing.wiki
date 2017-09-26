At the moment, the OCR program we have currently doesn't run properly. There's an issue with the Gradle build. <br><br>
So until that's fixed, I made an extension to the Django app we are currently using.<br>
It uses Tesseract so it should have the same capabilities as our other program.

***
* [Installation](#Install)
* [How to Access the OCR App](#location)
***

<a name="Install"></a>
# Installation

Tesserocr requires a fairly recent versions of [tesseract-ocr](https://github.com/tesseract-ocr) and [leptonica](http://www.leptonica.com). On Ubuntu these can be installed with:

    $ apt install tesseract-ocr libtesseract-dev libleptonica-dev

Depending on your environment, you might have to install these packages from the source code. Follow their respective documentations on instructions on how to do it. First, you need to <br>

    $ git clone https://github.com/abarto/ocr-with-django.git

Next, you have to install the project's requirements:

    (venv) $ pip3 install Cython==0.24.1
    (venv) $ pip3 install -r ocr_with_django/requirements.txt

and run the necessary steps to set-up the Django site: 

    (venv) $ cd ocr_with_django/
    (venv) $ python manage.py migrate
    (venv) $ python manage.py collectstatic --noinput

You can go [here](https://github.com/abarto/ocr-with-django.git) to look at the original.

<a name="location"></a>
# Access the OCR App

The OCR App can be accessed by going to http://ec2-54-173-153-28.compute-1.amazonaws.com:3000/imageocr/
<br>

The left box will show the photo that you decided to use. After you press go, the right box will display the result that the Tesseract OCR Api gave. This is only a snippet of what Tesseract can do. We'll have to mess around with it and eventually extract the data that the API gives us. This [documentation](https://github.com/sirfz/tesserocr) shows examples of some of the functions that we can use.

# Additional Information

Django App Documentation
-------

### Appearance
You can modify the appearance of the website in <br>
<b>CC-ing/image-uploader/django_rest_imageupload_backend/documents/templates/documents/</b> <br>
Modify the html file, <b> ocr_form.html </b>
<br><br>
You can also go to <b>CC-ing/image-uploader/django_rest_imageupload_backend/assets/css/</b> <br>
Inside there, you can modify <b>ocr_form.css</b>


### Tesseract API
You can mess with the output of the API by going to <br>
<b>CC-ing/image-uploader/django_rest_imageupload_backend/documents/</b><br>
Open up <b>views.py</b> and implement what functions you want to use on the image inside <b>class OcrView(View)</b>

OCRView
-------

The OCR process is done in the ``OcrView``

    # documents/views.py

    class OcrView(View):
        def post(self, request, *args, **kwargs):
            with PyTessBaseAPI() as api:
                with Image.open(request.FILES['image']) as image:
                    sharpened_image = image.filter(ImageFilter.SHARPEN)
                    api.SetImage(sharpened_image)
                    utf8_text = api.GetUTF8Text()

            return JsonResponse({'utf8_text': utf8_text})

We take the uploaded image, process it using a [Pillow](https://python-pillow.org/) filter, and pass along the result to the Tesseract OCR API through [tesserocr](https://github.com/sirfz/tesserocr).

We tried to keep the view as simple as possible (no Form, no validation) to focus only on the OCR processes. If you read [PyTessBaseAPI](https://github.com/sirfz/tesserocr/blob/master/tesserocr.pyx) docstrings you'll see that there are tons of things you can do with the image and recognition result.