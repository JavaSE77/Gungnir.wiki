To avoid having an HTTP request sent multiple times to fetch embedded images in the HTML, we are instead embedding the images into the HTML using base 64. This can be done on any jpeg image. Alternatively, the images can be embedded with an external host for the images, however, that requires the use of an external image host. We wanted all of our HTML data, including pictures, to be sent as a single request. Images can be updated by replacing the base 64 image in the folder with another base 64 image using the exact same name. 

images can be converted to base 64 using a UNIX command line, such as macOS terminal, or Linux command line via the following command
`base64 image.jpg >> image.txt`

Replace image.jpg with the name of your jpg image file. Replace image.txt with the name of the file you would like to replace.

All images must be placed in the images folder for the html

External documentation about base 64 in html
https://www.w3docs.com/snippets/html/how-to-display-base64-images-in-html.html
https://www.baeldung.com/linux/base64-encode-image
