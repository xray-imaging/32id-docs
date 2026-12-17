===================================================
Coded-aperture tomography scan
===================================================

Collect fly-scan tomography with the coded aperture stepping to a new
random position for every projection. The two Jena NV200D piezos
(X, Y) are pre-loaded with a position list and stepped by the softGlue
FPGA during the camera readout after each exposure, so the aperture is
still for the whole exposure. For how the timing works and how to find
the positions of a scan afterwards, see
:doc:`item_013` ("How a coded-aperture scan works").

There are two ways to run it:

- **Method A, side script (production).** The procedure
  ``nv200_trigger_step_tomoscan.py`` runs in its own terminal next to
  the ordinary ``32id:TomoScan``. This is how coded-aperture data has
  been collected at 32-ID.
- **Method B, ``TomoScanCODED32ID`` (not yet tested on the
  beamline).** A dedicated tomoscan IOC, ``32id:TomoScanCODED:``,
  does everything itself and writes the positions into the HDF file.

Never run the two together, and never run either while the
``JenaNV200D`` EPICS IOC is running: each NV200D accepts only one Telnet
connection.


Name
----

``coded_aperture_tomo_scan``


Source
------

- Method A: `procedures/nv200_trigger_step_tomoscan.py
  <https://github.com/xray-imaging/32id-procedures/blob/main/procedures/nv200_trigger_step_tomoscan.py>`__
  in ``32id-procedures``, checked out at
  ``~/conda/32id-procedures-decarlof``. Runs with the regular
  ``TomoScan32ID`` class (``iocBoot/iocTomoScan_32ID`` in tomoscan).
- Method B: ``tomoscan/tomoscan_coded_32id.py`` (``TomoScanCODED32ID``)
  in `decarlof/tomoscan <https://github.com/decarlof/tomoscan>`__, IOC
  directory ``iocBoot/iocTomoScanCODED_32ID``.


Devices
-------

- Jena NV200D piezo controllers, X ``piexo3`` (``10.54.102.8``) and Y
  ``piexo4`` (``10.54.102.46``), on the ``nanoSXY 120 CAP`` flexure:
  see :doc:`../manual/manual_020` and :doc:`../manual/manual_030`.
- Coarse aperture X-Y stages ``32idb:m25`` / ``32idb:m26`` (labelled
  ``Furnace_X`` / ``Furnace_Y`` on screen).
- softGlueZynq board ``32idMZ2:SG:`` (``mz-32id02``, ``10.54.102.27``):
  PSO → camera trigger on ``FO1``, delayed copies to the X / Y piezo
  TRG IN on ``FO2`` / ``FO3``. See the softGlue section of
  :doc:`../manual/manual_020`.
- Aerotech rotation stage and PSO, and the camera, as for any 32-ID
  fly scan.


Preconditions
-------------

- **The microscope is set up for an ordinary fly scan** with the
  coded aperture in the beam: sample aligned, exposure chosen, and the
  aperture placed with the coarse stages ``32idb:m25`` / ``m26`` so the
  0–100 µm piezo stroke covers the region you want.
- **The softGlue wiring is in place on ``32idMZ2``.** Check on
  ``txm4`` or ``maxwell``::

    caget 32idMZ2:SG:FI1_Signal 32idMZ2:SG:FO1_Signal 32idMZ2:SG:FO2_Signal 32idMZ2:SG:FO3_Signal 32idMZ2:SG:MUX2-1_SEL_Signal

  Expected: ``PSO``, ``outTrig``, ``JenaX``, ``JenaY``, ``0``. If the
  signals are empty (e.g. after a board reboot or swap), run
  ``~/claude/coded/mz2_restore_softglue.sh``. It writes 47 settings
  and ends with ``47 settings written, 0 mismatches``. If the MUX
  reads ``1`` (left behind by an aborted interlaced scan), set it back
  to ``0``: otherwise the camera gets only the interlaced subset of
  triggers.
- **The ``JenaNV200D`` EPICS IOC is stopped.** On ``txm4``::

    /net/s32dserv/xorApps/epics/synApps_6_3/ioc/JenaNV200D/iocBoot/iocJenaNV200D/softioc/JenaNV200D.pl stop

  or ``~/scripts/JenaNV200D_IOC_stop.sh``.
