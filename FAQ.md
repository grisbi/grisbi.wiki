# Frequently Asked Questions

## Where are the Preferences menu on Gnome?

Go in the menu at the **top** of the screen:

![](https://en.grisbi.org/public/Preferences.png)

You may also need to change Gnome Tweaks configuration to disable the "Application Menu" in the "Top Bar" section.

![](https://en.grisbi.org/public/tweaks.png)

## macOS

### Catalina

Because of the improved security in Catalina Grisbi can't access documents in your `~/Documents/` and some other user directories.

Grisbi **can** access documents in the user home directory. So for now you can move your `.gsb` files in your home directory.

A bug is already opened at http://www.grisbi.org/bugsreports/view.php?id=1952. Grisbi Developers are working on it.

### How to start Grisbi in another language?

If your macOS is configured to use a non English language (French or Japanese) but you want to have Grisbi in English do in a Terminal window:
```
$ defaults write org.grisbi.Grisbi AppleLanguages '("en-AU")'
```
See also "[Is it possible to launch a program in a specific language?](https://apple.stackexchange.com/questions/245/is-it-possible-to-launch-a-program-in-a-specific-language)"

## Mailing lists

For developers:
- Development list: devel@listes.grisbi.org at http://listes.grisbi.org/mailman/listinfo/devel
- grisbi-documentation - gestion de la documentation de grisbi: grisbi-documentation@framalistes.org at https://framalistes.org/sympa/info/grisbi-documentation

For users:
- User list: user@listes.grisbi.org at http://listes.grisbi.org/mailman/listinfo/user
- French user list: user-french@listes.grisbi.org at http://listes.grisbi.org/mailman/listinfo/user-french

## How to use a Grisbi file from version 1.1.x (or newer) with a previous version or Grisbi?

Open the account `.gsb` file using gedit (or equivalent editor) and replace the lines:

         File_version="1.2.1"
         Grisbi_version="1.1.95"
by

         File_version="0.6.0"
         Grisbi_version="1.0.2"

You may have to also update some Grisbi options.

## How to build Grisbi?

If you want to (re)build Grisbi from the source code, you can follow [these instructions](https://github.com/grisbi/grisbi/wiki/Compiler-grisbi-sous-linux-avec-GTK-2-ou-GTK3) (in French).