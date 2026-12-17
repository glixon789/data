I'll rebuild the project as a runnable Python ZIP package, without the UI/dashboard for now.

I'll retain the important requirements from your earlier project:
- Exactly 10,000 UAV flight-data rows.
- Predator-class and Heron-class aircraft profiles.
- Every flight starts on the runway at altitude 0, followed by take-off roll, climb, cruise, descent and landing.
- Sunny, cold and rainy weather conditions.
- XGBoost-based early fault prediction, retaining the 8-second prediction horizon and 1/3/10-row historical features.
- Ethernet-based monitoring code for transferring readings between two computers.
- Human-readable Excel output with green, yellow and red highlighted rows.
- Separate training, testing, generated dataset and result files.
Important: The dataset will be realistically structured, source-informed simulated data, not actual classified or publicly verified Predator/Heron flight recordings. I'll clearly document which parameters are source-based and which are simulation assumptions.
ZIP created and verified
UAV EngineWarning – 10,000 Rows
Ready

The ZIP includes the Python code, dataset, trained model, Excel reports, documentation and Ethernet demonstration.
 Download complete ZIP
Individual files
- Formatted Excel report
- 10,000-row dataset CSV
- Dataset explanation
- Public data sources
- Run instructions

1. Dataset verification
10,000
Dataset rows


20
Simulated flights


19
Original data columns


3
Weather conditions



Aircraft profile	Flights
Predator-class	10
Heron-class	10
Weather	Flights
Sunny	7
Cold	7
Rainy	6
Every flight begins at runway altitude zero and follows the complete flight sequence.
2. Excel output
The workbook has six sheets:
- Read Me
- Flight Summary
- Test Readings
- Alerts Only
- Data Dictionary
- Sources & Limits
The test readings use Excel conditional formatting, so entire rows are highlighted according to their alert status.
GREEN – Normal

No early-warning condition detected.YELLOW – Watch

Check sensor readings and monitor the trend.RED – Critical

High predicted fault probability or configured engineering-limit breach. Follow approved procedures.
3. Model execution results
Training and testing executed
Evaluation	Result
Training data	7,000 rows
Testing data	3,000 rows
Training flights	14
Unseen testing flights	6
XGBoost test accuracy	95.1%
Prediction horizon	8 seconds
These are results on simulated data only, not real aircraft performance.
4. How to run it
1. Extract the ZIP.
2. Open the extracted folder in VS Code.
3. Open its terminal.
4. Install dependencies:
pip install -r requirements.txt


5. Run:
python run_project.py


6. Open outputs/UAV_Early_Warning_Report.xlsx.

The Ethernet demonstration is also included separately. It demonstrates sending telemetry from one computer to another over TCP, including stale-data and connection-loss notifications. It is not connected to actual aircraft systems.
5. References used
The documentation identifies the sources and their limitations:
- US Air Force – MQ-1B Predator specifications.
- IAI – Heron official specifications.
- EASA – Rotax 914 Type Certificate Data Sheet.
One important thing before showing this to your guide: Ask whether the synthetic Predator/Heron profiles are acceptable as an initial prototype dataset, or whether they expect a dataset containing actual recorded UAV telemetry. Actual Heron engine specifications and sensor mappings still need verification with the relevant operator.

The next stage can be connecting the project to the actual data format supplied by your guide, without changing the core prediction logic.
