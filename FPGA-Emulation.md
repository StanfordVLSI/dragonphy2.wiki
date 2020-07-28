This page is about emulating the DragonPHY design on an FPGA.  These instructions are followed by some comments about writing your own tests.

## Instructions

1. Install Vivado if you haven't already.  (Instructions [here](https://git.io/install_vivado_2020_1))
2. Switch to the ``master`` branch of DragonPHY and make sure it is up-to-date.
3. If you are using the ZCU106 board, open ``setup.py`` and update the ``anasymod`` version to ``0.3.3``, which adds support for that board.
4. Make sure that your emulation dependencies are up-to-date.  (Run in the top-level of the DragonPHY repository)
```shell
> pip uninstall svreal msdsl anasymod
> pip install -e .
```
5. Build FPGA models:
```shell
> python make.py --view fpga
```
6. Change directory to folder that corresponds to the desired emulator architecture:
    * ``tests/fpga_system_tests/emu``: low-level modeling strategy.  Can achieve 5 Mb/s emulation rate.
    * ``tests/fpga_system_tests/emu_macro``: high-level modeling strategy.  Can achieve 80 Mb/s emulation rate.
7. Build the project configuration for the emulator.  Valid options for ``BOARD_NAME`` include ``ZCU106``, ``ZC706``, ``ZC702``, and ``PYNQ_Z1``.  For ``EMU_CLK_FREQ``, ``20e6`` is recommended for the low-level modeling strategy while ``30e6`` is recommended for the high-level strategy.  The emulation throughput is directly proportional to this value.
```shell
> pytest test*.py::test_1 -s --board_name BOARD_NAME --emu_clk_freq EMU_CLK_FREQ
```
8. Before building the FPGA bitstream, check the emulator architecture with a simulation.  This takes 5 minutes for the low-level architecture, or 1-2 minutes for the high-level architecture.
```shell
> pytest test*.py::test_2 -s
```
9. If that looks good, build the FPGA bitstream.  This normally takes about 30 minutes for the low-level architecture or 45 minutes for the high-level architecture.
```shell
> pytest test*.py::test_3 -s
```
10. After that completes, you may want to open the project in Vivado.  This is not required, but is sometimes useful to get a sense of how things went.  To do that, launch Vivado and open the project file ``build/fpga/prj/prj.xpr``.  If you open the implemented design, you can report timing (to make sure there are no timing violations) and report utilization (to make sure the resource utilization looks as expected).
```shell
> vivado &
```
11. Assuming that looks OK, build the firmware that will be loaded onto the FPGA ARM core.  This normally takes 1-3 minutes.
```shell
> pytest test*.py::test_4 -s
```
12. At this point it is time to plug in the FPGA board:
    1. Connect power to the FPGA board (board-dependent; check the user manual for the board if you're not sure).
    2. Connect ``USB JTAG`` and ``USB UART`` to the host computer.  For ``ZCU106``, the connector locations are shown [here](https://www.xilinx.com/products/boards-and-kits/zcu106/_jcr_content/root/parsys/xilinxtabs2/childParsys-hardware/xilinximage.img.jpg/1519858174573.jpg).
    3. As you plug in ``USB UART``, make a note of the corresponding device name in Linux.  You can do this by looking at the last few lines of ``dmesg`` right after plugging in that USB cable:
```shell
> dmesg | tail
```
13. Now program the FPGA board:
```shell
> pytest test*.py::test_5 -s
```
14. Finally, run the emulation.
    1. Note that ``--ffe_length`` must be specified and match the value in ``config/system.yml``, while ``EMU_CLK_FREQ`` must match the value specified for ``test_1`` (this will be cleaned up in the future).
    2. For ``SER_PORT``, use the device name found from ``dmesg`` (something like ``/dev/ttyUSB0``, ``/dev/ttyUSB1``, etc.).  
```shell
> pytest test*.py::test_6 -s --ffe_length 10 --ser_port SER_PORT --emu_clk_freq EMU_CLK_FREQ
```
15. If that looks good, there are various additional arguments that can be passed to ``test_6``:
    1. ``prbs_test_dur``: Duration of the PRBS test, in seconds.  Default value is 10 seconds, which is 50 Mb for the low-level architecture, or 800 Mb for the high-level architecture.
    2. ``jitter_rms``: RMS jitter of the ADC sampling times, in seconds.  Default value is ``0``; our design can tolerate up to about ``2.6e-12`` with other settings at their defaults.
    3. ``noise_rms``: RMS noise added to voltages sampled by ADC, in volts.  Default value is ``0``; our design can tolerate up to about ``56e-3`` with other settings at their defaults.
    4. ``chan_tau``: Time constant of the channel, assuming a simple first-order exponent step response.  Default value is ``25e-12``; our design can tolerate up to about ``217e-12`` with other settings at their defaults.  The emulator can be configured at runtime with a non-exponential step response, but this currently has to be done in Python, rather than through the command line.
    5. ``chan_delay``: Time delay of the channel (i.e., time when the channel step response becomes non-zero).  Default value is ``31.25e-12``, which is ``0.5 UI``.  If you decrease the 