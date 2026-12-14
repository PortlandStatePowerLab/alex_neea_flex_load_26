# NEEA Flexible Load Research

This repository contains research code and inputs from the Portland State University Power Engineering Lab’s flexible load project, funded by the Northwest Energy Efficiency Alliance (NEEA). The main deliverable is an Excel and Python calculator that uses [OCHRE](https://github.com/NREL/OCHRE) to estimate how much frequency regulation residential loads can provide and how closely they track a grid signal.

## Run the Frequency Regulation Calculator

1. Clone or download the [Flex Load Regulation Calculator repository](https://github.com/PortlandStatePowerLab/flex_load_regulation_calculator). This research repository records a specific calculator revision under `Final Regulation Code/flex_load_regulation_calculator`. Get the workbook and its simulation inputs from the dedicated calculator repository.
2. On Windows, install Python **3.12.10** and open `NEEA_Flex_Load_Regulation_Calculator.xlsm` in desktop Excel with VBA macros enabled. Keep the workbook, Python code, and input folders together. The first run needs internet access to install dependencies and write access to the calculator folder.
3. On the **Calculator** sheet, select one load type, import a matching example XML or enter the device inputs, and set the run window and regulation direction. Click **Run OCHRE**, choose the signal source, and select a results folder.

The calculator supports heat pump and electric resistance water heaters, HVAC, EV chargers, clothes dryers, and home batteries. It can test up to three sine-wave periods in one run or replay recorded Area Control Error (ACE) from a CSV or Excel file. Results include directional capacity in kW per device, tracking plots, and a performance score based on delay, correlation, and precision. INC and DEC use the generation-side convention. INC reduces net consumption and DEC increases it. Dryers and EV chargers support INC only in the workbook.

See the [calculator README](https://github.com/PortlandStatePowerLab/flex_load_regulation_calculator#readme) for setup, signal formats, scoring, troubleshooting, and regression tests. The [regulation user guide](https://github.com/PortlandStatePowerLab/flex_load_regulation_calculator/blob/0b604eb4f77e13328569fc93a5a53bb438808e87/Technical_Flex_Load_Calculator_User_Guide_Regulation.pdf) covers the workbook workflow in more detail.

## Research files

| Path | Contents |
| --- | --- |
| [ACE](ACE/) | ACE frequency analysis script and CAISO historical data notes |
| [Inverter](Inverter/) | Experimental four-quadrant inverter model for OCHRE and a dwelling test script, copied from [Midrar's inverter repository](https://github.com/PortlandStatePowerLab/midrar_ochre_generic_inverter_model_2026) |
| [General Testing Code](General%20Testing%20Code/) | Exploratory signal analysis and OCHRE simulation scripts |
| [Metadata](Metadata/) and [Weather](Weather/) | Oregon building metadata and Portland International Airport weather data |
| [XML Flex Load Structure](XML%20Flex%20Load%20Structure/) | Blank and example device XML files and a Python XML generator |

For calculator development, start with `Code/main.py` for Excel inputs and outputs, `Code/F1_Main.py` for the simulation workflow, `Code/B2_Regulation.py` for dispatch, and `Code/C4_Performance_Score.py` for scoring. These files are in the dedicated calculator repository.

## Contributors and related repositories

- Alex Wardwell — [Flex Load Regulation Calculator](https://github.com/PortlandStatePowerLab/flex_load_regulation_calculator)
- Othman Murad — [Flex Load Reserve Calculator](https://github.com/PortlandStatePowerLab/flex_load_reserve_calculator) and [research repository](https://github.com/PortlandStatePowerLab/othman_neea_flex_load_calculator_26)
- Thomas Metzler — [research repository](https://github.com/PortlandStatePowerLab/thomas_neea_flex_load_26)
- Midrar Adham — [inverter research repository](https://github.com/PortlandStatePowerLab/midrar_ochre_generic_inverter_model_2026)
