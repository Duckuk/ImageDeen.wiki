## Opening an image
First argument is the path of the image that will be opened.  
Example: `ImageDeen.exe "C:\foo\bar.png"`  
Or you could just drag & drop the image onto the exe file in windows explorer (it's recommended that you first move the image to the same folder as the exe file to avoid file clutter in unwanted places)
### Supported File Types  
* BMP  
* PNG  
* JPG*  
* TGA*  
* TIF (not thoroughly tested)*  
* Theoretically any other file type considered a form of bitmap (except GIF)*  

_*May require ImageMagick to be in your PATH_  
**The encoded image will always be converted to png**
## Encoding/decoding with a key/password
Make sure there's a file named "ImageDeenKey.txt" with your desired key/password in the program's working directory.  
Encode/decode as normal but answer with 'Y' when it prompts you whether you'd like to use a key or not.