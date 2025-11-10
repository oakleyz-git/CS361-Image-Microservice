# CS361-Image-Microservice Communication Contract
This Microservice stores, retrieves and deletes images stored locally. The URL used should be http://127.0.0.1:8080
To run, start: python image.py

A. Retrieve an image - Returns an image file for the specified image_ID found at the end of the url
     Example Call: requests.get(http://127.0.0.1:8080/images/68faf55b66e7685d4e5a7ab)
B. Post an image - uploads the image "files" as see in the example call with the given image_ID. The example
     call is showing the image_Id is TestPost
     # Note: in this call, files needs to be a raw PNG image file
     Example Call: requests.post([url](http://127.0.0.1:8080/images/TestPost), files=files)
C. Delete an image - will remove the image with the given Image_Id.... The example is showing the Image_Id is TestPost
     Example Call: requests.delete(http://127.0.0.1:8080/images/TestPost)

