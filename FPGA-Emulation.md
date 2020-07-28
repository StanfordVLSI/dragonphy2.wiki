This page is about emulating the DragonPHY design on an FPGA.  The first section consists of instructions to replicate the emulator that is run as part of the regression testing setup.  Subsequent sections talk about writing your own tests and possible future areas for work.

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
    5. ``chan_delay``: Time delay of the channel (i.e., time when the channel step response becomes non-zero).  Default value is ``31.25e-12``, which is ``0.5 UI``.  If you decrease ``chan_delay`` towards ``0``, the PI control codes should decrease; if you increase it towards ``62.5e-12``, then the codes should increase.
16. Sometimes it is useful to look at waveforms captured from the FPGA's Integrated Logic Analyzer (ILA).  To do that, launch Vivado, open ``build/fpga/prj/prj.xpr``, and then open the Hardware Manager.  Connect to the FPGA but do not reprogram it, since that will restart the emulator.  You can then select signals for probing and set triggering options using the ILA window.

## Writing your own tests

If you want to change JTAG reads/writes, then you can copy the ``test_6`` function definition from ``test*.py`` into your own file, and edit from there.  You'll notice that the interaction between the emulator and host computer takes place by sending ASCII commands over the USB UART link, mostly to read and write JTAG registers as in CPU-based tests.  In writing your own tests, you don't necessarily have to use ``pytest`` unless you want your test to be used in the regression suite.

Creating your own test stimulus in Python is likely sufficient for many emulation use cases, but there may be times where you want to change something in the emulator hardware or firmware.  To do that, it's recommended to copy the ``emu`` or ``emu_macro`` folder as a starting point (depending on whether you want to use the low-level or high-level architecture).  You can then make these kinds of changes:
1. Be able to probe different signals using the ILA: edit ``simctrl.yaml`` in the ``digital_probes`` section.  This will require you to rebuild the emulator starting from step 3 (i.e., ``test_3``, then ``test_4``, then ``test_5``, then ``test_6``).
2. Add functions to the ARM core firmware: edit ``main.c``.  You'll see that this code consists of the UART interpreter that the Python code on the host computer is interacting with.  You might want to add some higher-level features to the firmware that can be invoked over UART as a method for speeding up emulation.  This requires rebuilding the emulator from step 4.
3. Add more signals that can be read/written by the ARM core: edit ``simctrl.yaml`` in the 

Since we already have two working emulation examples, it's recommended to use one of those as a starting point.  You can copy the ``emu`` or ``emu_macro`` folder to a convenient spot and then start modifying the code.  Most likely, this folder should go outside of the ``tests`` folder (unless you want the code you're working on to be included in regression testing).

Here are some possible changes that you might want to make:
1. Update the JTAG reads/writes: For this, you only need to edit ``test*.py`` in the ``test_6`` function definition.  In fact, if that is the If you're developing your own experiment