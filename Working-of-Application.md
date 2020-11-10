We have two HTML pages in our web-app. One of them is used to upload the image and second one is used to display the results returned from Google Vision API in a tabular format.

index.html : This file enables user to browse for image in his/her local machine by using a "browse" button on the page. Also, it provides an "Upload" button to upload the selected image on the server.

![index](https://user-images.githubusercontent.com/50223742/98643003-35c5ad00-22e3-11eb-82a9-1fe296d64bdf.png)

upload.java: This java servlet converts the image uploaded into byte code and points to Google Vision API to fetch the info about the image uploaded.

![upload](https://user-images.githubusercontent.com/50223742/98643898-8558a880-22e4-11eb-9d60-b4bab1b2fd28.jpeg)

We followed the Google documentation for setting up our Google Cloud Vision library: https://cloud.google.com/vision/docs/libraries

Our Saas Project on Google App engine:

![4](https://user-images.githubusercontent.com/50223742/98643782-59d5be00-22e4-11eb-8739-edcf8a85424d.jpeg)

![5](https://user-images.githubusercontent.com/50223742/98643821-678b4380-22e4-11eb-93dd-c1afbe5d0974.jpeg)

![6](https://user-images.githubusercontent.com/50223742/98643864-796ce680-22e4-11eb-9b0c-e45a1d789c53.jpeg)






