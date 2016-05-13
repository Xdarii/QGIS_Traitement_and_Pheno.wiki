##Prétraitements
###Découper 

Les données  téléchargées étant dans la majeur partie des cas trop grandes pour notre zone d'études nous avons pris soin de fournir à l'utilisateur la possibilité de découper sa zone en fonction d'un fichier shape (.shp) qui délimite sa zone d'études.
###Interpolation

L'option prétraitement en plus de l'option de découpage dispose d'une fonctionnalité d'interpolation.
Cette option permet de ramener toutes les images du NDVI à un intervalle de 16 jours si cela n'est pas le cas. C’est-à-dire en interpolant on s’assure que tous les pixels d’une image soient pris à la même date et que successivement les images soient à un intervalle de 16 jours.
En plus d’interpoler les images cette option propose de filtrer les images en sorties dans le cas où nous avons affaire à des images bruitées. 

###Lissage
Une option de filtrage est également disponible pour ce qui souhaiterais uniquement lisser les données qu'ils disposent que ce soit du MODIS ou autres satellites.