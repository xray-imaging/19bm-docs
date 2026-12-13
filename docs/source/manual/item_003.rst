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

   Both camera IOCs now run all the time -- ``factdetector`` has the
   memory and a separate frame grabber for each -- so both camera panels
   should be populated. A blank camera panel means that IOC is down, not
   that the camera is merely unselected.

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
       message board. The small unlabelled button at the right edge of
       the machine-status box opens the beam-position and front-end
       screens — see *Beam position and front-end screens* below.
   * - Station Doors
     - Whether each of the five doors is closed, under the BLEPS box.
       See *Station doors* below.
   * - Camera switch
     - A ``Camera`` menu selecting the detector in use, an ``In use``
       readback, the live ``Optics X`` and ``Optics Y`` positions, a
       ``Set`` button that teaches the presets from where the stages are
       standing, and the X and Y presets for each camera. See *Choosing
       the camera* below.
   * - Camera (one panel each)
     - Detector status and control, exposure, acquisition and frame
       size, with the camera's prefix shown at the top. A green outline
       marks the one in use. ``Detector`` opens that camera's
       areaDetector screen; ``ImageJ`` opens the image viewer. The
       ``Flat field`` row is the live-view correction — see below.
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

19-BM has two cameras, each behind its own Optique Peter optical
system, mounted side by side on the ``Optics_X`` stage. Pick one from
the ``Camera`` menu at the top of the screen, just above the two
detector panels. Both cameras are always shown; a green outline marks
the one in use.

That is the whole operation. The tomoScan Python server sees the
request and:

* moves ``Optics_X`` to that camera's preset to bring the camera in,
  then ``Optics_Y`` to its preset so the field of view stays on the same
  spot, and verifies each arrived against that stage's own retry
  deadband;
* repoints every camera and HDF5 plugin PV at the other areaDetector
  IOC — 47 of them;
* reconfigures the new camera: attributes file, HDF5 layout, stream
  mode, auto-increment and the rest;
* saves the six optics metadata records under the outgoing camera and
  loads the incoming camera's set over them;
* reads the camera's own ``Model_RBV`` and reports it in ``In use``,
  which is what moves the green outline.

**Nothing is restarted.** The Python server re-binds itself while
running, and both camera IOCs run all the time, so no process is
started or stopped. ``start_tomo`` still only opens the screen. While
the switch is in progress ``In use`` reads ``Moving`` and neither panel
is outlined.

Only ``Optics_X`` and ``Optics_Y`` move. ``Optics_Z`` is deliberately
left out: it sets the propagation distance, which is an experiment
parameter rather than a property of the camera. The focus and
camera-rotation adjustments (``OP_Focus_HighMag`` / ``OP_Rot_HighMag``
and the low-mag pair) belong to each optical system separately and are
left alone too, so each keeps the setting it was last given.

The ``Preset`` fields hold the dial positions each camera is moved to:
an X and a Y for the ORCA, an X and a Y for the Vieworks. They are
editable on the screen and autosaved, so they survive an IOC restart.
Change them on the screen, with ``Set``, or with ``caput`` — never by
editing ``tomoScan.substitutions``, because autosave restores the saved
value at boot and the substitution is ignored.

``Set`` is the intended way to fill them in. A preset is a stage
coordinate and there is nothing to compute it from: the camera has to be
put in the beam and centred by hand, and that position written down.
``Set`` writes it down, recording both stages at once.

It always writes the preset of the camera named under ``In use`` — the
one whose picture is live — and not the one in the ``Camera`` menu,
which is a request and may be mid-switch. So to teach the second
camera, select it in the menu first, align it, and then press ``Set``.
It refuses while a switch is in progress, when the stages are between
two presets and neither position belongs to either camera. The old and
new values are both logged, so a preset overwritten by accident can be
recovered from the server terminal.

The switch declines rather than guesses:

* it will not switch while a scan is running;
* re-picking the camera already in use does nothing, and in particular
  does not move ``Optics_X``, so a position set by hand for fine
  alignment survives a server restart;
* if either stage does not reach its preset — a limit, or someone
  hitting Stop — the prefixes are left pointing at the camera still
  physically in place, and the disagreement between the menu and
  ``In use`` shows it on the screen. This does leave the stages
  part-moved, which is the lesser wrong: tomoScan pointing at a camera
  that is not in the beam would be silent, and this is not.

Progress and any refusal are logged in the tomoScan server terminal, a
successful switch ending with ``camera switch complete``.

Both cameras were taught on 2026-12-08 and the presets now hold real
positions: the ORCA at ``Optics_X`` 0.000, ``Optics_Y`` 0.000, the
Vieworks at −100.200 and −0.350. Selecting a camera brings it into the
beam.

.. note::

   Re-teach a preset with ``Set`` whenever the optics are realigned.
   Until 2026-12-08 the ORCA's presets were placeholders holding the
   Vieworks position, so a switch repointed tomoScan without bringing
   the ORCA in — silently, because the stages did reach the position
   they were asked for. A preset that has drifted fails the same way.

The optics metadata follows the camera
--------------------------------------

