1. Install required Python packages

Please run the following command in your terminal:

pip install numpy scipy matplotlib ruptures optuna

2. Running the experiments
Running the script will automatically execute all four algorithms for two measurement sizes: 
m = 250 (PGD, PGD+init, Multilevel, PGD+Multilevel) 
and 
m = 400 (PGD, PGD+init, Multilevel, PGD+Multilevel).
A total of 8 plots will be generated in sequence.

4. Runtime
The full experiment (two runs m = 250 and m = 400) takes approximately 3 to 4 hours in total (due to the constrained dynamic-programming segmentation step and the line-search adaptation of the PGD step size.
PGD is also run multiple times in the PGD+init algorithm. A detailed explanation is provided in the report)