- **Both controllers answer:** ``ping 10.54.102.8`` and
  ``ping 10.54.102.46``.
- **Work on ``maxwell`` or ``txm4``.** The piezos, the softGlue board
  and the tomoscan PVs are on the 32-ID private subnet, which
  ``txmthree`` cannot reach.
- **Method B only:** the tomoscan server runs in the dedicated conda
  env ``tomoscan-coded``, not in the regular ``tomoscan`` env. See
  `The tomoscan-coded conda env`_ below.


The tomoscan-coded conda env
----------------------------

``TomoScanCODED32ID`` imports both ``tomoscan`` and the ``nv200``
library, and ``nv200`` requires Python ≥ 3.12. The regular ``tomoscan``
env, used by every other 32-ID tomoscan server, is Python 3.11, so
``pip install nv200`` there fails with ``No matching distribution
found``. Rather than upgrade that production env, Method B uses its own
env, ``tomoscan-coded``
(``/home/beams/USERTXM/conda/anaconda/envs/tomoscan-coded``). It was
created on 2026-12-16 with:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Package
     - Version
   * - Python
     - 3.12.16
   * - tomoscan
     - 0.1, installed from ``~/epics/synApps/support/tomoscan``
   * - nv200
     - 1.7.0 (the ``nv200`` env used by Method A has 1.6.0; every call
       the class makes was checked to exist unchanged in 1.7.0)
   * - pvapy
     - 5.6.0
   * - pyepics
     - 3.5.10
   * - h5py
     - 3.16.0
   * - numpy
     - 2.5.5
   * - pymsgbox
     - 2.0.1

To recreate it, run on ``txmthree``, because conda and pip need the
internet, which ``txm4`` and ``maxwell`` cannot reach::

    (base) usertxm@txmthree ~ $ conda create -n tomoscan-coded -c conda-forge python=3.12 numpy pyepics h5py pymsgbox pip
    (base) usertxm@txmthree ~ $ conda activate tomoscan-coded
    (tomoscan-coded) usertxm@txmthree ~ $ pip install pvapy nv200
    (tomoscan-coded) usertxm@txmthree ~ $ cd ~/epics/synApps/support/tomoscan
    (tomoscan-coded) usertxm@txmthree .../tomoscan $ pip install .

The env lives in the shared home, so once created it works on ``txm4``
and ``maxwell`` too. Check it with::

    (tomoscan-coded) usertxm@txm4 ~ $ python -c "import tomoscan.tomoscan_coded_32id"

tomoscan is not an editable install. After any change to the tomoscan
source, including a ``git pull``, repeat the last command
(``pip install .``) **in this env** before restarting the server.
Installing into the ``tomoscan`` env does not update this one.


To run — Method A (side script, production)
-------------------------------------------

Start the tomoscan server for ``32id:TomoScan`` as usual, if it is not
already running. In a separate terminal on ``maxwell`` (or ``txm4``)::

    (base) usertxm@maxwell ~ $ conda activate nv200
    (nv200) usertxm@maxwell ~ $ cd ~/conda/32id-procedures-decarlof/procedures
    (nv200) usertxm@maxwell ~/.../procedures $ python nv200_trigger_step_tomoscan.py --random --n 1024 --range 100

Type the command and press Enter **once**. Do not paste a trailing
blank line, and do not press any key once ``Press Enter to stop...``
appears: any pending newline stops the script at once. Leave the
terminal open for the whole session.

Then run scans from the ``32id:TomoScan`` screen exactly as usual. The
script re-arms the piezos at the start of every scan, stops them at the
end, follows every exposure change, and logs each scan.

At the end of the session, press Enter in the script's terminal, then
restart the ``JenaNV200D`` IOC if you need manual piezo control::

    /net/s32dserv/xorApps/epics/synApps_6_3/ioc/JenaNV200D/iocBoot/iocJenaNV200D/softioc/JenaNV200D.pl start


To run — Method B (``TomoScanCODED32ID``, untested)
----------------------------------------------------

