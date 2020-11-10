# Welcome to the Saas_JAVA wiki!

1. **Application Url:** https://saas-295107.appspot.com/
2. **About Application:** Our application firstly asks users to upload an image on the server. After uploading the image, Google Cloud Vision API is invoked for analyzing the image to detect labels. And finally, the results are returned in a well-formatted table containing detected labels of the image. Our application is basically divided into 3 parts: Frontend, GAE, and Backend State of application.









**# Working**

We have two HTML pages in our webapp. One of them is used to upload the image and second one is used to display results returned from Google Vision API in a tabular format. 

index.html : This file enables user to browse for image in his/her local machine by using a "browse" button on the page. Also, it provides an "Upload" button to upload the selected image on the server.

![index](https://user-images.githubusercontent.com/50223742/98643003-35c5ad00-22e3-11eb-82a9-1fe296d64bdf.png)

upload.java: This java servlet converts the image uploaded into byte code and points to Google Vision API to fetch the info about the image uploaded.

![upload](https://user-images.githubusercontent.com/50223742/98643898-8558a880-22e4-11eb-9d60-b4bab1b2fd28.jpeg)

We followed the Google documentation for setting up our Google Cloud Vision library

**# Status** 

Application is successfully implemented and is in fully working condition without any errors.
