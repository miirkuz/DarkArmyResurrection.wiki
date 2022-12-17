To use this mod, you need [Cemu](https://cemu.info/) version 1.26.2f or 1.27.1, [Python 3.8.10](https://www.python.org/downloads/release/python-3810/) and [BCML](https://gamebanana.com/tools/6624) version 3.9.27 or higher. Once you have all of the above programs installed and set up correctly, you just download [Dark Army Resurrection](https://gamebanana.com/mods/343366) and just double click on the bnp files and an options menu will show, for a depth description of those options read the [Install Options](https://github.com/miirkuz/DarkArmyResurrection/wiki/Install-Options) page. Once DAR is installed, make sure that DAR has higher priority than big mods like Second Wind. This mod require the 'extended memory' graphic pack option in Cemu so make sure to enable it. It is also highly reccomended to install [Ganon Sleeps](https://gamebanana.com/mods/92037) mod, alternate version (filename: [breathofthewild_ganonsleepsalt.zip](https://gamebanana.com/mods/download/92037#FileInfo_676106)) in order to prevent Panic Blood Moons.
# Troubleshooting
After installing, if the game randomly crash after a couple of minutes of playing, you may try one of those methods which works great with me.

**1st method**
* Go to your BCML folder, then open the 'merged' folder and delete its content.
* Open BCML and click on the 'Remerge' button

**2nd method**
* Uninstall BCML, open a teminal and type: pip uninstall bcml
* Uninstall Python from your pc
* Download and install Python 3.8.10 from [here](https://www.python.org/downloads/release/python-3810/)
* Make sure to select 'Add Python to Path' during Python installation
* Install BCML, open a terminal and type: `pip install bcml`

**3rd method**

If you still get problems try to repeat 2nd method but when you are installing BCML, type: `pip install bcml==3.9.27`

This version of BCML is the one I used for testing the mods, it runs perfectly.