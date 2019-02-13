Cette procédure donne tous les éléments (en principe !) pour compiler Grisbi 1.0 avec GTK2 ou Grisbi 1.1 avec GTK3.

Si des informations manquent ou ne sont pas assez claires, merci de me le signaler à :
Jean-Luc DUFLOT jielbil@jld78.fr

## AVANT DE COMPILER AVEC GTK2

Un certain nombre de bibliothèques sont nécessaires pour compiler Grisbi avec toutes ses fonctionnalités.
* en base : glib2-devel, gtk2-devel, gettext, libtool, intltool
* en option : libxml2-devel, openssl-devel, libofx-devel
* pour avoir les graphiques à partir de la version 0.9.5 : libgofficexx-devel

Le nom peut changer en fonction de votre distribution et on peut avoir “lib64…..” pour les versions 64 bits.

Pour Ubuntu et Debian :
* en base : libglib2.0-dev, libgtk2.0-dev, gettext, libtool, intltool
* en option : libxml2-dev, libssl-dev, libofx-dev
* pour avoir les graphiques avec la version 0.9.5 : libgoffice-xx-dev

Pour Archlinux :
Les bibliothèques de développement sont incluses dans les bibliothèques standard, donc il vous suffit d'avoir installé glib2, gtk2, openssl et libofx.

Note importante :

Le chiffrement du fichier de comptes permet de ne le lire et le
modifier que si vous connaissez le mot de passe ; par défaut, il n’est pas chiffré ;

ATTENTION : il n’existe aucune méthode pour récupérer un fichier chiffré dont on a perdu le mot de passe.

ATTENTION : pour une raison inconnue, l’utilisation de cette fonction de Grisbi sous Windows peut rendre le fichier de comptes totalement inutilisable ; il est donc recommandé de faire des sauvegardes très souvent, ou mieux encore, de ne pas l’utiliser : son utilisation est à vos risques et périls !


## COMPILATION DE GRISBI AVEC GTK2

NOTE : Le dépôt des sources à jour de grisbi toutes versions est maintenant sur GitHub. Il faut donc changer de dépôt et refaire un git clone.

Vous pouvez vouloir utiliser Grisbi pour vous seul, ou bien pour plusieurs utilisateurs.
 
Dans les deux cas, il est conseillé de créer un répertoire dans votre dossier personnel, par exemple devel/ ; mais comme vous pourriez vouloir compiler aussi Grisbi avec GTK3, il faudra avoir deux répertoires séparés, donc créer un sous-répertoire grisbi_gtk2 ; dans votre dossier personnel, entrez :

`$ mkdir -p devel/grisbi_gtk2`

La compilation va se passer dans ce répertoire.


### 1- Récupération des sources dans le dépôt git

Dans un terminal, entrez :

`$ cd devel/grisbi_gtk2`

Effacez ou renommez le répertoire grisbi, s’il existe. Un autre répertoire grisbi sera créé au moment de la récupération des sources.

Et récupérez les sources :

`$ git clone https://github.com/grisbi/grisbi.git`

puis :

`$ cd grisbi`

Pour compiler la version 1.0.x de grisbi vérifiez que :

`$ git branch`
 
renvoie bien, avec l’astérisque :

```
	* grisbi-1.0.x
  	  grisbi-gtk3-2
  	  master
```
Si ce n’est pas le cas entrez :

`$ git checkout grisbi-1.0.x`

qui renvoie :

```
	Basculement sur la branche 'grisbi-1.0.x'
	Votre branche est à jour avec 'origin/grisbi-1.0.x'.
```

## 2- Mise à jour du dépôt git

Pour avoir la dernière version de développement il faut mettre régulièrement à jour votre dépôt. Allez dans le répertoire des sources, ici `~/devel/grisbi_gtk2`.

Dans un terminal, nettoyez les sources :

`$ make clean && make distclean`

puis mettez à jour les sources :

`$ git pull --rebase`


### 3- Compilation

Nous partons de l’exemple que l'utilisateur est ici gilles et que vous êtes dans le répertoire ~/devel/

```
$ cd grisbi_gtk2/grisbi
$ ./autogen.sh
```

Une fois cela fait, suivant que Grisbi sera utilisé par vous seul, ou par plusieurs utilisateurs il faut indiquer un chemin différent dans la commande configure.

Pour l'usage par vous seul, l'installation sera faite dans un sous-répertoire du répertoire devel/grisbi_gtk2 ; entrez :

`$ ./configure --prefix=/home/gilles/devel/grisbi_gtk2/grisbi-compil/`

Pour l'usage par plusieurs utilisateurs, l'installation sera faite dans le répertoire par défaut /usr/local/ ; entrez :

`$ ./configure`

Ensuite, compilez le source ; si vous avez un processeur multicœurs, vous pouvez l'indiquer à la commande make par l'option -jN, avec N égal au nombre de cœurs+1 ; par exemple, pour 4 cœurs, entrez make -j5 ; la compilation sera alors beaucoup plus rapide :

`$ make`


### 4- Installation du code compilé

Pour Mageia, Fedora, etc. :

`$ su`

[mot de passe administrateur]

`# make install`

Pour Ubuntu :

`$ sudo make install`

[mot de passe utilisateur]


### 5- Lancement de Grisbi

Pour l'usage par vous seul, dans votre dossier personnel, entrez :

`$ ~/devel/grisbi_gtk2/grisbi-compil/bin/grisbi`

Pour l'usage par plusieurs utilisateurs, vérifiez le contenu de la variable $PATH par :

`$ echo $PATH`

qui doit retourner quelque chose comme :

`/usr/local/bin:/usr/bin:/bin:/usr/local/games:/usr/games`

Si le chemin /usr/local/bin manque, ajoutez-le par :

