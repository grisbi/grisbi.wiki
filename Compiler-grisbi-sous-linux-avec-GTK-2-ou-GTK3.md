Cette procédure donne tous les éléments (en principe !) pour compiler Grisbi 1.0 avec GTK2 ou Grisbi 1.1 avec GTK3.

Si des informations manquent ou ne sont pas assez claires, merci de me le signaler à :
Jean-Luc DUFLOT jielbil@jld78.fr

AVANT DE COMPILER AVEC GTK2

Un certain nombre de bibliothèques sont nécessaires pour compiler Grisbi avec toutes ses fonctionnalités.
    en base : glib2-devel, gtk2-devel, gettext, libtool, intltool
    en option : libxml2-devel, openssl-devel, libofx-devel
	pour avoir les graphiques à partir de la version 0.9.5 : libgofficexx-devel

Le nom peut changer en fonction de votre distribution et on peut avoir “lib64…..” pour les versions 64 bits.

Pour Ubuntu et Debian :
    en base : libglib2.0-dev, libgtk2.0-dev, gettext, libtool, intltool
    en option : libxml2-dev, libssl-dev, libofx-dev
	pour avoir les graphiques avec la version 0.9.5 : libgoffice-xx-dev

Pour Archlinux :
Les bibliothèques de développement sont incluses dans les bibliothèques standard, donc il vous suffit d'avoir installé glib2, gtk2, openssl et libofx.