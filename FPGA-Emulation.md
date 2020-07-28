Here's how to emulate the DragonPHY design on an FPGA:
1. Install Vivado if you haven't already.  (Instructions [here](https://git.io/install_vivado_2020_1))
2. Make sure that your emulation dependencies are up-to-date.  (Run in the top-level of the DragonPHY repository)
```shell
> pip uninstall svreal msdsl anasymod
> pip install -e .
```
3. Build FPGA models:
```shell
> python make.py --view fpga
```
4. Change directory to folder that corresponds to the desired emulator architecture:
    * ``tests/fpga_system_tests/emu``: low-level modeling strategy.  Can achieve 5 Mb/s emulation rate.
    * ``tests/fpga_system_tests/emu_macro``: high-level modeling strategy.  Can achieve 80 Mb/s emulation rate.
5. Build the project configuration for the emulator.  Valid options for ``BOARD_NAME`` include ``ZCU106``, ``ZC706``, ``ZC702``, and ``PYNQ_Z1``.  For ``EMU_CLK_FREQ``, ``20e6`` is recommended for the low-level modeling strategy while ``30e6`` is recommended for the high-level strategy.  The emulation throughput is directly proportional to this value.
```shell
> pytest test*.py::test_1 -s --board_name BOARD_NAME --emu_clk_freq EMU_CLK_FREQ
```
6. Before building the FPGA bitstream, check the emulator architecture with a simulation.  This takes 5 minutes for the low-level architecture, or 1-2 minutes for the high-level architecture.
```shell
> pytest test*.py::test_2 -s
```
7. If that looks good, build the FPGA bitstream.  This normally takes about 30 minutes for the low-level architecture or 45 minutes for the high-level architecture.
```shell
> pytest test*.py::test_3 -s
```
8. After that completes, you may want to open the project in Vivado.  This is not required, but is sometimes useful to get a sense of how things went.  To do that, launch Vivado and open the project file ``build/fpga/prj/prj.xpr``.  If you open the implemented design, you can report timing (to make sure there are no timing violations) and report utilization (to make sure the resource utilization looks as expected).
```shell
> vivado &
```
9. Assuming that looks OK, build the firmware that will be loaded onto the FPGA ARM core.  This normally takes 1-3 minutes.
```shell
> pytest test*.py::test_4 -s
```
10. At this point it is time to plug in the FPGA board:
    1. Connect power to the FPGA board (board-dependent; check the user manual for the board if you're not sure).
    2. Connect USB-JTAG and USB-UART.  On some boards (e.g., ``ZCU106``), these are two distinct ports, whereas on others (e.g., ``PYNQ_Z1``) this is a single port/