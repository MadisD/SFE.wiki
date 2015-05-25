Esmalt minimiseerisime CSS failid. 
 
### Enne:  
-------------------------------------------------------  
![](http://www.upload.ee/image/4721360/minifycss.PNG)  
### Pärast:  
-------------------------------------------------------
![](http://www.upload.ee/image/4721363/csspass.PNG)  
-------------------------------------------------------
Seejärel lisasime css failidele kehtivusaja, et nad salvestataks vahemällu. See tagab selle, et neid ei laeta koguaeg uuesti. Selleks lisasime vastava mooduli [htaccess faili](https://github.com/MadisD/SFE/blob/master/WebProject/.htaccess#L1).    
### Enne:  
------------------------------------------------------- 
![](http://www.upload.ee/image/4721394/browsercaching.PNG)
### Pärast:  
------------------------------------------------------- 
![](http://www.upload.ee/image/4721397/cachingpass.PNG)
-------------------------------------------------------  
Edasi kasutasime htaccessis [deflate moodulit](https://github.com/MadisD/SFE/blob/master/WebProject/.htaccess#L27), et pakkida css- ja html failid väiksemaks. Koos sellega sai ka html failide minimiseerimise nõue täidetud.  
### Enne:  
-------------------------------------------------------  
![](http://www.upload.ee/image/4743321/compression.PNG)  
  
![](http://www.upload.ee/image/4743322/minifyhtml.PNG)  
### Pärast:  
-------------------------------------------------------  
![](http://www.upload.ee/image/4743323/compressionpass.PNG)  
  
![](http://www.upload.ee/image/4743324/minifyhtmlpass.PNG)  
-------------------------------------------------------  
CSS laadimise optimiseerimist me ei teinud, kuna siis ei oleks css kujundus enam sisust eraldatud   
-------------------------------------------------------  
### Lõpptulemus:  
![](http://www.upload.ee/image/4743335/mobile.PNG)  
![](http://www.upload.ee/image/4743336/desktop.PNG)  
  
![](http://www.upload.ee/image/4743337/userexp.PNG)