OpenMEE depends on Qt4 since it uses the QDesktopServices class, if we upgrade to Qt 5, these instances will have to be changed to use QStandardLocation instead

It might be necessary to make sure you're NOT building OpenMEE as an administrator in windows