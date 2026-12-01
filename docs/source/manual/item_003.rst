================
Beamline control
================

All beamline components and detectors are controlled using
`EPICS <https://epics-controls.org/>`_ and
`areaDetector <https://areadetector.github.io/master/index.html>`_.

Each device can be configured and controlled either through a graphical
user interface (GUI) or from Python using
`PyEpics <https://cars9.uchicago.edu/software/python/pyepics3/>`_.

To start the main 19-BM tomography control screen, run::

  [factuser@radon ~]$ start_tomo

It takes no arguments and changes nothing: it opens the screen and
exits. Both cameras appear on it -- see *Choosing the camera* below for
how the detector in use is selected.

.. image:: ../img/mct_main.png
   :width: 720px
   :align: center
   :alt: mct_main

.. note::

   A white field means the IOC behind it is not running.

   Panels naming a real prefix — ``19bmSoft:``, ``19bmHXP:``,
   ``19bmOrca:``, ``19bmVieworks:``, ``19bm:TomoScan:``, ``19bm:BLEPS:``
   — *should* be populated. If one of those is blank, the IOC behind it
   is down. Use the ``IOCs`` button to check, start or stop it.

   One blank is expected rather than a fault: normally only the camera in
   use has its IOC running, so the other camera's panel is empty.

.. note::

   **The screen can be opened on either ``radon`` or ``hounsfield``.**
   Both resolve every IOC reliably -- measured 2026-11-18, 14 of 14
   searches from each host for the camera, tomoScan and motor IOCs.

   This page previously said to use ``hounsfield`` only. That advice
   came from the detectors running on ``orco``, where two IOCs shared
   Channel Access port 5064 and unicast searches from the public network
   reached only one of them. The detectors now run on ``factdetector``
   on separate ports and the problem is gone.

   If panels do go blank, the first thing to check is the directory
   service rather than the IOCs::

       ssh hounsfield 'pgrep -a caDirServ'

Note that MEDM runs each button's command on whatever machine MEDM
itself is running on, so opening the screen on ``radon`` also puts
ImageJ and the image stream there. Full frames cross the network from
``factdetector``; if that ever becomes a bottleneck, opening the screen
on ``factdetector`` keeps the stream local to the camera.

DMagic's Data Management subcommands need ``/dm/19bm``, which is mounted
on ``radon`` -- see :doc:`../ops/item_003`.


What the screen provides
========================

.. list-table::
   :header-rows: 1
   :widths: 26 74

   * - Area
     - Contents
   * - Top left
     - Front-end shutter Open / Close with status, **All Stop**, and
       buttons for the ``IOCs`` screen and ``BLEPS``, alongside the
       BLEPS valve and water-flow indicators.
   * - Top right
     - APS machine status — ring current, lifetime, injection and
       swapout, operating mode, shutter status, and the Operations
       message board.
   * - Camera
     - Detector status and control, exposure, acquisition and frame
       size, with the camera's prefix shown at the top and a
       ``Scan uses`` readback of the camera tomoscan will actually
       drive. ``Detector`` offers both cameras; ``ImageJ`` opens the
       image viewer.
   * - User Info / Optics
     - ``19bm:TomoScan:`` metadata written into the data files.
   * - Bottom
     - Motor panels: the rotation stage, the four white-beam slit
       blades, the visible-optics stages and the six hexapod axes.
       ``Slit motors``, ``Hexapod motors`` and ``Filters`` open their
       own screens.

.. warning::

   The white-beam slit panels are full motor controls, not readouts.
   They drive the four blades of the 19-BM-A white-beam slits directly,
   and the same motors also sit behind the ``Slit1H`` / ``Slit1V``
   size-and-centre records, so a blade moved here changes those too.


IOCs
====

The ``IOCs`` button opens a small panel for starting and stopping the
software behind the screen:

.. image:: ../img/ioc_control.png
   :width: 560px
   :align: center
   :alt: ioc_control

One row per process. The wide button in the middle starts it, the red
``Stop`` on the left stops it, and the field on the right reports its
state:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Row
     - What it runs
   * - Orca IOC
     - The Hamamatsu ORCA Fire camera IOC, on ``factdetector``
   * - Vieworks 61MP IOC
     - The Vieworks VP-61MX camera IOC, on ``factdetector``
   * - TomoScan IOC
     - The tomoScan soft IOC, on ``factdetector``
   * - TomoScan server
     - The Python server that drives it — reads *Running* when up
   * - Hexapod IOC
     - ``19bmHXP`` on ``hounsfield``, driving the Aerotech Automation1
       that carries the sample stack. In full service; the status field
       reads green when the IOC is up.

This is the panel to reach for when a field on the main screen is
blank and the prefix is a real one — see the note under the screenshot
at the top of this page for which blanks are expected and which are
not.


BLEPS
=====

The ``BLEPS`` button opens the equipment-protection status screen:

.. image:: ../img/BLEPS.png
   :width: 560px
   :align: center
   :alt: BLEPS

