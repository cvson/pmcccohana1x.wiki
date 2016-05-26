## Code organization
[[/include |/include]]: just link to header files in /sample/src

[[/fitparam |/fitparam]]: define parameter to fit
* AnaFitParameters.hh : base class
* DetParameters.hh  : for detector parameter
* FluxParameters.hh  : for flux parameter
* ScaleParameters.hh  : for scale parameter
* XsecParameters.hh   : for cross-section parameter

[[/sample |/sample]]	: use to interface w/ samples to fit
* baseTree.hh : To define selection, sample, basic plots; and define  GetEvents(std::vector<AnaSample*> ana_samples)
* baseTreeDet.hh  : specific for detector systematic study, and generate response
* baseTreeWeight.hh  : specific for xsec model
* AnaEvent.hh  : Define information to store
* AnaSample.hh  : Define base sample
* FitSample.hh  : Define sample to fit, binning, prediction, histogram, chisquare
* Setting.hh : file numbers for normalization factor, different between two versions of NEUT

[[/src |/src]]  : objects to execute
* cc1picohfit.cc	     
* dataPlot.cc		  
* generateDetectorResponseFVTime.cc  
* generateResponseFunction.cc  
* simpleTest2allpara.cc  
* simpleTest2ScaleOnly.cc
* checkFSI.cc	     
* dataPlotfake.cc		  
* generateDetectorResponseHitEff.cc  
* genievsneutPlot.cc		  
* simpleTest2.cc	 
* testFluxCovariance.cc
* checkT2KReweight.cc  
* generateBasicPlot.cc	  
* generateDetectorResponseNoise.cc   
* Makefile			  
* simpleTest2nodet.cc
* checkVeract.cc	     
* generateDetectorResponse.cc  
* generateDetectorResponseReco.cc    
* optimizeCutFSI.cc		  
* simpleTest2noflux.cc

[[/utils |/utils]]  
[[/xsecfit |/xsecfit]]
 
[[/inputs |/inputs]]: contain response function for xsec and detector response

[[/outputs |/outputs]]: to store outputs 

[[/jobs |/jobs]]: script to submit jobs  

[[Makefile | Makefile]]: use to compile  
	

[[/bin |/bin]]: folder to store executive files
## How to compile

## Macros to run
[[/macros |/macros]] 