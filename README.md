# Battery Management System Simulation

A Python notebook that models how an electric vehicle moves from startup to drive and responds to faults. Each click runs one control cycle. You can change simulated inputs and inspect the resulting state, shutdown flag and printed CAN signals.

[Open the notebook](bms_state_machine.ipynb)

## Try a fault and recovery

1. Clone this repository and run the following commands in its directory.

   ```sh
   python -m pip install jupyterlab ipywidgets
   python -m jupyterlab bms_state_machine.ipynb
   ```

2. Run the cells through the **Run BMS** button. Leave the test cells for later.
3. With the simulated accumulator at 350 V, set the bus to 320 V. Check **Car On** and click **Run BMS** twice to step through `PRECHARGE` and `READY`.
4. Check **Drive Enable** and step again to enter `DRIVE`.
5. Uncheck **Voltage Sense Protection OK** and step. The state changes to `FAULT` and the simulated shutdown circuit opens.
6. Restore the checkbox and step again. The fault stays latched. Check **Reset BMS** and step to return to `OFF`.

## Test coverage

The final 13 cells print PASS or FAIL. Run them after the simulation definitions. Rerun the state initialization cell before returning to the controls.

| Group | Checks | Scenarios |
| --- | ---: | --- |
| Startup | 3 | Power on, precharge completion, drive enable |
| Fault detection | 8 | Overvoltage, undervoltage, overtemperature, two sensor disconnects, internal fault, voltage sense protection failure, precharge timeout |
| Recovery | 2 | Fault latching and manual reset |

This is an educational simulation. It does not communicate with physical CAN hardware or control a battery pack.