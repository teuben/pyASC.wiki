# Automator Command Line Arguments

**Note: This isn't finished yet.  Features are subject to change.**

- -d: Directory.  Where you want to save the pictures the camera takes.  *String length currently capped at 100.*
- -t: Template for file name.  Default is "IMG%05d.fits"
- -o: Observatory name.  Recorded in the FITS header.
- -e: Length of desired exposure time in seconds.
- -s: Sleep time in between taking images. *Not sure if this is implemented yet.*
- -n: Number of images to take.
- -i: Initial index for the file name.  Basically what number you want to start counting at in your file names.  Default starts at zero.
- -f: Overwrite.  Defaults to false.  *Currently throws an error if the name of the file the camera is currently writing matches the name of a file in the directory it's writing to.*
- -v: Verbose.  *Not yet implemented.*