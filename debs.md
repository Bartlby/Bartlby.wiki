NOTES: if you are going to use the binary packages

binarys will be installed in

-   **/opt/bartlby/**
-   **/opt/bartlby-agent/**

sample session:

    devcenter:/usr/local/src# dpkg -i bartlby-core-X.Y.Z-1.deb
    # answer the questions
    devcenter:/usr/local/src# dpkg -i bartlby-php-X.Y.Z-1.deb
    devcenter:/usr/local/src# dpkg -i bartlby-agent-X.Y.Z-1.deb
    # answer the questions
    devcenter:/usr/local/src# dpkg -i bartlby-plugins-X.Y.Z.deb

You also have to download the source package (correct version) and
copy the **bartlby-ui** folder to your HTDOCS

after that run
[http://localhost/bartlby-ui/](http://localhost/bartlby-ui/ "http://localhost/bartlby-ui/")



