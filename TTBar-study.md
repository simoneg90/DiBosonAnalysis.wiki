
#TTbar study

This study is fundamental for the V-tagging efficiency used in HEP analysis. We first tried to reproduce the results reported in: AN2015_197_v11.
The first part of the study has been focused on the cut based part. The requirements for all the objects used and the final selections.

The analysis steps to reproduce this analysis are:

    cd CMSSW*/src/ (used 7_4_15)
    cmsenv
    cd DibosonAnalysis
    ln -sf analysisClass_ttbarEfficiency.C src/analysisClass.C
    make clean
    make
    ./main config/inputListExample.txt config/cutFile_ttbarSelection.txt tree/tree output/rootFile output/cutEfficiencyFile

This can be done to test the program on one or more rootFiles.
However the samples used for this study are:

* WJets (HT: 100-200, 200-400, 400-600, 600-800, 800-1200, 1200-2500, 2500-Inf)
* Diboson (ZZ, WZ, WW)
* TTBar
* SingleTop

The description of these samples can be found in: AN2015_196_v8
We used: /*/RunIISpring15MiniAODv2-74X_mcRun2_asymptotic_v2-v1/MINIAODSIM version, while for the Data we used: Run2015D-PromptReco-v4/MINIAOD + Run2015D-05Oct2015-v1/MINIAOD
We have to run on the CRAB output for both Data and MC. To do so, we first need a list of files to run on:

    cd DibosonAnalysis
    ./scripts/makeList.sh /pnfs/..../0000/ analysisFolder/Dataset/outputList

_BEWARE_ outputList is only the name of the file without the .txt at the end! Please do not add the extension!
This has to be done for each dataset.
Then we need to run the analysis on those lists:

    cd DibosonAnalysis
    mkdir outputFolder
    ./scripts/myLaunchAnalysis.sh analysisFolder/ outputFolder/

This script submit in batch all the jobs, using the submit_batch_T2_split.py script.
The next step is to hadd all those files in one for each 

    cd DibosonAnalysis
    mkdir rootFolder/
    ./scripts/haddFile.sh outputFolder/ rootFolder/ username[for /t3 folder]

This bash script will hadd every reduced_skim.root file in a rootFile with the dataset name in another folder used only for this type of data (/t3 can be used).

The final step requires plotting. We use a .cc program called doPlots.cc. Its usage is easy:

    cd DibosonAnalysis
    ./doPlots plotList.txt lumi[fb-1] outName efficiency_file scaleMC superimposeAndRescaleTo1

Its outputs are 3 files (outName.png, outName.pdf and outName.root) which contain the THstack of the MC samples with the Data superimposed (if data are in the plotList.txt) and the pull underneath it.
The schema of plotList.txt is:

| legName   | file      | xsec     | var            | cut        | bin      | min    | Max   | title   | title   |
| --------- | --------- | -------- | -------------- | ---------- | -------- | ------ | ----- | ------- | ------- |
| BKG       | rootfile  | xsec1    | variableToPlot | cutToApply | histoBin | xMin   | xMax  | xTitle  | yTitle  |
| BKG       | rootfile1 | xsec2    | variableToPlot | cutToApply | histoBin | xMin   | xMax  | xTitle  | yTitle  |
| BKG1      | rootfile2 | xsec3    | variableToPlot | cutToApply | histoBin | xMin   | xMax  | xTitle  | yTitle  |
| data      | rootfile3 | 1        | variableToPlot | cutToApply | histoBin | xMin   | xMax  | xTitle  | yTitle  |
| signal    | rootfile4 | 1        | variableToPlot | cutToApply | histoBin | xMin   | xMax  | xTitle  | yTitle  |

Of course this is only a schematic table, you don't have to put '|' in your plotList.txt as well as you don't have to put the title for each columns (legName, file, ...).

If cuts are not necessary, just put '-' instead of cutToApply. The labels 'data' and 'signal' *must not* have capital letters or numbers. Are possible more files for data and signal, and many signals files (each one with a different label).
To create more then one plot at once, you can use the doManyPlots.py script:

    cd DibosonAnalysis
    mkdir plotFolder
    ./scripts/doManyPlots.py -i rootList.txt -l cut_list.txt -L 1.78 -P plotFolder/ -d doScale -S superimposeAndRescaleTo1 -Y doLogYScale

where rootList.txt is:

| legName   | file       | xsec     |
| --------- | ---------- | -------- |
| BKG       | file.root  |  120     |
| BKG1      | file1.root |  10      |

and cut_list.txt is:

| variable   | cut        | bins    | xMin    | xMax    | xTitle  | yTitle  |
| ---------- | ---------- | ------- | ------- | ------- | ------- | ------- |
| leptonPt   | "eta<2.1"  |  10     |  10     | 20      |  pt[GeV]|  Evt    |
| W_pt       | "pt>120"   |  500    |  100    | 500     |  pt[GeV]|  EvT    |

