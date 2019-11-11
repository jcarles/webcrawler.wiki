# Contingut audiovisual

* En cas de que hagués hagut de tractar contingut audiovisual a l'hora de tractar una foto es faria de la següent manera:
* 
``
*import urllib
*resource = urllib.urlopen("nomdelfitxer.jpg")
*output = open("file01.jpg","wb")
*output.write(resource.read())
*output.close()
``
*Es a dir, recollint del html la url de la foto i obrint un fitxer d'escriptura on escriure el contingut de la url.