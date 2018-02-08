On Linux, building the tool produces not only the regular and the test executable, but also the Dnscap extension "ithicap" (libithicap.so). This can be used as any other Dnscap extension, as in:
~~~
dnscap <dnscap-parameters> -P /path/to/libithicap.so -o <ithi-capture-file.csv>
~~~
The "-o" parameter specifies the output file, in CSV format. The "-P" parameter specifies the location of the "ithicap" extension; this depends on how you installed ithitools. The dnscap parameters provide parameters of the capture.

Dnscap is maintained by [DNS-OARC](https://www.dns-oarc.net/). One option is to clone and build [from github](https://github.com/DNS-OARC/dnscap). Another option is to [get the tarball from DNS-OARC](https://www.dns-oarc.net/tools/dnscap), and to follow the build step specified in the [DNSCAP README on GitHub](https://github.com/DNS-OARC/dnscap/blob/develop/README.md).