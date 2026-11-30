.. _benchchecklist:

Bench Checklist for Assembled Boards
====================================

This page is a tick sheet for boards that come back assembled from a PCB fab (for example, after following :doc:`ordering`).
It adds checks **before the first power-up** and a per-board record to the existing :ref:`flashing` and :ref:`qualitycheck` pages; it does not replace them.

.. note::
   This is a community checklist. The probe points and expected values were read from this repository's
   design files, BOM, and documentation, not measured on a known-good board. If your measurements disagree,
   trust the schematics (:doc:`../schematics`) and report the difference.

Why check before powering
-------------------------

- There is no fuse on the board: R1 is a 0 ohm jumper between USB 5V and the board's 5V rail.
  The voltage regulators protect their own outputs, but nothing limits a short on the 5V rail itself.
- A fresh board shows no sign of life when plugged in: ECU A has no firmware yet and starts in USB bootloader (DFU) mode,
  and ECU A must be flashed before ECU B, C, and D are even powered (see :ref:`embedded_bootloader`).
  "Nothing happens" is therefore normal and does not prove the board is healthy.

Tools
-----

- Multimeter with diode and continuity modes
- Micro-USB **data** cable (charge-only cables will not enumerate)
- A plain USB charger for the very first plug, so that a shorted board cannot hurt a computer's USB port
- Recommended: an inline USB current meter and a magnifier

Step A: Before power (every board)
----------------------------------

Visual:

- Every socket and header pin has a solder fillet; no bridges between adjacent pins of the four microcontrollers.
- R8 fitted and R9 not fitted (ECU A's BOOT0 is HIGH in hardware, see :ref:`embedded_bootloader`).
  The order BOM and the documentation agree on this; if your board differs, photograph it before doing anything else.

With the meter (black probe on GND, TP1):

- Each ECU has a 2x13 socket (J3 = ECU A, J4 = B, J5 = C, J6 = D). **Pin 1 is that ECU's 3V3, pin 2 is 5V, pin 4 is GND.**
  Pin 1 is the square pad. Confirm pin 4 on each socket with the continuity beeper before measuring anything else.
- Test pads: TP2 (USB 5V), TP3 (board 5V), TP1 (GND), TP4/TP5 and TP6/TP7 (CANH/CANL). Check the silkscreen.

.. list-table::
   :header-rows: 1

   * - Check
     - Probes
     - Expect
   * - 5V short
     - TP3 to TP1
     - not near 0 ohm
   * - 3V3 short (each ECU)
     - socket pin 1 to TP1
     - not near 0 ohm
   * - D1-D4 direction (each socket)
     - diode mode, red on pin 1, black on pin 2; then reversed
     - a low forward drop one way, no steady low value the other way
   * - CAN termination
     - TP4-TP5, then TP6-TP7
     - about 60 ohm
   * - CAN jumpers R4, R5
     - TP4-TP6, TP5-TP7
     - about 0 ohm
   * - CAN shorts
     - TP4 and TP5, each to TP1 and to TP3
     - not near 0 ohm
   * - R1 jumper
     - TP2-TP3
     - about 0 ohm

- A reading that starts low and climbs is capacitors charging, not a short.
- About 120 ohm on CAN means one terminator or jumper is open.
- **If a D1-D4 pair reads backwards, do not power that board.**
- If you have several boards, compare them: the odd one out is the suspect.

Step B: First power and flashing (one board at a time)
------------------------------------------------------

1. Without pods, plug the board into the USB charger (through the current meter, if you have one). Watch for a minute.
   Unplug at once if anything heats up or smells, or if the current climbs toward 300 mA.
2. Measure: TP3 about 5 V; ECU A socket pin 1 about 3.3 V; ECU B, C, D pin 1 about 0 V (normal before ECU A is flashed).
3. Move to a computer. ``dfu-util -l`` should list ``0483:df11``. Record the serial string it reports.
4. Optional, only possible before the first flash: read back ECU A's flash and confirm it is blank (all ``0xFF``).
5. Flash ECU A, then ECU B, C, and D, following :ref:`flashing_scripts`.
   ``dfu-util`` does not verify by itself: read the flash back and compare it with the file you wrote.
   For ECU B, C, and D, use ``canboot.py`` with ``-v`` and confirm it prints "Target is successfully programmed" for each one.
6. After ECU A is flashed, ECU B, C, and D socket pin 1 should read about 3.3 V.

Rules (from :ref:`flashing`):

- ECU A first, always. Never write ECU A's firmware into ECU B, C, or D.
- Do not edit option bytes by hand if programming fails (see :ref:`verify_option_bytes`).
- Disconnect external CAN tools while flashing.
- ECU B has two builds (``ECUB.hex`` and ``ECUB_LINEAR.hex``) for the two kinds of steering potentiometer.
  If the centered steering does not read between L 5% and R 5% in the quality check, flash the other one.

Step C: With pods
-----------------

With the power off, plug in the pods. Then run every step of :ref:`qualitycheck`.
Steps that depend on a part you have not fitted yet (for example the lighting switch or the engine key) can be marked as skipped.

Record sheet
------------

Copy this table, one column per board. Mark each cell ``ok``, ``--`` (skipped), a measured value, or a short note.

.. list-table::
   :header-rows: 1

   * - Check
     - Board 1
     - Board 2
     - Board 3
   * - Label and photo
     -
     -
     -
   * - A: visual (fillets, no bridges, R8/R9)
     -
     -
     -
   * - A: no shorts (5V, 3V3 x4, CAN)
     -
     -
     -
   * - A: D1-D4 direction
     -
     -
     -
   * - A: CAN about 60 ohm, R1/R4/R5 about 0 ohm
     -
     -
     -
   * - B: first plug current (mA)
     -
     -
     -
   * - B: rails before flashing (5 V / 3.3 V / 0 V)
     -
     -
     -
   * - B: DFU seen, serial string
     -
     -
     -
   * - B: ECU A verified; B, C, D verified
     -
     -
     -
   * - B: firmware commit, ECU B build
     -
     -
     -
   * - B: B, C, D rails 3.3 V after flashing A
     -
     -
     -
   * - C: quality check steps passed
     -
     -
     -

Handing a board to someone else
-------------------------------

If you give or lend a board, tell the receiver:

- Whether it is **tested** (passed steps A to C, with the firmware commit) or **blank** (step A only; it will show no sign of life until flashed).
- That the board has no fuse: check for shorts before the first plug, and plug it into a charger, not a computer, the first time.
- That ECU A must be flashed first, and that option bytes should be left alone.
- Which optional parts are not fitted.
- Where the documentation is: https://ramn.readthedocs.io/
