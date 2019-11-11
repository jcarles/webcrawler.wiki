# Contingut audiovisual

* En cas de que hagués hagut de tractar contingut audiovisual a l'hora de tractar una foto es faria de la següent manera:
``
import urllib
resource = urllib.urlopen("http://www.digimouth.com/news/media/2011/09/google-logo.jpg")
output = open("file01.jpg","wb")
output.write(resource.read())
output.close()
``