It shows the alarm summary and the front-end and beamline isolation
valve states, the 19-BM-A gate valve, the three cooling-water flows,
and the ion pumps and ion gauges. ``FAULT`` and ``TRIP`` can be
acknowledged here once the underlying condition has cleared.

See `BLEPS <https://img.xray.aps.anl.gov/source/internal/19bm/bleps.html>`__ for what BLEPS protects, the fault and trip
thresholds, and the full PV inventory.

.. note::

   Only the three ultrasonic flow channels are shown. The PLC also
   carries ``Flow4``..``Flow6``, a parallel Yokogawa set on the same
   three cooling services, but they are disabled and carry no
   interlock, so they are left off this screen.


Detector
========

The ``Detector`` button in the Camera panel offers both cameras.

**Vieworks VP-61MX** opens the ADEuresys screen:

.. image:: ../img/vieworks.png
   :width: 720px
   :align: center
   :alt: vieworks

**ORCA C16240** opens the standard ``ADHamamatsuDCAM`` screen:

.. image:: ../img/orca.png
   :width: 720px
   :align: center
   :alt: orca

The Hamamatsu ORCA Fire C16240-20UP is a 4432 x 2368 sCMOS camera, 16-bit
mono, reading out at up to about 34 frames per second at full frame. It is
coupled to an Optique Peter 10x HR lens and sits on an Active Silicon
CoaxPress frame grabber in ``factdetector``. It moved to areaDetector in
November 2026 and now serves the full record set, under the prefix
``19bmOrca:``.

The panels worth knowing:

.. list-table::
   :header-rows: 1
   :widths: 24 76

   * - Panel
     - What it is for
   * - Setup
     - Camera identity and firmware, and the connection state. If this
       does not read *Connected* nothing else on the screen means
       anything.
   * - Readout
     - Sensor size, binning and region of interest. 4432 x 2368 is the
       full frame.
   * - Collect
     - Exposure time, number of images and the acquire controls, with
       ``Image rate`` and the running image counter. During a scan this
       is where to watch progress.
   * - Input Triggering
     - ``Source`` is the one that matters: **External** for a fly scan,
       **Internal** for darks and flats. tomoscan sets it; you should not
       need to.
   * - Cooler
     - Sensor temperature and cooler state. *READY* is normal.
   * - Buffers
     - Driver-side frame buffers. ``Used/Alloc/Free`` and the free-list
       are the first place to look if frames are ever dropped.
   * - Attributes
     - The metadata XML the detector reads. ``Status`` must read
       *Attributes file OK*; if it does not, the data files will be
       missing their ``/measurement`` metadata.

Choosing the camera
===================

Which camera a scan uses is not a property of this screen: it is the
``19bm:TomoScan:CameraPVPrefix`` PV, read by the Python server when it
starts. The ``Scan uses`` field in the Camera panel shows it.

Both cameras are shown on the screen side by side. Only the selected
one displays values; the other reads white, which is expected rather
than a fault. A green outline marks the one in use.

**Changing it is a deliberate operation for the beamline scientist, not
something the screen does.** It means stopping whatever needs stopping,
setting ``CameraPVPrefix`` and ``FilePluginPVPrefix`` to the new camera,
restarting the tomoScan Python server so it re-reads them, and starting
whatever the new detector needs. ``start_tomo`` will not do any of this
-- it only opens the screen.

.. warning::

   Changing the camera does not change the optics records.
   ``CameraObjective``, ``DetectorPixelSize`` and ``ImagePixelSize`` in
   the Optics panel are written into every data file and are **not**
   updated automatically. Check they describe the camera in use before
   collecting: the two cameras have different sensor pitches and sit
   behind different objectives, so a stale value puts a wrong pixel
   size into the file and from there into the reconstruction.


Viewing the live image
======================

The ``ImageJ`` button opens ImageJ:

.. image:: ../img/ImageJ_01.png
   :width: 560px
   :align: center
   :alt: ImageJ_01

Select **Plugins → EPICS_areaDetector → EPICS NTNDA Viewer**:

.. image:: ../img/ImageJ_02.png
   :width: 720px
   :align: center
   :alt: ImageJ_02

Set the channel name and press **Start**. The channel depends on the
camera: ``19bmVieworks:Pva1:Image`` for the Vieworks, or
``19bmOrca:image1:ArrayData`` for the ORCA.

.. image:: ../img/ImageJ_03.png
   :width: 720px
   :align: center
   :alt: ImageJ_03

.. note::

   The channel name is remembered between sessions, in
   ``~/EPICS_NTNDA_Viewer.properties``, so it normally comes up already
   set. The plugin only rewrites that file when it is closed through
   its own **Exit** button — quitting ImageJ or closing the image
   window does not save it.

.. important::

   Use the **NTNDA** viewer, not ``EPICS AD Viewer``. The two look
   similar but the plain AD viewer uses Channel Access, and one full
   Vieworks frame is 9568 x 6380 x 2 = 122 MB — larger than the Channel
   Access array limit in use here. pvAccess has no such limit, which is
   why the channel to open is ``Pva1:Image`` rather than ``image1``.
