This page lists some common questions and solutions for using the javawebstart utility. Please note that this page is a both a work in progress and a work in motion (as some things regularly change).

# The application throws a strange error after upgrading to Node 16 or later.
> You may have to reinstall or rebuild the package in order to rebuild the `libxmljs2` library. (`npm -g rebuild javawebstart`)

# The jar file is not started after producing the message "Jar not (correctly) signed."
> If the Jar file does not have a signature, it won't be run unless you use the `--trust` flag.