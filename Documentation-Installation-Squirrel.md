# Installation et configuration de Squirrel

1. Téléchargez Squirrel : [Lien direct vers Squirrel](https://downloads.sourceforge.net/project/squirrel-sql/1-stable/3.8.0/squirrel-sql-3.8.0-standard.jar?r=http%3A%2F%2Fsourceforge.net%2Fprojects%2Fsquirrel-sql%2Ffiles%2F1-stable%2F3.8.0%2Fsquirrel-sql-3.8.0-standard.jar%2Fdownload&ts=1508098059&use_mirror=netcologne)  
2. Installez Squirrel : squirrel-sql-<version>-install.jar  
3. Localisez le fichier hsqldb.jar dans amapj/WebContent/WEB-INF/lib   
4. Copiez collez le fichier précédent dans `C:\Program Files\squirrel-sql\lib` si vous avez installé Squirrel dans `C:\Program Files\`  
5. Ouvrez le Squirrel « fichier de commande » :   
![](http://rss.joomeo.com/f0577874f7ee2fd3151d47a2c001b23f/large/150398651.jpg?unid=150398651)
6. Ouvrez le menu Aliases :   
![](http://rss.joomeo.com/f0577874f7ee2fd3151d47a2c001b23f/large/150398648.jpg?unid=150398648)
7. Cliquez sur "nouveau" :   
![](http://rss.joomeo.com/f0577874f7ee2fd3151d47a2c001b23f/large/150398645.jpg?unid=150398645)
8. Remplissez les champs comme suit :   
![](http://rss.joomeo.com/f0577874f7ee2fd3151d47a2c001b23f/large/150398639.jpg?unid=150398639)
> Name : `AMAP`  
> Driver : `HSQLDB Server`  
> URL : `jdbc:hsqldb:hsql://localhost:9005/amap1`  
> UserName : `SA`  
> Password : `« vide »`
9. Cliquez sur OK  
10. Connectez-vous à AMAP, ouvrez BD Public et déroulez la branche Public pour accéder à l’interface suivante :   
![](http://rss.joomeo.com/f0577874f7ee2fd3151d47a2c001b23f/large/150398663.jpg?unid=150398663)