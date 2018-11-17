Welcome to the Pyomo-Self-guide-and-Analysis wiki!
## Directory 경로 
cd Dropbox (AIenergy)
cd AIenergy Team Folder
cd JEET_Sini
cd Code
cd Dropbox (AIenergy)\Dropbox_sini\SINI_Research\Electric Vehicle Research\Subject 2_EV pattern^&Scenario tree\Jeet_Old\Code

runph --model-directory=.py --instance-directory=nodedata_10 --default-rho=1 --solver=cplex --traceback --verbose

--termdiff-threshold = value, 

> x.txt  텍스트 결과 출력


결과 Find
FirstStageCost

ThirdStageCost
X-hat variable values
Scenario tree variable values           : Variables and PH Firststage cost
Waiting for scenario sub-problem solves
parent=None Expected cost of (sub)tree rooted at node : Root Node



runef -m OPT2.py -s Nodedata  --solve --solver=cplex >> .txt

runph -m "OPT4_ Trans0_6.py" -i "ScenarioTree_Temp\Nodedata (7)" --default-rho=1 --termdiff-threshold=0.05 --solver=cplex --scenario-solver-options="threads=1" --traceback --verbose > Trans0_Test.txt\



###### Error Detecting Code
runph -m runph -m "OPT4_ Trans0_6.py" -i "ScenarioTree_Temp\Nodedata (7)" --default-rho=1 --termdiff-threshold=0.05 
--solver=cplex --report-for-zero-variable-values --report-only-nonconverged-variables 
--solution-writer=pyomo.pysp.plugins.csvsolutionwriter --traceback --verbose > Trans0_Detecting_Notconverge_Test.txt


###### Scenairo --Solve-Ef 
runph -m runph -m "OPT4_ Trans0_6.py" -i "ScenarioTree_Temp\Nodedata (7)" --default-rho=1 --termdiff-threshold=0.05 \
--solver=cplex --report-for-zero-variable-values --solve-ef \
--solution-writer=pyomo.pysp.plugins.csvsolutionwriter= --traceback --verbose > Trans0_solve_ef.txt

###### Scenairo Bundling Method 
runph -m runph -m "OPT4_ Trans0_6.py" -i "ScenarioTree_Temp\Nodedata (7)" --default-rho=1 --termdiff-threshold=0.05 \
--solver=cplex --report-for-zero-variable-values --scenario-bundle-specification="BundleStructure.dat"     \
--solution-writer=pyomo.pysp.plugins.csvsolutionwriter --traceback --verbose > Trans0_solve_ef.txt

** Reltated Command 
--create-random-bundles=10 10개의 random bundle을 생성 
**
