# How to start Grisbi in another language?

If your macOS is configured to use a non English language (French or Japanese) but you want to have Grisbi in English then do in a Terminal window:

```
$ defaults write org.grisbi.Grisbi AppleLanguages '("en-AU")'
```

See also "[Is it possible to launch a program in a specific language?](https://apple.stackexchange.com/questions/245/is-it-possible-to-launch-a-program-in-a-specific-language)"

# Access to Documents and other user folders

On Catalina and later versions of macOS the first time Grisbi tried to access the Documents folder you will get this dialog:

![](https://grisbi.sourceforge.net/wiki/grisbi21.png)

macOS will then store the user decision in the Security & Privacy preferences. To change your decision to to System Preferences and then in Security & Privacy:

![](http://grisbi.sourceforge.net/wiki/grisbi22.png)

Select the Privacy tab and then the Files and Folders section:

![](https://grisbi.sourceforge.net/wiki/grisbi23.png)

You can then grant or deny access to your directories.

# Run Grisbi for the first time (malicious software)

The application is not notarized. Apple has not checked the binary does not contain malicious software.

So you may get this error dialog:

![](https://grisbi.sourceforge.net/wiki/grisbi11.png)

To open Grisbi just do Control-clic on the icon and select Open in the pull-down menu:
![](https://grisbi.sourceforge.net/wiki/grisbi12.png)

Then select Open again:
![](https://grisbi.sourceforge.net/wiki/grisbi13.png)

# Run Grisbi for the first time (unknown developer)

The application is not signed by an official developer. This is because to be an official developer you have to pay each Apple year.

So you may get this error dialog:

![](https://grisbi.sourceforge.net/wiki/grisbi1.png)

You need to configure security to accept to run Grisbi. Open "System Preferences..." and select "Security and Privacy":

![](http://grisbi.sourceforge.net/wiki/grisbi2.png)

Check the name of the blocked application is Grisbi and click on "Open anyway":

![](https://grisbi.sourceforge.net/wiki/grisbi3.png)

The the system should display a new dialog. Click on "Open" to start Grisbi:

![](https://grisbi.sourceforge.net/wiki/grisbi4.png)

## Apple documentation

* [Safely open apps on your Mac](https://support.apple.com/en-us/HT202491)
* [Ouvrir des applications en toute sécurité sur votre Mac](https://support.apple.com/fr-fr/HT202491)