On Linux, building the tool produces not only the regular and the test executable, but also the Dnscap extension "ithicap" (libithicap.so). This can be used as any other Dnscap extension, as in:
~~~
dnscap <dnscap-parameters> -P /path/to/libithicap.so -c -o <ithi-capture-file.csv>
~~~
The "-o" parameter specifies the output file, in CSV format. The "-P" parameter specifies the location of the "ithicap" extension. The dnscap parameters provide parameters of the capture.