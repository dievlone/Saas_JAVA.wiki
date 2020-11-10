We have two HTML pages in our web-app. One of them is used to upload the image and second one is used to display the results returned from Google Vision API in a tabular format.

index.html : This file enables user to browse for image in his/her local machine by using a "browse" button on the page. Also, it provides an "Upload" button to upload the selected image on the server.



upload.java: This java servlet converts the image uploaded into byte code and points to Google Vision API to fetch the info about the image uploaded.



We followed the Google documentation for setting up our Google Cloud Vision library




