# Welcome to the Saas_JAVA wiki!

1. **Application Url:** https://saas-295107.appspot.com/
2. **About Application:** Our application firstly asks users to upload an image on the server. After uploading the image, Google Cloud Vision API is invoked for analyzing the image to detect labels. And finally, the results are returned in a well-formatted table containing detected labels of the image. Our application is basically divided into 3 parts: Frontend, GAE, and Backend State of application.

# Demonstration

**Step 1**

User is asked to select an image from his/her local machine with the help of "Choose File" button.


![1](https://user-images.githubusercontent.com/50223742/98643106-55f56c00-22e3-11eb-922c-b69c1781bd2a.png)

**Step 2**

User selects an image to be uploaded and clicks on "Upload Image" button to upload on server to be analyzed by Google Cloud Vision API.

![2](https://user-images.githubusercontent.com/50223742/98643120-5db51080-22e3-11eb-8b46-0f0383e9f330.png)

**Step 3**

User is presented with results returned from Google Vision API after analysis. The result is in the "Tabular" format giving out all the labels on image

![3](https://user-images.githubusercontent.com/50223742/98643146-660d4b80-22e3-11eb-8712-3c805d2b994b.png)

# Working

We have two HTML pages in our webapp. One of them is used to upload the image and second one is used to display results returned from Google Vision API in a tabular format. 

index.html : This file enables user to browse for image in his/her local machine by using a "browse" button on the page. Also, it provides an "Upload" button to upload the selected image on the server.

![index](https://user-images.githubusercontent.com/50223742/98643003-35c5ad00-22e3-11eb-82a9-1fe296d64bdf.png)

upload.java: This java servlet converts the image uploaded into byte code and points to Google Vision API to fetch the info about the image uploaded.

![upload](https://user-images.githubusercontent.com/50223742/98643898-8558a880-22e4-11eb-9d60-b4bab1b2fd28.jpeg)


We followed the Google documentation for setting up our Google Cloud Vision library: https://cloud.google.com/vision/docs/libraries

Our Saas Project on Google App engine:

![4](https://user-images.githubusercontent.com/50223742/98643782-59d5be00-22e4-11eb-8739-edcf8a85424d.jpeg)

![5](https://user-images.githubusercontent.com/50223742/98643821-678b4380-22e4-11eb-93dd-c1afbe5d0974.jpeg)

![6](https://user-images.githubusercontent.com/50223742/98643864-796ce680-22e4-11eb-9b0c-e45a1d789c53.jpeg)


# Status 

Application is successfully implemented and is in fully working condition without any errors.

Errors: We encountered some errors initially while setting up Google Vision API. It took time to understand how to point to API through our HTML page but later on whole group was able to solve this by combined effort.
