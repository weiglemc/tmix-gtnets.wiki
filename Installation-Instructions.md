Applying the patch:

    % cd GTNetS
    % patch -p1 ../tmix_GTNetS.patch

You may have to make the directories OBJDBG / OBJOPT in the GTNetS base directory in order to get a successful build.

Everything required to do a demo run of Tmix is contained in the TMIX directory in the tar file.

Modified files:
* GTNetS/Makefile
* GTNetS/SRC/l4protocol.cc/.h
* GTNetS/SRC/tcpdemux.cc/.h
* GTNetS/SRC/tcp.cc/.h

The following files are only modified in order to disable Qt.  See the note below.
* GTNetS/mk/qtcheck.mk
* GTNetS/SRC/mobility.cc/.h
* GTNetS/SRC/moc_qtwindow.h
* GTNetS/SRC/node-ghost.cc/.h
* GTNetS/SRC/node-impl.cc/.h
* GTNetS/SRC/node.cc

## Testing ##
Copy / extract the TMIX directory to your GTNetS base directory

Afterwards:
    % cd GTNetS/TMIX
    % make debug
    % ./test-tmix cvecs_inbound.ns cvecs_outbound.ns 2

In test-tmix, 2 specifies the new style connection vector format and 1 is the old style connection vector format.

## Note about Qt ##

Qt is disabled by this patch due to the machine that Tmix was developed on lacking support for Qt.  

To re-enable Qt replace GTNetS/mk/qtcheck.mk with the original qtcheck and replace:
* GTNetS/SRC/mobility.cc/.h
* GTNetS/SRC/node-ghost.cc/.h
* GTNetS/SRC/node-impl.cc/.h
* GTNetS/SRC/node.cc
with the originals.