The six records in the Optics panel — scintillator type and thickness,
image and detector pixel size, objective and tube length — describe the
optical system, and each camera has a complete one of its own. They are
written into every data file, so they have to match the camera that took
the data.

They are saved per camera and swapped on a switch. The live records stay
the one place to edit them: a value calibrated during an experiment is
saved under the camera it describes before the incoming camera's set is
loaded, so it is still there when that camera comes back.

.. list-table::
   :header-rows: 1
   :widths: 34 33 33

   * - Record
     - ORCA
     - Vieworks
   * - ``ScintillatorType``
     - GGG:Eu
     - LuAG:Ce
   * - ``ScintillatorThickness``
     - 21 µm
     - 100 µm
   * - ``DetectorPixelSize``
     - 4.60 µm
     - 3.76 µm
   * - ``CameraObjective``
     - 10x
     - 2x
   * - ``CameraTubeLength``
     - 200 mm
     - 200 mm
   * - ``ImagePixelSize``
     - 0.4560 µm
     - 1.8797 µm

.. warning::

   ``ImagePixelSize`` is not a fixed property of a camera. Magnification
   changes slightly with propagation distance, so what is stored per
   camera is the **last calibration** for that camera. It still has to be
   redone whenever the propagation distance changes — the switch only
   stops the other camera's value being used by mistake.

.. note::

   Before 2026-12-07 none of this followed the camera. Every Vieworks
   scan was written with the ORCA's scintillator, 4.60 µm pixel and 10x
   objective, because the records were set once for the ORCA and only
   ``ImagePixelSize`` was ever changed by hand. Files taken before that
   date need their optics metadata read with that in mind.

Flat field correction
---------------------

The ``Flat field`` row on each camera panel drives that camera's
areaDetector ``Proc1`` plugin: ``Save`` stores the current image as the
flat, the field beside it reads ``Valid`` or ``Invalid``, and the menu
turns the correction on.

It corrects **the live view only.** Saved projections stay raw, which is
what the reconstruction needs — it does its own correction from
``/exchange/data_white`` and ``data_dark``.

.. warning::

   Turn the correction **off** before saving a new flat. ``Save`` stores
   the plugin's output, so saving while correction is on stores an
   already-corrected image and the result is corrected twice. There is
   no error; the image just goes progressively flatter and dimmer.

   The flat is held in plugin memory, not in a PV, so it is lost
   whenever the camera IOC restarts and goes stale on any change of
   exposure, binning or ROI. ``EnableFlatField`` will still read
   ``Enable`` with nothing behind it — watch the ``Valid`` field.

.. note::

   As of 2026-12-08 the controls are on the screen but the plugin is not
   yet in the path that feeds the viewer, so enabling the correction has
   no visible effect. Three ``NDArrayPort`` changes are needed first.

Station doors
-------------

19-BM has five doors: two in station A, two in station C and one in
station D. The box under the BLEPS indicators shows each one.

.. list-table::
   :header-rows: 1
   :widths: 30 20 50

   * - Indicator
     - Means
     - PV
   * - green dot, ``Closed``
     - door closed
     - ``S19BM-PSS:Sta*:Door*:LIM`` = ON
   * - red dot, ``Open``
     - door open
     - ``S19BM-PSS:Sta*:Door*:LIM`` = OFF

The PVs are ``S19BM-PSS:StaA:Door1:LIM`` and ``Door2``, ``StaC:Door1``
and ``Door2``, and ``StaD:Door1``. They are read-only: this is a display
of the PSS state, not a control, and nothing on this screen can change a
door.

.. note::

   The same five doors appear on the APS front-end PSS screen for 19-BM,
   which is where the colour convention comes from — there the green
   indicator sits beside the word ``Closed``. A door reading ``Open`` is
   not by itself a fault; station D is often open while beam is in A or
   C.

Beam position and front-end screens
-----------------------------------

A small button at the right edge of the machine-status box opens four
APS-wide displays. They are not 19-BM screens; they come from the
facility tree under ``/APSshare/adlsys`` and ``start_tomo`` puts that on
``EPICS_DISPLAY_PATH``.

.. list-table::
   :header-rows: 1
   :widths: 34 66

   * - Entry
     - Opens
   * - ``19 - BM BPM``
     - The sector-19 bending-magnet beam position monitors.
   * - ``19 - BM FE EPS & Control``
     - Front-end equipment protection and control.
   * - ``19 - BM FE PSS``
     - The front-end personnel safety system screen, including the five
       station doors above.
   * - ``APS``
     - The facility-wide display, from which any sector can be reached.

.. note::

   ``19 - BM FE PSS`` is listed separately because reaching the same
   screen through the ``APS`` entry does not work: the facility display
   passes it the wrong macro, so it opens with no PVs. Exactly three
   beamlines are affected — 10-BM, 17-BM and 19-BM — and it has been
   reported. Use the direct entry.

The old procedure still works and remains the fallback if the switch
cannot be used: set ``19bm:TomoScan:CameraPVPrefix`` and
``FilePluginPVPrefix`` to the new camera and restart the tomoScan
Python server so it re-reads them.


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
