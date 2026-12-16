Start
------------

*Little Navconnect* comes with the downloaded archive of *Little Navmap* and is also added to the start menu when installing
*Little Navmap* using a Windows installation program. See the *Little Navmap* user manual for more information about installation.

``Highlighted text`` is used to denote window, menu, button, file or
directory names.

General
~~~~~~~~

*Little Navconnect* is bundled with the *Little Navmap* download. Do not try to download it separately.

*Little Navconnect* acts as an agent that connects `Little
Navmap <https://albar965.github.io/littlenavmap.html>`__ running on a
remote computer with a flight simulator. This saves the complexity of
setting up a remote SimConnect link and also allows using *Little
Navmap* to connect remotely to the *Little Xpconnect* X-Plane plugin.

*Little Navmap* can connect to the flight simulator directly when
running on the same computer as the flight simulator therefore the
*Little Navconnect* agent is only needed for connecting to a remote
computer.

For X-Plane you need the *Little Xpconnect* plugin.


Windows Builds
~~~~~~~~~~~~~~~~~~~

There are two builds of *Little Navmap* and *Little Navconnect* for Windows available:

-  **Windows 64-bit:** For MSFS 2020, MSFS 2024 and all X-Plane versions.
-  **Windows 32-bit:** For FSX and Prepar3D.

Note that *Little Navmap* and all related programs are inter-operable across the network (*Little Navmap* and *Little Navconnect*)
as well as the X-Plane plugin (*Little Navmap*, *Little Navconnect* and *Little Xpconnect*).

You can see the Windows build type in the about dialog and in the window title bar (``64-bit`` or ``32-bit``).

.. _note:

  You have to connect to FSX or P3D using the 32-bit version of *Little Navconnect*. No plugin or
  separate SimConnect installation is needed since *Little Navconnect* comes with its own copy of the
  SimConnect library.

  Download the archive ``LittleNavconnect-win32-3.0.17.zip`` which is included in all releases and
  extract it into a suitable folder. Run *Little Navconnect* and it will connect to the simulator
  automatically. See the included file ``README.txt``.

  Open the connection dialog window in *Little Navmap* and click on the tab ``Network (also FSX and
  P3D)``. Enter ``localhost`` in the field ``Hostname or IP Address`` and click connect.

  You will see an :warning-style:`orange warning message` if you use a X-Plane scenery library when
  trying to connect to FSX or P3D.

Installation
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Windows
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

*Little Navconnect* is bundled with the *Little Navmap* downloads. Do not try to download it separately.

See the installation instructions in the
`Little Navmap User Manual - Installation <https://www.littlenavmap.org/manuals/littlenavmap/release/latest/en/INSTALLATION.html>`__.

macOS
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Extract the *Little Navmap* ZIP file and copy the ``Little Navconnect`` app to
``Applications`` or any other folder. You also start the program from the extracted folder.

Linux
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Extract the *Little Navmap* tar archive to any place and run the executable
``littlenavconnect`` file to start the program from a terminal:

``./littlenavconnect``

Most Linux file managers will start the program if double-clicked.

X-Plane
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

*Little Navconnect* can only connect to X-Plane using the *Little
Xpconnect* X-Plane plugin which has to be installed too.

The *Little Xpconnect* plugin is included in the *Little Navmap* archive. See the included ``README.txt``
in the ``Little Xpconnect`` folder for installation instructions.

The plugin is 64-bit only and is available for Windows, macOS and Linux.

