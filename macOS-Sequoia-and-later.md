# Grisbi is damaged

The Grisbi application is NOT signed by an official Apple developer key. This is because being an Apple developer costs 100 € per year.

On macOS Sequoia and later, if you try to start the Grisbi application from the disk image (`.dmg` file) you will get the error:

!["Grisbi" is damaged and can't be opened. You should eject the disk image.](https://grisbi.sourceforge.net/wiki/2026/grisbi_2026_1.png)

The image says:
"Grisbi" is damaged and can't be opened. You should eject the disk image.

***

If you copy the Grisbi application and start to run it you get the error:

!["Grisbi" is damaged and can't be opened. You should move it to the Bin.](https://grisbi.sourceforge.net/wiki/2026/grisbi_2026_2.png)

The image says:
"Grisbi" is damaged and can't be opened. You should move it to the Bin.

This is because of Gatekeeper and Notarisation macOS security.

## Solution

1. Eject any mounted Grisbi volume

2. Open a Terminal window and run the command:

```
xattr -d com.apple.quarantine ~/Downloads/Grisbi-*.dmg
```

![](https://grisbi.sourceforge.net/wiki/2026/grisbi_2026_3.png)

It will fix the problem.

3. Reopen the `Grisbi-*.dmg` file

4. You can now install and run Grisbi