Stop the side script (if running) and the regular ``32id:TomoScan``
server, so neither touches the piezos or the PSO. Then start the CODED
IOC, its tomoscan server and its screen from
``~/epics/synApps/support/tomoscan/iocBoot/iocTomoScanCODED_32ID``::

    usertxm@txm4 .../iocTomoScanCODED_32ID $ ./start_IOC                    # EPICS IOC, 32id:TomoScanCODED:
    usertxm@txm4 .../iocTomoScanCODED_32ID $ conda activate tomoscan-coded
    (tomoscan-coded) usertxm@txm4 .../iocTomoScanCODED_32ID $ python -i start_tomoscan.py   # Python server
    usertxm@txm4 .../iocTomoScanCODED_32ID $ ./start_medm                   # control screen

The Python server must run in ``tomoscan-coded``; in the regular
``tomoscan`` env it stops at ``ModuleNotFoundError: No module named
'nv200'``.

Run scans from that screen as usual. For every scan the class sets the
two delays from the exposure, draws 1024 new random positions over each
actuator's stroke, arms both piezos, and at the end writes the position
of every captured projection to ``/instrument/coded_aperture/x`` and
``/y`` in the HDF file. It then hands the piezos back to serial control
and closes the connections.

On the first runs, check the tomoscan log for ``CODED aperture piezo
X: 1024 positions in [...] um armed`` (and Y), and the HDF file for
the two datasets. If the log says ``Failed to arm coded-aperture
piezos; this scan runs without them``, the scan ran with a stationary
aperture and no positions were written: see `Failure modes`_.


Parameters
----------

.. list-table::
   :header-rows: 1
   :widths: 22 18 60

   * - Parameter
     - Where
     - Meaning
   * - ``--random``
     - script (A)
     - Uniform random positions. The operational mode for coded-aperture
       reconstructions; without it the positions are evenly spaced.
   * - ``--n N``
     - script (A)
     - Positions per axis, at most 1024 (default 256). Use 1024 and
       keep ``NumAngles`` ≤ 1024 if every projection should be at a
       distinct position; longer scans repeat the list from the top.
       Method B always uses 1024.
   * - ``--range MAX_UM``
     - script (A)
     - Upper end of the positions, ``0 … MAX_UM`` µm (stroke 0–100).
   * - ``--tomoscan-prefix``
     - script (A)
     - Default ``32id:TomoScan:``.
   * - ``--fpga-prefix``
     - script (A)
     - Default ``32idMZ2:SG:``.
   * - ``ExposureTime``
     - tomoscan
     - Also sets the piezo step delay (1 s → ``10000000`` × 100 ns).
       Each step must settle within the readout gap before the next
       exposure, so very short exposures with long random jumps may
       blur the first part of the next frame.
   * - ``NumAngles``
     - tomoscan
     - Number of projections; see ``--n``.


Steps
-----

Method A, for a session of one or more scans:

.. list-table::
   :header-rows: 1
   :widths: 5 40 55

   * - #
     - Action
     - Command / check
   * - 1
     - Place the aperture with the coarse stages, with the piezos at
       0 (``JenaNV200D`` MEDM screen, ``~/scripts/start_jena200D`` on
       ``txm4`` / ``maxwell``).
     - ``32idb:m25`` / ``m26``
   * - 2
     - Check the softGlue wiring (see Preconditions); restore if empty.
     - ``caget 32idMZ2:SG:FO2_Signal 32idMZ2:SG:FO3_Signal``
   * - 3
     - Stop the ``JenaNV200D`` IOC.
     - ``JenaNV200D.pl stop``
   * - 4
     - Start the script (above) and wait for the three ``Subscribed
       to ...`` lines, the ``[delay]`` line naming ``32idMZ2:SG:``, and
       ``Logging scans to ...``.
     - script terminal
   * - 5
     - Set the scan on the ``32id:TomoScan`` screen (exposure,
       ``NumAngles``, flats, darks) and press Start.
     - script prints ``re-arming both piezos at index 0``
   * - 6
     - During the first scan, check that the piezo trigger counters
       advance together with the PSO counter.
     - ``caget 32idMZ2:SG:UpCntr-1_COUNTS 32idMZ2:SG:UpCntr-3_COUNTS 32idMZ2:SG:UpCntr-4_COUNTS``
   * - 7
     - After each scan, check that it was logged.
     - script prints ``[log] <file>.h5 -> positions_[xy]_<timestamp>.txt``
   * - 8
     - Repeat 5–7 for further scans. Changing the exposure between
       scans is fine.
     - —
   * - 9
     - End of session: press Enter in the script terminal. Restart the
       ``JenaNV200D`` IOC if needed.
     - ``Stopped. Manual control restored.``
   * - 10
     - Keep the positions files and the log with the data.
     - ``positions_[xy]_<timestamp>.txt``, ``coded_aperture_scans.log``


