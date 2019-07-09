The Plex Webclient version 3.104.1 and above no longer provides a graphical interface to operate ExportTools.

Ref: https://forums.plex.tv/t/plex-web/20528/282

You should also update ExportTools to version 2.0.0.1 or above.

To use ExportTools with Webclient 3.104.1 or above, first you must go to `Plex settings > server > plugins` and then move your mouse over the ExportTools icon and click on the Gear icon, as shown in the red box in the image below.

![](https://github.com/ukdtom/ExportTools.bundle/blob/master/Wiki/ExportTools/Important/1-GearIcon.png)

This will open the settings page.

---

You will notice that the first entry on the settings page is named `Select Library to export, and click Save`.

![](https://github.com/ukdtom/ExportTools.bundle/blob/master/Wiki/ExportTools/Important/2-ExportToolsSettings.png)

In this, during first run, or if you added or deleted a library, select `*** Reload Library List ***` and then hit the save button at the bottom of the page.
Doing above, might generate an error, but simply ignore that, and return to the settings

Then the `Select Library to export, and click Save` will contain a list pf all your libraries,so simply select the one you wants to export, and then press the save button

Then go to your selected output directory, and you'll find your output file as well as a staus file named `*ExportTools-Status*` that will have it's filename updated for every 10 items