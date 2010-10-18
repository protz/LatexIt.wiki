Many people seem to be having trouble running LatexIt! properly with their Macs, due to their systems <b>being improperly configured</b>.

<h1>Quick workaround</h1>

* Quit Thunderbird
* Open a Terminal, type <code>/Applications/Thunderbird.app/Contents/MacOS/thunderbird-bin</code> then Enter
* In Tools > Add-ons > Latex It! > Preferences, open the autodetection dialog again and check that everything is green
* Enjoy.

The reason is, although your $PATH environment variable is set properly when opening a Terminal, it is not when running Thunderbird from the dock.

<h1>Permanent fix</h1>

Coming...