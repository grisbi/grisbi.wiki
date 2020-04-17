# Run Grisbi for the first time

The application is not signed by an official developer. This is because to be an official developer you have to pay each Apple year.

So you may get this error dialog:

![](http://grisbi.sourceforge.net/wiki/grisbi1.png)

You need to configure security to accept to run Grisbi. Open "System Preferences..." and select "Security and Privacy":

![](http://grisbi.sourceforge.net/wiki/grisbi2.png)

Check the name of the blocked application is Grisbi and click on "Open anyway":

![](http://grisbi.sourceforge.net/wiki/grisbi3.png)

The the system should display a new dialog. Click on "Open" to start Grisbi:

![](http://grisbi.sourceforge.net/wiki/grisbi4.png)

# Access to files in the "Documents" directory

Because of the improved security in Catalina Grisbi can't access documents in your `~/Documents/` and some other user directories.

Grisbi **can** access documents in the user home directory. So for now you can move your `.gsb` files in your home directory.

A bug is already opened at https://www.grisbi.org/bugsreports/view.php?id=1952. Grisbi Developers are working on it.