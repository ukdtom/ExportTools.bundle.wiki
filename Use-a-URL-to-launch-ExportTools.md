# ![Logo](https://github.com/ukdtom/ExportTools.bundle/blob/master/Wiki/ExportTools/Home/Icon-48x48.png) Use a URL to launch ExportTools

For the adventurous among you, you can run ExportTools by using a simple URL.

This is the URL template you need to use. (No it's not a real URL, it's just a template)

`http://IP-OF-PMS:32400/applications/ExportTools/launch?title=TITLE-OF-SECTION&X-Plex-Token=MY-TOKEN`

Before this URL will work, you must replace the following:

1. IP-OF-PMS - replace this with the IP address of your Plex server machine.
2. TITLE OF SECTION - replace with the name of the Plex library you wish to export.
3. MY-TOKEN - replace this with your Plex Token

**Note:** You must have ExportTools v2.0.0.1 or later installed for the URL to work.

**Note:** After entering the URL your browser will display a blank page. You should check your output destination for the .csv or .xlsx file.

---

`http://192.168.0.12:32400/applications/ExportTools/launch?title=Movies%204K&X-Plex-Token=zp7QZSowk_M-25_NpTrx`

The above is an example of what your URL could look like.
**Note:** the Plex Token is not a real token.

Go here to find your Plex Token: [finding-an-authentication-token-x-plex-token](https://support.plex.tv/articles/204059436-finding-an-authentication-token-x-plex-token/)

**Note:** DO NOT show anyone your Plex Token. It is unique to your machine and anyone that has that token can wreak havoc on your server, so keep it hidden!

**Note:** If your library name contains a space or any foreign characters, then use this https://www.urlencoder.org/ to discover how to encode the name in your URL. Also note that FireFox may auto-correct the URL, but do not be alarmed, the URL will work just the same.

---

[[Home|Home]] | [[Back|Play-Lists-Export-Level]] | [[Next|Trouble Shooting]]
