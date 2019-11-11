## Contingut audiovisual

* En cas de que hagués hagut de tractar contingut audiovisual a l'hora de tractar una foto es faria de la següent manera:

``import urllib
resource = urllib.urlopen("nomdelfitxer.jpg")
output = open("file01.jpg","wb")
output.write(resource.read())
output.close()``

* Es a dir, recollint del html la url de la foto i obrint un fitxer d'escriptura on escriure el contingut de la url.


## Selenium

Selenium és una eina que automatitza la interacció amb una web. Combinada amb Python permet la programació de web scrapping de pàgines més complicades, que inclouen links Javascript per exemple, ja que es pot interactuar amb els links (com ara prement un botó emulant la interacció de l'usuari, per accedir a una part diferent de la web)

* Per exemple:

``driver = webdriver.Firefox()
driver.implicitly_wait(30)
driver.get(url)
python_button = driver.find_element_by_id('MainContent_uxLevel1_Agencies_uxAgencyBtn_33') #FHSU
python_button.click() #click fhsu link``



