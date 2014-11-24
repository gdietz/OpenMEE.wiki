dynamic load libraries environment variables:
https://developer.apple.com/library/mac/documentation/Darwin/Reference/ManPages/man1/dyld.1.html


On launch (mac_prelaunch) we have to find all the .so files in the R directory (within the launch directory) via os.walk and then make that a commas-separated list that we can pass to DYLD_FALLBACK_LIBRARY_PATH.

Find \*.so from command lines:

    find . -name "*.so"

Instead of above, lets just try coping the R start script from /opt/local/bin/R to the application directory and change the references to /opt/local/.... to the application directory or just, do the same sort of things to the path as the R script does... via python environment variable setting, then, just make a stub to call R