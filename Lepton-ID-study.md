Welcome to the DiBosonAnalysis wiki!
(First test of the Twiki page, cosmetics will be done after...)

We perform a study to evaluate the ID for leptons used in our program.
The efficiency in this case is: (#reco particle passing the ID/#gen particle)
The variables have been taken from:
* <https://twiki.cern.ch/twiki/bin/viewauth/CMS/HEEPElectronIdentificationRun2#Selection_Cuts_HEEP_V6_0_Recomme>
* <https://twiki.cern.ch/twiki/bin/view/CMS/SWGuideMuonIdRun2#HighPt_Muon>

So HEEP V6.0 for electrons and High_Pt for muons.
The MC version of the samples are: /*/RunIISpring15MiniAODv2-74X_mcRun2_asymptotic_v2-v1/MINIAODSIM

##W+Jets study
First we evaluate this study with a WJets sample binned in HT. 
HT Bins: 100-200, 200-400, 400-600, 600-800, 800-1200, 1200-2500, 2500-Inf
And we compared the results with: AN2015_058_v3
Our goal is to reproduce the efficiency distribution of the ratio Reco/Gen particles reported in pag. 21 of this AN (HEEP ID/gen points)
To run this analisys:

1. cd CMSSW*/src/ (used 7_4_15)
2. cmsenv
3. cd DibosonAnalysis
4. ln -sf analysisClass_ttbarStudy.C src/analysisClass.C
5. make clean
6. make
7. ./main config/inputListExample.txt config/cutFile_mainDiBosonSelection.txt tree/tree output/rootFile output/cutEfficiencyFile

The output (rootFile) contains 2 histograms which can be used to compute the ratio between the number of particles at genLevel and the reco particles which pass the lepton ID.
At genLevel the only selectio is very loose:
* pt>30 GeV
* |eta|<2.5

while the request on the recoLepton is just related to the DeltaR in respect to the gen one. We search for the closest (to the gen lepton) reco lepton, meaning with the minimun DeltaR; if it is less then 0.1 the particle reconstructed is associated with the gen one and is marked as _good_. These _good_ reco particles are requested to pass the ID to be counted in the efficiency.
To compute the efficiency, for now we use just a TGraphAsymmErrors computed 'online' with root -l output.root. Using the function Divide(), we can have the ratio with the correct error bars (using the binomial statistic law).
The reference class can be found here <https://root.cern.ch/doc/master/classTGraphAsymmErrors.html>.
To do so (for electrons), open the output file with root, declare a gr=TGraphAsymmErrors(), gr->Divide(ele_recoGoodPrimo_, ele_N_), gr->Draw("ZAP").

![Efficiency Results](https://github.com/simoneg90/DiBosonAnalysis/blob/master/sample_images/electron_EffWJets.png)


##Study with WPrime samples
For the next step in our test for the lepton ID we used 2 WPrimeToLNu samples. The one of 3600 GeV mass and the 4000 GeV mass for both electrons and muons, comparing our result with: AN2015_094_v4
In this case the efficiency is computed between the reco particle and the reco particle passing the ID: (#reco particle passing the ID/#reco particle).
The matching with the gen particle and the request for the gen particle are the same of the study presented above.
The only difference is the point 4. of the analysis step:

4'. ln -sf analysisClass_ttbarStudy_WPrimeControl.C src/analysisClass.C

To obtain the ratio plot, open the output file with root, declare a gr=TGraphAsymmErrors(), gr->Divide(ele_GOOD_1, ele_RECO_1), gr->Draw("ZAP").
The whole 'code' chain for superimposing two Graphs is:

    TFile *_file0 = TFile::Open("eff_Wprime/WPrime_MuNu_3600/WPrime_MuNu_3600.root")
    gr = new TGraphAsymmErrors()
    gr->Divide(muon_GOOD_1, muon_RECO_1)
    gr->Draw("ZAP")
    TFile *_file1 = TFile::Open("eff_Wprime/WPrime_MuNu_4400/WPrime_MuNu_4400.root")
    gr1 = new TGraphAsymmErrors()
    gr1->Divide(muon_GOOD_1, muon_RECO_1)
    gr->SetLineColor(kRed)
    gr->SetMarkerColor(kRed)
    gr1->SetLineColor(kBlue)
    gr1->SetMarkerColor(kBlue)
    gr1->Draw("SAMEZP")
    gr->GetXaxis()->SetTitle("pt [GeV]")
    gr->GetYaxis()->SetTitle("#varepsilon")
    c1->SetGrid()
For the Electron channel we obtained:
![Electron Efficiency](https://github.com/simoneg90/DiBosonAnalysis/blob/master/sample_images/electron_EffWPrime.png)

While for the Muons:
![Muon Efficiency](https://github.com/simoneg90/DiBosonAnalysis/blob/master/sample_images/muon_EffWPrime.png)
