# Born Digital Preservation Lab at Indiana University  

Working at the Born-Digital Preservation Lab at Indiana University, I created several simple Python scripts to process items. 

The 'BDPL Inventory' script analyzes the contents of a folder/ directory and, using Python "Magic" (i.e. basically -nix "File" for Python, which will work on Windows), outputs a CSV with technical data about its contents. It also generates md5 checksums, and creates comparison files. If the script is run before and after a file transfer, the comparison files can be compared (using the -nix diff command) to see if anything was lost in transit.

The script 'IU Game Saver' was written to enable access to IU's Media Services' collection of legacy PC computer games. It solves the problem of retaining Users' saved games files that were created on a public computer. It saves Users' games to a folder on their desktop. Before logging out Users can save this folder on removable media, upload it to a cloud, or email it to themselves. When they log-in later, they can load these saved games and continue playing.

