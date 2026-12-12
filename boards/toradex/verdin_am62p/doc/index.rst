.. zephyr:board:: verdin_am62p

Overview
********

The Verdin AM62P is a computer on module from Toradex built around the Texas
Instruments AM62P SoC. See the `Toradex Verdin AM62P product page`_ for
details.

The ``verdin_am62p/am62p54/mcu_r5f0_0`` board configuration provides support
for the Arm Cortex-R5F core in the MCU domain of the SoC.

Hardware
********

The AM62P54 is composed of a quad Cortex-A53 cluster and a single Cortex-R5F
core in the MCU domain. Zephyr is ported to run on the R5F core and uses the
following hardware:

- Arm Cortex-R5F
   - 32 KB of ATCM and 32 KB of BTCM

- Memory
   - 16 MB of the module's DDR RAM

Supported Features
==================

.. zephyr:board-supported-hw::

Devices
=======

System Clock
------------

This board configuration uses the MCU domain timer ``MCU_TIMER0`` as the
system timer, clocked at 25 MHz.

DDR RAM
-------

This board configuration allocates Zephyr:

- 1 MB for IPC (VirtIO / Vrings)
- 4 KB for the Linux remoteproc resource table
- 15 MB for general usage

Serial Port
-----------

This board configuration uses the MCU domain UART ``MCU_UART0`` as console. It
is the Verdin ``UART_4`` interface, on pins 151 (RXD) and 153 (TXD) of the
module's SODIMM connector.

Programming and Debugging
*************************

.. zephyr:board-supported-runners::

The R5F core is started by the Linux running on the Cortex-A53 cores, which
loads the Zephyr image through remoteproc. The board configuration places an
OpenAMP resource table in the image for that purpose.

Build the :zephyr:code-sample:`hello_world` sample for the R5F core:

.. zephyr-app-commands::
   :zephyr-app: samples/hello_world
   :board: verdin_am62p/am62p54/mcu_r5f0_0
   :goals: build

Copy :file:`build/zephyr/zephyr.elf` to :file:`/lib/firmware` on the module
under the name :file:`am62p-mcu-r5f0_0-fw`. Linux loads it and starts the core
at the next boot.

References
**********

.. target-notes::

.. _Toradex Verdin AM62P product page:
   https://www.toradex.com/computer-on-modules/verdin-arm-family/ti-am62p