Postconditions
--------------

- Every scan of the session has a ``scan_end`` line in
  ``~/conda/32id-procedures-decarlof/procedures/coded_aperture_scans.log``
  naming its HDF file and the timestamp of its positions files.
  Projection *k* of that scan was at line *k* of
  ``positions_x_<timestamp>.txt`` and ``positions_y_<timestamp>.txt``.
- Dark and flat fields were taken without moving the aperture
  (internal trigger, no PSO pulses).
- After the script exits, both piezos are at 0 µm in closed loop,
  under serial control, ready for the ``JenaNV200D`` IOC.
- Method B: the HDF file has ``/instrument/coded_aperture/x`` and
  ``/y``, one value per captured projection; there is no positions file
  or log.


Failure modes
-------------

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Symptom
     - Cause / fix
   * - The script prints ``Stopping...`` right after starting.
     - A newline was waiting in the terminal (e.g. a pasted blank
       line). Run it again and press nothing after the command.
   * - ``Could not connect to 32idMZ2:SG:GateDly-2_DLY within 5s``
     - The softGlue board or its IOC is down, or the prefix changed.
       Check ``ping 10.54.102.27``. If the board was replaced, pass
       the new prefix with ``--fpga-prefix`` and restore its wiring.
   * - The script cannot connect to a piezo (hangs or times out at
       ``Connecting to X ...``).
     - Another program holds the Telnet connection: the
       ``JenaNV200D`` IOC, another copy of the script, or the CODED
       tomoscan class. Stop it and retry.
   * - Scans run, ``UpCntr-1`` counts, but ``UpCntr-3`` / ``UpCntr-4``
       stay at 0.
     - The piezo trigger path is broken: ``FO2`` / ``FO3`` not set to
       ``JenaX`` / ``JenaY``, or a coax from the FPGA to TRG IN is
       off. Check the wiring and the restore script.
   * - All counters stay at 0 and the camera times out.
     - No PSO pulses reach ``FI1``, or ``MUX2-1_SEL`` is ``1`` with the
       interlaced branch unconfigured. Set ``MUX2-1_SEL`` to ``0``.
   * - A scan has no ``scan_end`` line in the log.
     - It was taken while the script was not running: no moving
       aperture, no positions.
   * - Method B: ``Failed to arm coded-aperture piezos``.
     - The ``JenaNV200D`` IOC or the side script holds a connection.
       The scan ran with a stationary aperture and no positions were
       written.
   * - Method B: ``ModuleNotFoundError: No module named 'nv200'`` when
       starting ``start_tomoscan.py``.
     - The server was started in the regular Python 3.11 ``tomoscan``
       env. Start it in ``tomoscan-coded``; see
       `The tomoscan-coded conda env`_.
   * - Method B: a fix pulled into the tomoscan repo has no effect.
     - ``pip install .`` was run in the ``tomoscan`` env only. Run it
       in ``tomoscan-coded`` too, then restart the server.
   * - The ``JenaNV200D`` MEDM screen is all white.
     - It was started on ``txmthree``. Start it on ``txm4`` or
       ``maxwell``.


Notes
-----

- The aperture position is not stored in the HDF file in Method A. The
  log and the positions files are the only record, so copy them with
  the data.
- Method A reuses one position list for every scan of a session
  (re-armed at index 0 each time). Method B draws a new list for every
  scan.
- ``captured`` in the log is the file plugin's ``NumCaptured_RBV``; it
  has not yet been confirmed to count projections only, so treat it as
  a hint that a scan ran short.
- Method B was corrected on 2026-12-16 to match Method A and the
  ``32idMZ2`` board, but has not been run on the beamline yet.