`$ export PATH=$PATH:/usr/local/bin`

puis vérifiez.

Puis lancez Grisbi :

`$ grisbi`




## AVANT DE COMPILER AVEC GTK3

Vous avez déjà installé les dépendances pour GTK2 (voir plus haut), et ce n'est pas spécialement la peine de les supprimer, surtout si vous utilisez aussi Grisbi 1.0. Donc, vérifiez bien qu’elles sont installées, et EN PLUS, installez les dépendances pour GTK3 :

Pour Ubuntu ou Debian :

* libgtk-3-dev et libgtk-3-bin

* libgsf-1-dev 

* libdbus-1-dev      (n’existe pas dans Debian)

* dconf-editor      (permet de voir les options de grisbi)

* gsettings-desktop-schemas

* libproxy1-plugin-gsettings

* libofx-dev      (Option)

* libgoffice-0.10-dev      (Option)

Pour Debian :

* gtk-sharp3

* libdbusmenu-gtk3-dev 

Au cas où il vous faudrait importer un fichier crypté, il faut installer libssl-dev pour pouvoir l’ouvrir.


## COMPILATION DE GRISBI 1.1 AVEC GTK3

Pour l'instant Grisbi avec GTK3 ne peut être installé que dans le répertoire /usr/local/, donc pour plusieurs utilisateurs.

Ici aussi, il est conseillé de créer un répertoire dans votre dossier personnel, par exemple devel/ ; mais comme vous pourriez vouloir compiler aussi Grisbi avec GTK2, il faudra avoir deux répertoires séparés, donc créer un sous-répertoire grisbi_gtk3 ; dans votre dossier personnel, entrez :

```
$ mkdir devel/
$ cd devel
$ mkdir grisbi_gtk3
```

La compilation va se passer dans ce répertoire.

Vous pouvez compiler la version master sur github :

https://github.com/grisbi/grisbi

ou la version en cours de développement (voir Pierre Biava) :

https://github.com/pierre-biava/grisbi 

mais par contre elle sera un peu plus risquée.

ATTENTION : le format du fichier de compte est impacté. Ainsi il n'est plus possible de chiffrer le fichier de compte et les icônes personnalisées ne sont plus intégrées dans ce fichier. Il y a d'autres détails que je vous laisse découvrir.

Le passage d'un fichier version 0.6.0 à la version 1.1.1 ne change pas l'essentiel des données. Ainsi revenir en arrière est possible moyennant une légère modification du fichier de comptes (voir en fin de ce document).

Pour ce qui concerne les bogues il y en a nécessairement, et si vous en trouvez signalez-les SVP. D'ailleurs ça permettra de vérifier si Mantis fonctionne encore ou s'il faut migrer vers autre chose.


### 1- Récupération des sources dans le dépôt git

Dans un terminal, entrez :

`$ cd devel/grisbi_gtk3`

Effacez ou renommez le répertoire grisbi, s’il existe. Un autre répertoire grisbi sera créé au moment de la récupération des sources.

Pour la version master :

`$ git clone https://github.com/grisbi/grisbi`

Pour la version en cours de développement :

`$ git clone https://github.com/pierre-biava/grisbi.git`


### 2- Mise à jour du dépôt git

Pour avoir la dernière version de développement il faut mettre régulièrement à jour votre dépôt. Allez dans le répertoire des sources, ici ~/devel/grisbi_gtk3.

Dans un terminal, nettoyez les sources :

`$ make clean && make distclean`

puis mettez à jour les sources :

`$ git pull –rebase`


### 3- Compilation dans devel/grisbi_gtk3 et installation dans /usr/local/

Vérifiez le PATH :

`$ echo $PATH`

qui retourne :

`/usr/local/bin:/usr/bin:/bin:/usr/local/games:/usr/games`

Si le chemin /usr/local/bin manque, ajoutez-le par :

`$ export PATH=$PATH:/usr/local/bin`

puis vérifiez-le.

Pour la version master uniquement, vérifiez la branche :

```
$ cd grisbi
$ git branch

	grisbi-1.0.x
  	grisbi-gtk3-2
	* master
```

Si l’étoile pointe vers grisbi-1.0.x entrez :

```
$ git checkout master

	Basculement sur la branche 'master'
	Votre branche est à jour avec 'origin/master'.

$ make clean && make distclean

$ ./autogen.sh

$ ./configure

$ make -j5
```

(l’option -j5 est pour pour 4 cœurs, sinon voir man make)


### 4- Installation du code compilé

Pour Mageia, Fedora, etc. :

`$ su`

[mot de passe administrateur]

`# make install`

Pour Ubuntu :

`$ sudo make install`

[mot de passe utilisateur]


### 5- Lancement de Grisbi 1.1 avec GTK3

Lancez grisbi par :

`$ grisbi`

Le PATH fait que c'est le grisbi installé dans /usr/local qui est exécuté (si vous voulez lancer Grisbi 1.0 avec GTK2, voir la section correspondante plus haut).

La page d'accueil de Grisbi 1.1 apparaît avec la barre de menus et des pavés au milieu : Nouveau, Ouvrir, Importer en haut et un ou plusieurs pavés portant le nom des fichiers de compte récemment utilisés. 

Vérifiez que le menu Aide - À Propos affiche bien sa version 1.1.x et la version GTK3.x.x

IMPORTANT : Si vous ouvrez le fichier de comptes original (celui utilisé avec l'ancien grisbi 1.0 avec GTK2), par exemple Mescomptes.gsb, il faut tout de suite l'enregistrer sous un autre nom, par exemple Mescomptes_GTK3.gsb , car Grisbi avec GTK3 peut convertir un fichier de Grisbi en GTK2, mais pas l'inverse, et vous pourriez vous retrouver avec un fichier de comptes inutilisable par Grisbi en GTK2.