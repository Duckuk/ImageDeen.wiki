## Opening an image
First argument is the path of the image that will be opened.  
Example: `ImageDeen.exe "C:\foo\bar.png"`  
Alternatively you can drag & drop the image onto the exe file in windows explorer (it's recommended that you first move the image to the same folder as the exe file to avoid file clutter in unwanted places)  
**Files with unicode characters (e.g ツ, ▼, ™, etc) will fail to open**
### Supported File Types  
See [Files IO in CImg](http://cimg.eu/reference/group__cimg__files__io.html)  
_ImageMagick not required for PNG support as CImg is configured to use libpng_  
**The encoded image will always be converted to png**
## Encoding/decoding with a key/password (PARTIALLY OUTDATED)
* Make sure there's a file named `ImageDeenKey.txt` in the program's working directory with your desired key/password.  
_The absence of a trailing newline will disable the prompt and cause all newly encoded images to be unkeyed_
* Encode/decode as normal but answer with 'Y' when it prompts you whether you'd like to use a key or not.  