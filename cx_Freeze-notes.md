dynamic load libraries environment variables:
https://developer.apple.com/library/mac/documentation/Darwin/Reference/ManPages/man1/dyld.1.html


On launch (mac_prelaunch) we have to find all the .so files in the R directory (within the launch directory) via os.walk and then make that a commas-separated list that we can pass to DYLD_FALLBACK_LIBRARY_PATH.

Find \*.so form command lines:

    find . -name "*.so"