Participation in the ITHI study requires installing capture scripts on the participating servers. These scripts typically use the DNSCAP utility and the ITHICAP plugin. The software must be installed before testing or running the capture scripts.

* Dnscap is maintained by [DNS-OARC](https://www.dns-oarc.net/). One option is to clone and build from [GitHub](https://github.com/DNS-OARC/dnscap). Another option is to [get the tarball from DNS-OARC](https://www.dns-oarc.net/tools/dnscap), and to follow the build steps specified in the [DNSCAP README on GitHub](https://github.com/DNS-OARC/dnscap/blob/develop/README.md).

* The Ithicap plug-in is build as part of the Ithitools, as explained on the [Ithitool project page](https://github.com/private-octopus/ithitools/).

For a while, this project tried to maintain binary versions of ITHITOOLS and ITHICAP for Centos/Fedora and Ubuntu. These binary versions were not used much. Users should instead clone and compile the project, as explained in the README.md file.

Instructions for combining DNSCAP and ITHICAP are provideded [here](https://github.com/private-octopus/ithitools/wiki/Capture-of-DNS-statistics-using-dnscap-and-ithicap).
