##Lahendusvõtted
HTML kehtivus (1p)  
CSS kehtivus (1p)   
Kujundus, sisu ja loogika eraldatud (1p)  
  
  
1.2 [Andmebaasi andmete esitamine, JOIN lause](https://github.com/MadisD/SFE/blob/master/WebProject/application/models/Form_read_model.php#L43)  
1.3 [Agregeeritud andmete esitamine](https://github.com/MadisD/SFE/blob/master/WebProject/application/models/Form_statistic_model.php#L20)  
1.5 Andmete surumine  
    Töötab uue kasutaja lisamisel. Näitab kasutajate lehel uut kasutajat.  
3.2 Meldimise (i.k. log in) järel näidatakse lehte, millele kasutaja soovis minna, st. millele viidati  
4.1 Autoriseerimine, st. ainult meldinutele kättesaadav funktsionaalsus ja sisu  
5.1 Automaattestid (1p)  
5.2 Jõudlustestid (1p)  
 
  
##Automaattestid  
Automaattestide loomiseks kasutasime Seleniumi IDE 2.9.0 versiooni koos FireFox'iga. Testid sai loodud salvestusfunktsiooni kasutades. Testid asuvad kaustas automaattestid.

Testisime:  
1. Formide loomine  
2. Google autentimine  
3. Sisse logimine tavakasutajaga  
4. Registreerimine  

##Jõudlustestid  
[Jõudlustest](https://github.com/MadisD/SFE/blob/master/WebProject/j%C3%B5udlustestid/OMA.jmx)  
[Tulemused](https://github.com/MadisD/SFE/blob/master/WebProject/j%C3%B5udlustestid/omaTest.PNG)  
[Tulemuste graaf](http://www.upload.ee/image/4721292/graph.PNG)  
Sinine joon näitab aktiivsete kasutajate arvu ning roheline joon aega, kaua lehe laadimisega läks.

Jõudlustestid sai tehtud nii, et peale lehel ringi liikumise prooviksid nad ka olemasoleva küsitluse täitmist. Testid asuvad kaustas jõudlustestid.



