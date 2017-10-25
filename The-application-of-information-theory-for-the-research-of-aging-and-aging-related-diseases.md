The application of information theory for the research of aging and aging-related diseases  


### David Blokh 


C.D. Technologies Ltd., Israel  


### Ilia Stambler 


Department of Science, Technology and Society, Bar Ilan University, Ramat Gan, Israel  


Received 18 August 2015, Revised 13 March 2016, Accepted 19 March 2016, Available online 19 March 2016.  


crossmark-logo  


Show less  


https://doi.org/10.1016/j.pneurobio.2016.03.005Get rights and content  


## Highlights  


•  


Information theory (IT) gives unique diagnostic abilities for age-related diseases.  


•  


IT has been used in the study of neurodegeneration, cancer, diabetes and heart disease.  


•  


IT can provide insight into the nature of aging as a problem of deregulation.  



## Abstract  


This article reviews the application of information-theoretical analysis, employing measures of entropy and mutual information, for the study of aging and aging-related diseases. The research of aging and aging-related diseases is particularly suitable for the application of information theory methods, as aging processes and related diseases are multi-parametric, with continuous parameters coexisting alongside discrete parameters, and with the relations between the parameters being as a rule non-linear. Information theory provides unique analytical capabilities for the solution of such problems, with unique advantages over common linear biostatistics. Among the age-related diseases, information theory has been used in the study of neurodegenerative diseases (particularly using EEG time series for diagnosis and prediction), cancer (particularly for establishing individual and combined cancer biomarkers), diabetes (mainly utilizing mutual information to characterize the diseased and aging states), and heart disease (mainly for the analysis of heart rate variability). Few works have employed information theory for the analysis of general aging processes and frailty, as underlying determinants and possible early preclinical diagnostic measures for aging-related diseases. Generally, the use of information-theoretical analysis permits not only establishing the (non-linear) correlations between diagnostic or therapeutic parameters of interest, but may also provide a theoretical insight into the nature of aging and related diseases by establishing the measures of variability, adaptation, regulation or homeostasis, within a system of interest. It may be hoped that the increased use of such measures in research may considerably increase diagnostic and therapeutic capabilities and the fundamental theoretical mathematical understanding of aging and disease.  


Abbreviations  


AMI auto-mutual information 

ApE napproximate entropy  

CMI cross mutual information  

ECG electrocardiogram  

EEG  electroencephalogram  

HRV  heart rate variability  

MEG  magnetoencephalogram

MSE multiscale entropy  

NCI  normalized complexity index  

NMI  normalized mutual information  

NSE  normalized Shannon entropy  

PBMC  peripheral blood mononuclear cells  

SampEn sample entropy  


Keywords  


Information theory Aging Aging-related disease Diagnosis EntropyHomeostasis  


## 1. Introduction  


The use of advanced mathematical apparatus could be of great potential significance for biomedicine. Some of the first important uses of theoretically grounded mathematical modeling in biology are presented in the monographs of Lotka (1925) and Volterra (1931). However, since then to the present, biology did not experience what happened in the twentieth century in physics, what Eugene P. Wigner termed “the unreasonable effectiveness of mathematics in the natural sciences” (Wigner, 1960). That is to say, there seemingly appeared no tangibly practical or theoretically significant results thanks to the use of theoretically grounded mathematical models in biology. Also, one of the greatest mathematicians of the twentieth century, Israel Gelfand noted “the incredible lack of effectiveness of mathematics in biology” (quoted in Arnol’d, 1998). Apparently, the “lack of effectiveness” is due to the complexity of biological problems as well as to the absence of adequate mathematical apparatus.  


Hence the methods of data processing assume such a prominent role in biology, namely the methods of empirical discovery of consistent patterns. The two should not be confused: theoretically grounded modeling is as distinct from empirical data processing as application of the Newtonian laws of motion is different from calculating optimal motion regimens in sports (according to some selected criteria). The first works in the field of empirical data processing were done in the second half of the nineteenth century by Francis Galton (e.g. Galton, 1888). Later on, Francis Galton, Charles Pearson and Ronald Fisher created biostatistics. However, in the second half of the twentieth century, there emerged problems – such as the estimation of non-linear relations between risk factors and diseases, the estimation of combined influences of several risk factors, the evaluation of heterogeneity or variability of a group of parameters – which could not be solved within the methodological framework of biostatistics. An adequate approach for the solution of such and other problems unsolvable by biostatistics is the information-theoretical analysis, using such measures as entropy and mutual information (see the overview of the methodological apparatus of information theory below).  


The current article reviews the application of information-theoretical analysis for the investigation of aging and aging-related diseases. The research of aging and aging-related diseases is particularly suitable for the application of information theory methods, as aging processes are multi-parametric, where continuous parameters coexist side by side with discrete parameters, and where the relations between the parameters are as a rule non-linear. These constraints prohibit or make it difficult to study problems of aging and aging-related diseases by biostatistical methods, and thus necessitate the use of information-theoretical analysis. A more detailed account of the limitations of biostatistics and advantages of information-theoretical analysis is presented elsewhere (Blokh and Stambler, 2015a).  


Notably, the potential value of using information theory for the study of aging has been recognized almost immediately after the first positing of information theory by Claude Shannon (Shannon and Weaver, 1949). As stated by one of the pioneers in the application of information theory in biology, Henry Quastler, “The basic concepts of information theory – measures of information, of noise, of constraint, of redundancy – establish the possibility of associating precise (although relative) measures with things like form, specificity, lawfulness, structure, degree of organization. … Closely related is the problem of destruction of orderliness. In biology, this is the problem of aging and decay” (Quastler, 1958). And later on, the prominent American biogerontologist Bernard Strehler hoped that information theory would be used in aging and longevity research to determine whether “the deterioration of organisms with time” is due to “the disorganization of a stored collection of directions (information)” or “the disruption of information transmitting or decoding machinery.” He further envisioned that it would help to solve “the special problems encountered in the design of self-replicating machines” and “self-replicating and self-repairing machines,” particularly referring to DNA replication and DNA repair (Strehler, 1960). Yet, surprisingly, since then very little actual work has been done on the use of information theory in the study of aging and aging-related diseases. One explanation may be simply because the majority of biologists involved in these fields were not trained in those methods, or even familiar with them, though their application can be as convenient as that of biostatistics. The present paper will review some of the works employing information-theoretical methodology. There are grounds to hope that its wider use by a greater number of biomedical researchers will yield significant practical dividends for the study of aging and accompanying diseases.  


## 2. Methodological apparatus of information theory  


Briefly, the information-theoretical approach involves the following conceptual and methodological apparatus. The main concept of information theory is entropy.  


Let X be a discrete random variable with a distribution function  


X	x1	x2	…….	xn  


P	p1	p2	…….	pn  


Entropy of random variable X is:  


(1)  


where pi is the probability of outcome xi occurring.  


Entropy has the following properties:  


1.  


0 ≤ Н(Х)  


2.  


Н(Х) = 0 if and only if the “random” variable X has only a single outcome, that is to say, this is a certain event.  


3.  


Of all random variables with an equal amount of outcomes, the random variable with the outcomes having equal probability, will have the highest entropy. That is to say, of all random variables with n outcomes, the random variable Y will have the greatest entropy if the probability of all its outcomes equals 1/n.  


4.  


Let X and Y be discrete random variables, and XY is the product of those random variables. Н(ХY) = Н(Х) + Н(Y) if and only if X and Y are independent.  


These properties permit considering entropy as a measure of uncertainty of a random variable.  


Simply put, information theory provides the theoretical basis for the measurement of information. Information increases our knowledge of some phenomena, thus decreases the degree of uncertainty about those phenomena. The concept of entropy allows the researchers to precisely measure the degree of uncertainty of the random variables describing some phenomenon, event, experiment or system. For n equally probable outcomes, the degree of uncertainty will depend on the number of outcomes – n. Thus, if there is only one outcome (n = 1), then the event is certain, in other words, its uncertainty is zero. With increasing n, the uncertainty, or the difficulty to predict a particular event, increases.  


The concept of entropy can be conveniently clarified with the use of an example. Consider random variables Xk, where k = 0,1,2,3, … (k here is the index of a particular variable). Each variable can assume 2k values (2°, 21, 22,…). The probability P of each value of the variable is 1/2k (1, 0.5, 025,…). Thus, for example, the variable Х0 assumes only the value 0 (only one outcome). Accordingly, the probability of this only outcome P = 1 (100%). Therefore, for this random variable, the entropy (or the degree of uncertainty), H(X0) = −1×log21 = 0. Similarly, for the variable X1, which assumes the values 0 and 1, the probability P for 0 is 0.5, and also the probability for 1 is 0.5 (2 equally probable outcomes). The entropy (degree of uncertainty) in this case equals:  

 
. In the same way, for X2, taking the values 0,1,2,3, the outcome probabilities for these values are respectively: 0.25, 0.25, 0.25, 0.25. And the entropy will be  

 
. Further, for X3, assuming the values 0,1,2,3,4,5,6,7 (i.e. 8 equally probable outcomes):  


X3	0	1	2	3	4	5	6	7  


P	0.125	0.125	0.125	0.125	0.125	0.125	0.125	0.125  


The entropy :  


.Thus, the entropies of these random variables equal, respectively: 0,1,2,3. And so forth…  


For a random variable X assuming the following 10 values:  


X	0	1	2	3	4	5	7	8	9  


P	0.5	0.075	0.075	0.075	0.075	0.04	0.04	0.04	0.04  


its entropy  

 
.  


Note that the uncertainty of this random variable is more than the uncertainty of the random variable assuming 4 equally probable outcomes (H2), but less than the uncertainty of the random variable assuming 8 equally probable outcomes (H3). For an equal number of outcomes, the entropy value for equally probable outcomes is higher as compared to the entropy for the same number of outcomes having unequal probability.  


The measures of entropy are formally simple, and have been routinely included in statistical analysis packages, such as SPSS (e.g. Acton and Miller, 2009) or can be conveniently customized or programmed.  


In many cases, an adequate measure of uncertainty for a discrete random variable is the normalized Shannon entropy, whose maximal value does not depend on the amount of outcomes of a random variable.  


Let X be a discrete random variable. Normalized Shannon entropy of random variable X is:  


(2)  


The normalized Shannon entropy has the following properties:  


1.  


0 ≤ S(X) ≤ 1  


2.  


S(Х) = 0 if and only if the “random” variable X has only one outcome, a certain event  


3.  


S(Х) = 1 if and only if the probability for all the outcomes of a random variable X are equal, the maximally uncertain event.  


Thus, entropy and normalized Shannon entropy are the information-theoretical measures of uncertainty of a random variable. The uncertainty can also be interpreted as “variability” or “irregularity”.  


It should be noted that the great utility of information theory for the description of biological and biomedical systems in a large measure derives from its ability to describe separate systems (e.g. experiments, events, phenomena) as well as to study them together as a unified system. This ability derives from the property of entropy. Consider two independent systems: S1 and S2. The system S1 has n equally probable states, and the system S2 has m equally probable states. Then system S, combining the systems S1 and S2, has n·m equally probable states. The entropies (uncertainties) of those systems are equal correspondingly:  



Yet,  

 
. That is to say, the entropy (uncertainty) of the unified system is equal to the sum of entropies (uncertainties) of the original independent systems. Simply put, combining systems under investigation, adds to the uncertainty of our knowledge. This additivity is a fundamental property of entropy, derived from the property of logarithm, and it allows the researchers to construct adequate models of biological systems.  


Now we will briefly describe the information-theoretical measures of correlation (or influence) between random variables. Let X and Y be discrete random variables.  


The mutual information between the variables X and Y is:  


(3)I(X;Y) = H(X) + H(Y) - H(XY)  


where H(XY) is the entropy of the product of the random variables X and Y.  


Mutual information has the following properties:  


1.  


0 ≤ I(X,Y)  


2.  


I(X,Y) = 0 if and only if the random variables X and Y are independent (no correlation between the variables).  


3.  


I(X,Y) = I(Y,X)  


To estimate the influence and compare the influences of random variables, a more adequate measure is the normalized mutual information (NMI). Let X and Y be discrete random variables. The normalized mutual information (also termed “uncertainty coefficient”) is:  


(4)  


The normalized mutual information has the following properties:  


1.  


0 ≤ R(X;Y) ≤ 1.  


2.  


R(X;Y) if and only if the random variables X and Y are independent (no correlation between the variables).  


3.  


R(X;Y) = 1 if and only if there is a functional relation (correlation or influence) between X and Y.  


4.  


R(X1;Y) ≤ R(X1X2;Y) and R(X2;Y) ≤ R(X1X2;Y). That is to say, the combined influence of two random variables  

 
 and  

 
 on a random variable Y is greater or equal to the influence of any of the random variables  

 
 and  

 
 on Y.  


Let us again clarify the use of mutual information and normalized mutual information with an example. Consider two random variables: X and Y. Suppose, in a certain experiment, it was found that variable X assumed 10 values and variable Y took 10 corresponding values.  


X	0	1	0	1	1	0	0	0	0	1  


Y	2	0	1	1	2	0	1	2	0	0  


That is, variable X assumed 6 times value 0 and 4 times value 1. And variable Y assumed 4 times value 0, 3 times value 1 and 3 times value 2. The probabilities of the particular outcomes were: For variable X, the outcome probability for the value 0, P = 0.6 (6 out of 10), and for the value 1, P = 0.4 (4 out of 10). Similarly, for the variable Y, the outcome probability for 0, P = 0.4; for 1, P = 0.3; and for 2, P = 0.3. For the combined outcomes of X and Y (e.g. X = 0 while Y = 0, or X = 0 while Y = 1, etc.) the probabilities P are as follows:  


X × Y	(0,0)	(0,1)	(0,2)	(1,0)	(1,1)	(1,2)  


P	0.2	0.2	0.2	0.2	0.1	0.1  


Now, from the respective probabilities, we can calculate the entropies for the individual random variables X and Y, as well as for their product (X,Y), using the formula of entropy (Eq. (1)).  


The entropies are:  



  


Accordingly, the mutual information between the variables X and Y is calculated from the respective entropies according to Eq. (3): I(X,Y) = 0.971 + 1.571–2.522 = 0.02. And the normalized mutual information (or uncertainty coefficient) between these variables is calculated according to Eq. (4): R = 0.02/0.1571 = 0.013.  


The normalized mutual information (or uncertainty coefficient) is also routinely available in statistical packages or can be conveniently programmed and/or customized. For example, in the SPSS statistical package, the uncertainty coefficient is obtained through the procedure: SPSS → Analyze → Descriptive Statistics → Crosstabs → Statistics → Uncertainty Coefficient (Rovai et al., 2014).This concise mathematical apparatus has enabled diverse applications in the study of aging and aging-related diseases, as will be exemplified below.  


The measures of entropy and mutual information, defined above, serve for the description of the state of particular systems, at any particular point in time. Yet, information theory can also serve for the description, and even prediction, of the dynamic behavior of systems in time, using the “time series” methodology. We will briefly describe the use of information theory for the analysis of time series, as follows.  


Let  

 
 and  

 
 represent time series’ having discrete values.  


Let  

 
 be a time series  

 
 with a lag j.  


And let  

 
 be a time series  

 
 with a lag j.  


The auto-mutual information (AMI) of the time series  

 
 with a lag j equals:  


(5)  


The cross-mutual information (CMI) of the two time series’  

 
 and  


 with a lag j equals:  


(6)  


Thus auto-mutual information measures the (non-linear) correlation between earlier and later values of a particular time series. This enables the estimation and even prediction of a particular dynamic process, based on the measurements at several consecutive time points. On the other hand, cross-mutual information correlates between values of different time series’. This permits to establish relations between different dynamic processes, as well as create categories according to linkages of particular properties and features of interest in these processes. Simply put, when using auto-mutual information, we correlate the data sets from a particular time point onward as compared to a later time point onward. And when using cross-mutual information, we compare all the data points from a particular time series to all the data points occurring in another concomitant time series. Yet, the method of correlation using mutual information is similar to the use of regular mutual information or normalized mutual information to correlate between different data sets at some particular point in time.  


We believe it is more expedient to use normalized auto-mutual information and normalized cross-mutual information.  


The normalized auto-mutual information of the time series  

 
 with a lag j equals:  


(7)  


The normalized cross-mutual information of the two time series’  

 
 and  


 with a lag j equals:  


(8)  


The reason for this preference is that the normalized mutual information and the normalized Shannon entropy are dimensionless values, and therefore the use of such measures permits to compare the results from various model systems (that may have different dimensions and scales), and conveniently perform meta-analysis and interoperate. Hence the use of normalized mutual information and normalized Shannon entropy in research may be preferable over the use of regular mutual information and Shannon entropy, as well as their various modifications. The use of the various types of entropy and mutual information measurements in biomedical research will be exemplified in the following sections on particular aging-related diseases. Yet, before that, we will briefly describe the general utility of information theory methods for building diagnostic models.  


## 3. The utility of information theory for diagnostic modeling  


Any diagnostic system should include a procedure for the estimation of the correlation of the parameters that are used and the disease that is being diagnosed. It should also include the ranking of the parameters according to their importance for the diagnostic process. For aging-related diseases, it is especially important to diagnose the influence on the disease of both continuous parameters (or “analog” parameters that can take any value in a range) as well as discrete parameters (or “digital” parameters showing “presence” or “absence” or different “degrees of presence”). It is also very important to be able to estimate the combined influence of several parameters on the disease, as well as quantify (and thereby prioritize) the diagnostic value of the parameters. Currently, the only mathematically grounded approach fulfilling both requirements is the information-theoretical analysis. Hence, it appears highly desirable that information-theoretical analysis is employed in any diagnostic system for aging-related diseases.  


We will illustrate the above two theses. Earlier (Blokh et al., 2008), a diagnostic model for breast cancer detection employed at the same time continuous parameters (the values of a time series of the polarization measurements of a fluorescent probe) as well as discrete parameters (hormone receptors expressions as biomarkers of cancer). The continuous parameters were transformed into discrete parameters, and all the parameters were ranked according to their diagnostic value (as shown by the value of normalized mutual information). The diagnostic procedure was performed according to the rankings of the diagnostic values obtained. The “nearest neighbor” rule was utilized for diagnosis, where the distance between elements was the “weighted Hamming distance”. Other diagnostic rules could be constructed, such as the “decision tree” rule (Blokh et al., 2007). Contingently, such diagnostic rules could be based also on linear statistical correlations. Yet, the use of information-theoretical measures of correlation or relevance between the parameters and the patterns under consideration, such as normalized mutual information, as the input to build the diagnostic rules, may provide a more adequate diagnosis due to the ability to combine both continuous and discrete parameters, and the ability to weigh the diagnostic value of each parameter or their combinations.  


In another study (Blokh and Stambler, 2015b), there were estimated the influences on the heart disease both of individual parameters as well as of groups of parameters, using normalized mutual information. In this way, there were found the so-called “meta-markers” (or markers whose addition into the group strongly improves also the diagnostic value of the other markers in the group). There were also found the “general” or “combined markers” composed of several diagnostic parameters, which showed “cumulative” (“holistic” or “emerging”) effects, where the influence of such groups of parameters on the disease status was much greater than would be the influence of any such parameter individually or as a simple sum. For example, the findings from the sample used, showed almost no correlation of general cholesterol with heart disease (normalized mutual information C = 0.00564), while it was much stronger correlated with the disease when combined with age (C = 0.06582), and in the triple combination with sex, the correlation was even stronger (C = 0.15166). It must be noted, however, that with the addition of more parameters into the “combined markers”, the sample size necessary for their establishment may increase dramatically, up to becoming impractical. For example, a few hundred specimens are usually sufficient to create a “combined marker” from 3 diagnostic parameters. A combined marker of 4 parameters would require thousands of specimens. Yet, it may still be practical and useful to establish such combined markers (triple or quadruple), having the highest diagnostic capability, while discarding and thus saving on the less informative parameters. But, in fact, all and any number of parameters, from even a limited sample, can be brought together into a diagnostic rule or diagnostic model (for example using a “decision tree” or “nearest neighbor” diagnostic rule). Such a rule can be based on all the individual information-theoretical values (such as normalized mutual information) for all the parameters involved in relation to the disease, and can produce good diagnostic results (Blokh et al., 2007, 2008).  


Generally, the use of information-theoretical measures can provide the following capabilities for diagnostic modeling, in particular for aging-related diseases:  


1)  


Evaluation of the influence (or correlation) of diagnostic parameters, biomarkers and risk factors on the actual emergence of disease – establishing causal relations (such abilities are of critical importance for population health, see (Lim et al., 2012).  


2)  


Optimal discretization of diagnostic parameters – finding physiologically meaningful thresholds and balances (Nicolis and Prigogine, 1990).  


3)  


Evaluation of a joint influence of a group of parameters – crucial for multi-parametric biological systems (Lim et al., 2012).  


4)  


Partitioning of a group of parameters by the amount of information contained in these parameters and selection of a subgroup of parameters containing the greatest amount of information about all the parameters of the group under study – thus selecting the most meaningful and economical diagnostic parameters (Preckova et al., 2012; Molina-Pena and Alvarez, 2012).  


5)  


Evaluation of informational variability (heterogeneity or dissimilarity) of a group of parameters – a potential measure of system adaptation and homeostasis (Radtke et al., 2009; Lipsitz and Goldberger, 1992).  


6)  


Description of the dynamic behavior of the biological systems, comparison between the dynamic behaviors of different systems – thereby evaluating the dynamics of the disease progress and the success or failure of particular treatments – using the time series methodology (Hornero et al., 2009; Liu et al., 2014).  


The unique advantages of the information-theoretical analysis over any other type of diagnostic modeling methodologies are the following (though of course, the information-theoretical analysis does not exclude, but can be combined with other modeling methodologies):  


1)  


The ability to examine models containing both continuous and discrete parameters, thus allowing for good inter-operability between diverse biomedical models.  


2)  


The ability to examine the combined influence of several parameters, uniquely allowing to establish cumulative or holistic effects, both with reference to disease risk factors and treatments.  


3)  


The absence of any constraints on the distribution of parameters, their interrelations and presentations, providing the unique ability to establish non-linear correlations between parameters.  



These capabilities and advantages make the use of information-theoretical analysis highly desirable for the solution of biomedical data processing problems generally, and for the study of aging and aging-related diseases in particular. Some of the uses in the study of particular diseases, groups of diseases, and aging-related frailty, will be exemplified below.  


## 4. Neurodegenerative diseases  


The critical role of non-linearity of etiologic factors and their interactions, and the need to consider polygenic etiologies for diagnosis and therapy of neurodegenerative diseases, in particular Alzheimer’s disease (AD), have been recognized (Khachaturian, 2012). Currently, the information-theoretical approach provides the only theoretically grounded means to address these requirements (Hornero et al., 2009; Blokh and Stambler, 2015a). Indeed, some of the widest explorations of information-theoretical measures, such as mutual information and entropy, have been made for Alzheimer’s disease diagnosis.  


One of the most extensive uses of mutual information has been made for the evaluation of brain connectivity and its changes in neurodegenerative diseases, in particular the Alzheimer’s. Mutual information can serve as a good means to evaluate connectivity, as it allows to establish correlations between various brain regions by establishing the amount of information one region contains about the other. The estimation of brain “connectivity” (or “communication” or “synchronization” or “networking”) has been based on the mutual information values between various parameters, though the Electroencephalogram (EEG) and Magnetoencephalogram (MEG) have been the most “popular” due to the wider availability of data. In particular, cross mutual information served as a measure of brain connectivity, based on EEG and MEG measurements (Chan et al., 2013; Alonso et al., 2011).  


In the study of Alzheimer’s disease, the analysis of time series of EEG employed cross-mutual information (CMI) and auto-mutual information (AMI) (Jeonga et al., 2001; Liu et al., 2014; Morabito et al., 2015; Chan et al., 2013; Alonso et al., 2011). Auto-mutual information gives the estimate of the relation between preceding and subsequent values of a single time series (the values of a parameter measured longitudinally or at several time points). Thus the time series information-theoretical analysis may allow the researchers to forecast the clinical outcomes and the effectiveness of therapy in the future, based on earlier measurement time points. Cross-mutual information provides an estimate between values of different time series’. This allows the researchers to determine correlations between different dynamic processes and to establish categories for assigning subjects to risk groups for Alzheimer’s disease.  


Mutual information was also used as a measure of disturbance of cortical communication in the emergence of cognitive impairment in multiple sclerosis (MS). The cortical communication was quantified in the control subjects and patients with relapsing-remitting multiple sclerosis (RRMS) on the basis of mean coherence in the δ, θ, α, β and γ bands and using mutual information computed between pairs of bipolar EEG signals recorded during resting condition. The coherence indices revealed no difference. Yet, the inter-hemispheric and right hemisphere mutual information was shown to be significantly lower in patients with multiple sclerosis than in controls. Moreover, inter-hemispheric mutual information decreased significantly with illness duration and right mutual information was able to differentiate cognitively deficient and non-deficient patients (Lenne et al., 2013).  


The main focus has been on EEG, as measured from particular areas of the brain, as most readily available information in the clinic. Yet, also networks of gene expression have been intensively investigated using mutual information, mainly for Alzheimer’s disease, but also other dementias and neurodegenerative diseases. For example, an analysis of network based co-expression modules was performed for Alzheimer’s disease, utilizing mutual information. The authors used the hippocampal gene expression data in Alzheimer’s disease patients. They compared between two measures of similarity: the information-theoretical mutual information and the statistical Pearson correlation coefficient, when determining gene coexpression networks. The authors emphasized that the co-expression networks based on mutual information are more biologically meaningful and revealing than those based on Pearson correlation coefficient due to the mutual information’s ability to establish non-linear relationships (Dua et al., 2013). In addition, mutual information was used to evaluate gene expressions from PBMC (Peripheral Blood Mononuclear Cells) as biomarkers for Alzheimer’s disease (Hsu et al., 2013). Further Gene-Gene Interactions were evaluated by mutual information between them, as applicable to Alzheimer’s disease (Sucheston et al., 2010).  


While mutual information has been mainly serving to evaluate networks connectivity, the main use of various entropy measurements has been for the estimation of complexity or variability of brain activity. Various parameters have been explored, mainly EEG but also MEG and other parameters. The utility of this measure was demonstrated in an analysis of Alzheimer’s disease and its distinction from mild cognitive impairment (MCI) which often aggravates toward Alzheimer’s disease, as opposed to healthy subjects. The MEG rhythms were used to characterize AD and MCI. Different kinds of entropy, such as Shannon entropy, Tsallis entropy and Rényi entropy, a measure of disequilibrium determined from the Euclidean distance, and different measures of statistical complexity derived from Lopez Ruiz-Mancini-Calbet complexity, were used to estimate the irregularity and statistical complexity of MEG activity. The information-theoretical measures revealed significant differences between the groups. The degree of irregularity was significantly decreased in the MEG activity of Alzheimer’s disease patients. Furthermore, the study showed that MCI patients are characterized by intermediate levels of irregularity and complexity, between normal aging and Alzheimer’s disease (Bruña et al., 2012; Poza et al., 2007). An additional study from that group analyzed MEG background activity in Alzheimer’s disease patients utilizing auto-mutual information. Applied to time series, auto-mutual information helps to determine the predictability of future points from past points in the time series. The authors showed that, in absolute terms, the averaged rates of auto-mutual information decrease were lower in Alzheimer’s disease patients than in controls in all the channels analyzed (Gómez et al., 2006).  


A further series of studies analyzed the complexity of EEG signals in Alzheimer’s disease and other forms of dementia, utilizing various entropy measurements, such as Shannon entropy, Approximate entropy (ApEn), Tsallis entropy, Renyi entropy, Sample entropy (SampEn), spectral entropy, and other modifications. Generally, these measures proved a good ability to differentiate Alzheimer’s disease by a loss of the signal complexity (Abásolo et al., 2007; Garn et al., 2015; Staudinger and Polikar, 2011; and others). Utilizing the information-theoretical measures of complexity (Shannon/Tsallis entropy) it became possible to investigate not only the correlation of single quantitative electro-encephalographic (QEEG) markers with Alzheimer’s disease, but also to determine which combination of markers correlates best with the disease severity as estimated by the Mini Mental State Examination (Garn et al., 2015). Further, the information-theoretical approach was used to measure structural complexity in MRI brain images. This enabled to reveal cortical thinning, which is considered to be a sensitive early biomarker for neurodegenerative diseases (Young and Schuff, 2008).  


Other diagnostic parameters for Alzheimer’s disease and other forms of dementia were explored using entropic complexity measurements. For example, respiratory dysrhythmia was estimated using entropy measures in dementia with Lewy bodies (DLB), representing the second most frequent type of dementia after Alzheimer’s disease. Changes of the respiratory rhythm, that may be due to impairment of the brainstem function in DLB patients, were examined by the rhythm variability based on entropy measurements. The authors found that the levels of coefficient of variation (CV) and entropy were significantly larger in DLB patients, compared to Alzheimer’s patients and patients with no signs of dementia. There were found no significant differences between Alzheimer’s patients and subjects without dementia (Hibi et al., 2013). Another study evaluated MRI signal complexity (and thereby the structural complexity of the brain), utilizing measurements of sample entropy (SampEn) and regularity dimension model. In that study, Alzheimer’s patients were characterized by a significantly higher global complexity of the cortical structure. The rise of sample entropy and the regularity dimension were also associated with aging, which was interpreted as indicative of aging-related aggravation of cortical structural irregularity (Chen and Pham, 2013). In the studies cited above, notice both the findings of increased irregularity (complexity or variability) as well as increased regularity, in Alzheimer’s disease and other dementias, as determined by the entropy measurements, depending on the physiological parameters and systems measured.  


Even though Alzheimer’s disease and other types of dementia have been the main focus of research, other neurodegenerative diseases have been also studied by information-theoretical methods. The “second runner-up” has been Parkinson’s disease (PD) and PD-related disorders, where both correlation of the disease with risk factors, and the functional complexity changes during the disease were evaluated by information-theoretical measures. In Parkinson’s disease, approximate entropy (ApEn) was used to estimate pathological changes. Highly periodic (predictable/low entropy) behavior was associated with Parkinsonian tremors (Goldberger, 1997). In other neurological conditions, however, an opposite pattern of entropy changes was observed. Thus, in Cushing’s disease patients, the cortisol fluctuations appeared to exhibit higher approximate entropy values as compared to healthy subjects. These apparent discrepancies led to a controversy whether decreasing entropy levels are necessarily indicative of aging and pathology (especially neurodegenerative pathology), whether diminishing levels of complexity are necessarily associated with aging and disease (or rather the opposite in particular cases), and whether entropy changes alone necessarily reflect changes in complexity (or rather should be considered alongside other changes, such as the presence of long-time correlations) (Goldberger et al., 2002; Vaillancourt and Newell, 2002). Yet, information theory provided the common conceptual, terminological and computational basis for these debates.  


Regarding Parkinson’s disease, as this condition is generally characterized by changes in the variability of oscillatory activities, information-theoretical measures of entropy and time-series analysis appear to be ideally suited to study such changes. For example, nonlinear dynamic analysis of oscillatory repetitive movements, using information-theoretical measures of auto-mutual information, was conducted for Parkinson's disease as compared to essential tremor. Generally, the movement patterns were found to be more predictable in Parkinson’s disease and essential tremor patients (even at early stages of the disease) as compared to controls (Costa et al., 2010). Another study analyzed deficiency in dual task performance as possibly due to impairment of dopamine-modulated connectivity. The study measured EEG in Parkinson’s disease patients, either on or off l-dopa therapy, and assessed their unimanual and simultaneous tracking tasks. Mutual information was measured between different EEG channel pairs. Compared to controls, the Parkinson’s patients untreated by l-dopa demonstrated higher fronto-central and lower occipital synchronization within theta and alpha bands, and higher wide-spread synchronization within beta-band, as shown by the mutual information values. L-dopa treatment was able to partly normalize the synchronization values in theta and beta bands, but was relatively ineffective for the synchronization in alpha band. Thus information-theoretical measures indicated the ability not only for diagnosis but also for the evaluation of therapy efficacy (Palmer et al., 2010).  


The determinations of connectivity, degree of synchronicity and irregularity in Parkinson’s disease, using information-theoretical measures, could have profound implications for therapy, not just pharmacological, but especially electromagnetic stimulation and modulation therapy, such as deep brain stimulation (DBS). The temporal pattern of stimulation, as analyzed by information theory, may be determinative for the therapeutic effects of DBS in Parkinson’s disease, multiple sclerosis and essential tremors. As studies showed, high stimulation frequency alone is not enough to optimally suppress the symptoms. Rather, by adjusting the temporal pattern of stimulation, it may be possible to reduce the tremors and minimize side effects, while operating at lower, less disturbing frequencies. For example, one study selected high and low entropy patterns that could suppress tremors. It also indicated the low clinical efficacy of stimulation patterns with pauses (Hess et al., 2013). In another study, entropy measurements helped to reveal brain stimulation features that may diminish tremor suppression. The patterns that could reduce the therapy effectiveness included pauses, bursts, and specific irregularities. Different regularity patterns were assessed using entropy measurements, including irregular patterns with large entropies, periodic patterns with low entropies, including interruptions, and regular stimulation. A correlation was found between the average firing pattern entropy and the efficacy of deep brain stimulation in ameliorating the motor symptoms of Parkinson’s disease. These findings indicated that entropy could be a useful measurement of temporal irregularity of stimulation, which does not require normal distribution of parameters (Birdno et al., 2012).  


An additional use of information theory has been in the study of motor function, in particular studying the variability of gait and body balance, which may have implications for the assessment of motor neuron diseases and susceptibility to falls. One study analyzed the stride interval of human gait fluctuations, as reflecting the ability of the locomotor system to maintain rhythmic activity. Such measurements were proposed as potential non-invasive indicators of motor neurological dysfunction in aging and neurodegenerative disease. The authors used threshold-dependent symbolic entropy of symbolic nonlinear time series of stride intervals as the measure of gait complexity. Significant differences in complexity were indicated by the symbolic entropy between neurodegenerative disease patients and normal individuals, within a defined range of thresholds (Aziz and Arif, 2006). In another representative study, the entropy of human standing balance was estimated according to data on the Center of Pressure (COP). The sample entropy (SampEn) was calculated for the medio-lateral as well as anterior-posterior center of pressure. Higher entropy was associated with a more automatic and a less constrained mode of balance control. Thus, the authors asserted that a higher entropy indicates a more efficient and adjustable balancing ability. Yet the authors strongly emphasized the diversity of possible interpretations of entropy data, the need to determine the cases and circumstances where high entropy can be interpreted as a sign of health or a sign of disease (Borg and Laxåback, 2010).  


The question of interpretation of entropy changes in neurodegenerative diseases seems critical. An excellent illustration is provided in a study of neural and behavioral activity in Huntington's disease, utilizing entropy measurements. The study examined the R6/2 transgenic mice, as a model of Huntington's disease, as compared to wild type controls. In this disease condition, the abnormal firing patterns of striatal neurons are associated with diminished flexibility of the motor system. In model diseased and control (wild type) mice, the unpredictability of brain activity was determined by measuring approximate entropy (ApEn) for striatal local field potentials (LFPs), while the unpredictability of behavior was evaluated by measuring the Shannon entropy for the probability to choose a particular direction in the maze. The authors found that the diseased model mice showed more predictable behavior, while at the same time exhibiting more unpredictable neurological activity, as indicated by greater ApEn values. Generally, the unpredictability of behavior had a negative correlation with the entropy values for the LFPs. The findings suggested that Huntington’s disease manifests in a more fixed, rigid behavior, associated with or due to more unpredictable, erratic brain activity. According to the authors, these results support the hypothesis of so-called “entropy conservation” according to which unpredictable behavior is coupled with more predictable brain activity, suggesting it as a fundamental and conserved phenomenon (Hong et al., 2012). The “entropy conservation” concept could also imply that an entropy decrease in some subsystem comes at the expense of entropy increase in another subsystem of the organism. Thus, it does not appear possible to speak about “entropy increases” or “decreases” with aging and neurodegenerative diseases generally, but it seems always necessary to delineate the system or an interrelation of systems and parameters that are being examined. When considered in such a precise and guarded manner, the information-theoretical measures of entropy can provide important diagnostic and explanatory capabilities.  


## 5. Cancer  


Normalized mutual information was used as the measure of correlation (influence) in the study of cancer. Specifically it was used for the analysis of correlation of various cell parameters, such as Michaelis-Menten constants, intracellular fluorescence polarization and cell surface receptors expressions, and their combinations, with breast cancer (Blokh et al., 2007, 2008, 2009; Blokh, 2013). The method developed in (Blokh et al., 2007) is presented in the monograph (Gutierrez Diez et al., 2012). The advantage of normalized mutual information, as compared to mutual information, is that normalized mutual information, due to its non-dimensionality, allows to compare the results of several studies, and to conduct meta-analysis. Normalized mutual information appears to serve a function similar to the function of the correlation coefficient, namely to establish correlations between parameters, ranging from the lowest correlation value 0 to the highest value 1. Yet, the normalized mutual information allows the estimation of non-linear correlations between the parameters, which cannot be in principle accomplished by the use of the correlation coefficient. In addition, the use of normalized mutual information permits to estimate the combined influence of a group of parameters on the disease or on some specific parameter of interest. Thus, it allows the discovery of general or combined markers and meta-markers (such as the patients’ age) that improve the diagnostic value of other markers of aging-related diseases, including cancer.  


The studies cited (Blokh et al., 2007, 2008, 2009; Blokh, 2013) focused on cancer diagnosis “proper”, without a specific focus on the age-related nature of cancer. Yet, in fact, the distinctions found in comparing healthy subjects and cancer patients, were exactly the same as the distinctions between younger and older subjects. The studies in question mainly analyzed measurements of fluorescence polarization of fluorescein from immune blood cells (mainly peripheral blood mononuclear cells – PBMC). It was determined that cells of cancer patients are characterized by higher values of the fluorescence polarization, which is indicative of a restriction of probe mobility within the intracellular environment (rigidity of the environment). The studies also indicated that the variability of the parameters, as shown by their normalized Shannon entropy values, diminished in cancer patients as compared to healthy individuals (lower entropy values indicate a lower variability). These were exactly the changes characteristic of aging, showing greater rigidity, loss of mobility and variability. Other types of measurements in these studies were the Michaelis-Menten constants of enzymatic hydrolysis of fluorescein-diacetate within the PBMC. Here too cells from cancer patients were characterized by slower reaction rates and a narrower range of change. Thus, information-theoretical analysis could be applied for the study of cellular, as well as systemic markers of cancer, as a particular form of aging-related disease, as well as showing changes characteristic of aging generally.  


Methods of information theory, utilizing measures of Shannon entropy and mutual information, have been increasingly employed in the genomic, proteomic and transcriptomic analysis for cancer detection. For example, these methods permitted to quantitatively estimate the deviation of transcriptional profiles of cancer cells as compared to normal cells. That study, based on melanoma and prostate cancer microarray databases, employed the normalized Shannon entropy (NSE) and the Jensen-Shannon divergence to establish the transcriptional changes and biomarkers for cancer progression (Berretta and Moscato, 2010). The correlation between personal genome and cancer disease by means of mutual information was established in a series of other studies (Na et al., 2015; Melamed et al., 2015; Chanda et al., 2009). Mutual information was also used to discover and characterize gene-gene and gene-environment interactions (correlations) in bladder cancer (Fan et al., 2011). Further target networks of genetic cancer biomarkers were proposed, based on mutual information, suggesting a framework for synergistic therapy that would influence several markers connected in the network as established by the mutual information links (Hsu et al., 2012).  


While mutual information may be most helpful to establish multiple correlations between biological parameters, in particular to estimate the network connections in biological systems, further emerging research is beginning to focus on the Shannon entropy as a measure of deregulation and variation in biological systems, in particular in the “omics” studies. Thus, Shannon entropy was utilized in microRNA analysis of prostate cancer. The entropy measurements helped to detect miRNA-mediated dysregulation of functionally related proteins. Based on experimentally validated miRNA-target interactions, functionally associated proteins and expression data, that approach helped to identify miRNA-affected protein complexes in carcinogenesis, and pinpointed genes that are dysregulated in the process (Alshalalfa et al., 2013). Additionally, Shannon entropy was used to assess genome-wide variation in DNA methylation patterns to distinguish between normal and cancer epigenomes (Xie et al., 2011).  


Yet, it may be noted that, in most of these studies, the aging-related nature of cancer has not been strongly emphasized, cancer has been perceived as a sort of “timeless” disease, even though the biomarkers of cancer in young age and in old age may be dramatically different (Morrison et al., 2012). Hence more studies are needed to emphasize the role of the “age” factor in assessing biomarkers of cancer using information theory. Furthermore, many more studies utilizing information-theoretical measures will be needed to elucidate the relation of the more general and preclinical biomarkers of aging and the more specific and clinical biomarkers of cancer.  


## 6. Diabetes  


The relation between aging and disease, utilizing information-theoretical measures, can be promising for diagnosis and therapy. Thus, it is generally appreciated that for diagnostic parameters relevant to type 2 diabetes, a “healthy” aged person would be very similar to a younger person who is considered “diseased”, with reference to clinical, functional, cellular and metabolic parameters (Chau and Edelman, 2001; Cronk, 2013; Gunasekaran and Gannon, 2011). In a study utilizing the normalized Shannon entropy to estimate heterogeneity (or variability) levels in healthy subjects as compared to type 2 diabetes patients, using common diagnostic parameters, such as plasma glucose concentration, blood pressure, serum insulin, etc., it was found that aging and diabetes indeed show exactly the same patterns with reference to the parameters under consideration, in the sample under consideration (Blokh and Stambler, 2014, 2015a). Namely, both “healthy” aging subjects and young “diseased” subjects showed diminished values of normalized Shannon entropy, indicative of diminished variability and adaptability. In aged diseased subjects the variability levels were low as well. These findings indicate a formal analogy between aging and diabetes disease, as established by means of information theory analysis.  


The very few other studies that utilized information-theoretical measures for diabetes research, reached similar conclusions, namely pointed out a decrease in variability/complexity of diagnostic parameters, as shown by their decreasing entropy values in diabetes (both for type 2 and type 1 diabetes). The information-theoretical correlation of heart rate variability with diabetes, was a special focus of study. Thus it was found that heart rate variability, as determined by the Shannon entropy, is reduced in type 2 diabetes patients. This suggested impaired autonomous cardiac regulation, leading to enhanced risk of cardiovascular pathology (Tarvainen et al., 2013). The reduction of complexity or variability was there found not only using the Shannon entropy, but also using other entropy measures, such as sample entropy (SampEn), multiscale entropy (MSE), and multiscale Renyi entropy (Tarvainen et al., 2013). Similar conclusions, regarding the reduction of complexity/variability as shown by decreasing diagnostic parameters’ entropy, were also established for type 1 diabetes. Thus, short-term heart rate complexity was found to be diminished in type 1 diabetes patients (Javorka et al., 2008). The study measured the length of inter-beat (R-R) interval using a telemetric ECG system. To estimate heart rate variability, in addition to the Shannon entropy, there were also used multiscale entropy (MSE), compression entropy, Renyi entropy, normalized complexity index (NCI), and pattern classification (Javorka et al., 2008).  


Still, the factor of age has not figured prominently in those studies. Nonetheless, the unique capability of information-theoretical measures, such as the Shannon entropy, to establish the degree of interrelation between different organic systems, disease systems or diagnostic systems, and its general ability to quantitatively estimate the level of the organism’s complexity, variability and deregulation, so crucial in the processes of aging, have been demonstrated. These capabilities will be further elaborated in the subsequent section on homeostasis, aging and longevity.  


## 7. Heart disease  


There were several attempts to apply information theory for diagnosing heart disease already in the 1950s and 1960s (Ledley and Lusted, 1959; Warner et al., 1961). And the efforts continued in the 1970s and 1980s (Hashida et al., 1978; Ulm et al., 1981; Diamond et al., 1981; Eeckhoudt et al., 1985) and intensified closer to our time. Among the information-theoretical measures commonly explored in heart disease studies, the measures of information entropy and mutual information occupy somewhat distinct research niches. The entropic measures commonly help to comprehend the “inner state” of the system, establishing its measure of complexity, variability or adaptability. In contrast, the measures of mutual information can be most useful and explanatory for estimating the (non-linear) correlations between diagnostic parameters and their combinations, among themselves or with the disease status, thus enhancing diagnostic capabilities. Of course, this distinction is mainly for illustrative purposes, to help clarify the various uses of information theory for the study of aging-related diseases, and heart disease in particular. In practice, the distinction is often blurred, since entropy measures often also serve for diagnosis, while mutual information measures can also help evaluate the inner coherence of a particular system.  


Thus mutual information has been extensively researched for diagnosing heart disease, in particular for selecting the most informative diagnostic parameters or features. For example, utilizing normalized mutual information, it was shown that age is a powerful “meta-marker” of heart disease, whose addition to the panel of diagnostic parameters can significantly increase the informative or diagnostic capacity of those parameters (Blokh and Stambler, 2015b). One of the most common diagnostic parameters has been the instantaneous heart rate, measuring the R wave-to-R wave (RR) interval on the Electrocardiogram (ECG) and multiplying/dividing to obtain heart rate in heartbeats per minute. Thus mutual information was used to select effective heart rate variability (HRV) features that could help recognize congestive heart failure (Yu and Lee, 2012). The use of mutual information in the diagnostic analysis of heart rate variability characteristically indicated a diminished dynamic range of change due to aging, and a reduction in HRV (Ding et al., 2007). More generally, the mutual information for heart rate intervals revealed different patterns in different times of day and in different cohorts, recommending this measure as a sensitive and versatile indicator of diverse cardiovascular conditions (Yang et al., 2008). Yet in another study, utilizing mutual information for the analysis of dynamic ECG changes to diagnose ischemic heart disease, it was found that fluctuations of ECG potentials were significantly less predictable in ischemic patients as compared to non-ischemic subjects (Antanavicius et al., 2008).  


On the other hand, entropy measures, even though they too serve for diagnostic purposes, permit the biomedical researchers to create a convenient palpable perception of a system under consideration, in terms of the system complexity, variability or adaptability. Here too, the entropic measurements of heart rate variability, as calculated from ECG, have been the main focus of study, due to the wide availability of such data. Thus, Goldberger’s group extensively analyzed ECG variability or chaos levels, as shown by entropy levels. In heart disease, the patients generally showed lower values of entropy or heterogeneity. The authors further generalized this pattern for aging-related processes (Lipsitz and Goldberger, 1992; Goldberger et al., 2002). Our study verified this phenomenon on a different set of parameters (including blood pressure, cholesterol, and others), showing that for those parameters as well heart disease and aging are characterized by decreased variability of the parameters, as shown by normalized Shannon entropy (Blokh and Stambler, 2014).  


The variability (associated with complexity) of further biochemical and physiological parameters was estimated by information-theoretical measurements (in particular various types of information entropy measurements) as potential indicators for heart disease. Thus information theory analysis was applied to a single cardiac troponin T (cTnT) used with the character of chest pain, ECG and serial ECG changes in the evaluation of acute myocardial infarction (AMI). That study analyzed the Kullback entropy (or “effective information”) of these parameters, as determined by subtracting the data entropy from the maximum entropy of the data set in which the information has been destroyed. The authors conclude that information theory provides a strong framework and methodology for determining the decision value for cTnT which minimizes misclassification errors (Bernstein et al., 1999). Furthermore, complex (nonlinear) fluctuations of hemodynamic variables (including systemic blood pressure parameters) during cardiovascular surgery were analyzed for risk assessment. The complexity index was calculated using the multiscale entropy (MSE), which quantifies the information content of the signal over a range of scales. For these parameters too, it was concluded that the complexity of blood pressure signals reflects the degree of robustness/resilience of the underlying control mechanisms, and it decreases with aging and pathology (Subramaniam et al., 2014).  


Yet by far the most popular parameter for complexity analysis in heart disease has been the heart rate, especially as determined from ECG measurements, mainly thanks to the convenience and accessibility of the data. A variety of entropic measures was employed, such as Renyi entropy (Cornforth et al., 2014), and other non-linear, in particular entropic measures, including compression entropy, detrended fluctuation analysis, traditional and segmented Poincaré plot analysis, irreversibility analysis, symbolic dynamics, correlation and mutual information analysis (Voss et al., 2015). The conclusions from such complexity analyses are uniform for the majority of cases, namely, it is commonly posited that the high heart rate variability, as reflected by increased entropy values (such as Shannon entropy, but also various other types of entropy measurements), is indicative of cardiovascular health. In contrast, diminished complexity or variability is associated with diminished adaptive response and heart disease. Such conclusions on the association of diminished heart rate variability (complexity) with heart disease were reached by a large number of authors, regarding a variety of heart conditions, such as ischemic heart disease, including coronary artery disease (CAD) and acute myocardial infarction (AMI), and other conditions (e.g. Perkiömäki et al., 2005; Chaves et al., 2008; Neves et al., 2012, and others). Of special interest is the use of information-theoretical (entropy) analysis of heart rate variability for the detection of an irregular pulse in patients with atrial fibrillation (Barbaro et al., 2001; McManus et al., 2013). Notably, in these studies, it was often found that the Shannon entropy values were significantly higher when the subjects were in atrial fibrillation as compared to when they were in normal sinus rhythm (McManus et al., 2013). These findings seem to be at odds with the common “high complexity/variability/entropy means health” interpretation. Yet, this discrepancy emphasizes the need to avoid generalizations and intuitive statements, such as “complexity means health” or the opposite intuitive perception that “chaos (entropy) means disorder” (in the medical sense of disorder). The semantics and intuitions often obscure the actual measurable phenomena. Rather it is always necessary to define the parameters whose entropy values are estimated, the precise kinds of information-theoretical (entropy) measures that are being used (e.g. Shannon entropy, normalized Shannon entropy, Renyi entropy, sample entropy, Kulback entropy, approximate entropy, etc.), as well as the precise medical conditions whose diagnosis is desired using the information-theoretical measures.  


Yet, with proper employment, information-theoretical measures have proven their diagnostic worth and potential, especially for heart disease diagnosis, and their use is becoming increasingly popular. The application of information-theoretical (entropy) analysis of heart rate variability is even beginning to make its way into mobile health applications. For example, applications, utilizing Shannon entropy and Sample entropy to monitor heart rate variability, are beginning to be developed utilizing iPhone 4S cameras for continuous monitoring (McManus et al., 2013). Still, the wide clinical application of such information-theoretical measures is yet to be hoped for. Nonetheless, the major practical uses of information theory for cardiology have been indicated. The most common uses include: (1) Establishing the measure of variability or regulation within a system of interest, using entropy measurements; (2) Establishing the (non-linear) correlation between diagnostic or therapeutic parameters of interest. Both these capabilities were most actively explored in heart disease studies, but are generally applicable for other aging-related diseases and for the aging process generally.  


## 8. Homeostasis, aging and longevity  


As the above examples show, information-theoretical analysis can be applied to a variety of aging-related diseases. But it could be even more generally applied to the aging process itself underlying those diseases, as well as to testing potential anti-aging interventions. As succinctly pointed out by Lipsitz and Goldberger: “If these new dynamic measures of physiologic complexity are useful in quantitating the effects of normal aging, various interventions may be tested for their efficacy in preventing disease or modifying its progression” (Lipsitz and Goldberger, 1992). The importance of “quantitating the effects of normal aging” as juxtaposed to “abnormal”, “pathological”, “accelerated” or “premature” aging cannot be overestimated. It is critically important to be able to diagnose “early aging”, that is, to identify subjects in whom “biological age” markedly exceeds the “chronological age”. Thanks to such “early diagnosis of aging”, as a pre-clinical or concomitant condition for a variety of aging-related diseases, it may be possible to facilitate the solution of the problems of early diagnosis of those aging-derived diseases. In other words, it may be stated that pre-clinical diagnosis of aging-related diseases (such as neurodegenerative diseases, type 2 diabetes, cancer and heart disease) naturally belongs in the field of aging research, as aging can be seen as a pre-symptomatic, pre-clinical root determinant of a variety of aging-related diseases (Rae et al., 2010; Jin et al., 2015).  


Of special importance, the quantitative diagnosis of the aging process may facilitate the early diagnosis of cancer with a prolonged preclinical period. This may considerably improve the efficacy of treatment for oncological diseases. There have been debates regarding the usefulness or lack thereof of mammography for subjects aged 40–49, that is regarding the possibility of preclinical diagnosis (Jonsson et al., 2003; Joe and Sickles, 2014). It may be difficult to solve this problem in the framework of pure oncology, disregarding the factors of age or aging. But it may be possible in the framework of aging research, for which information-theoretical analysis can be meaningfully applied. The same may be said for heart disease, the main aging-associated global cause of death, yearly claiming about 15.6 million fatalities, or approximately 30% of the total 52.8 million deaths worldwide, mainly as a result of ischemic heart disease, closely followed by ischemic and hemorrhagic stroke (Lozano et al., 2012). Yet, it is also acknowledged that cardiovascular diseases, and ischemic heart disease especially, can be highly manageable by therapeutic and lifestyle interventions, capable of drastically improving individual health and longevity (Meadows et al., 2007). Hence it is of primary importance to be able to provide an early assessment of the entire array of risk factors as well as of the effects of therapeutic interventions on the risk factors, either individually or in combinations, including both biological and chronological age (Blokh and Stambler, 2015b). Here, promising results have been already obtained utilizing information theory, in particular with the analysis of heart rate variability and additional parameters. Also for neurodegenerative diseases, in particular Alzheimer’s disease, the vast plasticity of the aging brain and the feasibility of positive therapeutic interventions, or even cures, have been recognized. Yet, it has also been recognized that, in order to accomplish such interventions, the earliest possible detection and the consideration of polygenic etiologies will be necessary (Khachaturian, 2012; Reiman et al., 2011). Here too information-theoretical statistics, capable of utilizing time series methods for prediction from an earlier, preclinical age, and employing mutual information measures to establish non-linear diagnostic correlations of multiple disease determinants, including age, can be indispensable. Also, for type 2 diabetes, “diagnosis of aging” can be very helpful for early diagnosis of diabetes, as the diagnostic parameters relevant to diabetes, as well as the underlying biological mechanisms, have a great similarity with “normal” aging (Chau and Edelman, 2001; Blokh and Stambler, 2014; Gunasekaran and Gannon, 2011). Here, information theory can help establish the formal analogies as well as distinctions between these processes.  


Conversely, the ability to reliably quantitatively diagnose “delayed aging” may pinpoint critical factors facilitating healthy and productive longevity. Information theory may provide powerful methodological tools for the solution of this problem. First of all, it may allow a more reliable estimation of biological and physiological correlates (biomarkers) of age, due to its ability to estimate non-linear correlations between parameters, utilizing mutual information measures. The a priori reliance on linear statistical correlations when trying to determine such biomarkers has been failing to produce practically applicable results (Butler et al., 2004). Information-theoretical measures may provide new means to intensify and facilitate this search. The preclinical diagnosis requires the simultaneous analysis of a large number of parameters of various kinds, including continuous parameters, with both Gaussian and non-Gaussian distribution, as well as discrete and ranked parameters. Presently, the only theoretically grounded method for the simultaneous analysis of multiple parameters of different kinds is information theory.  


Secondly, information-theoretical entropy measurement may provide formal mathematical criteria to define the degree of deterioration in aging and correspondingly estimate the efficacy of anti-aging interventions according to their quantified ability to ameliorate this deterioration. Thus it may offer a profound theoretical insight into the nature of the aging process. Often, the distinctions made between aging and aging-related diseases, or between “healthy” or “pathological” aging, are purely semantic and “socially constructed”, without much or any evidential and formal measurable criteria for the distinctions. Yet, such formal measures and criteria are critically needed to develop certifiable, evidence-based diagnosis and therapy for aging-related ill health. Information theory may point a direction toward establishing such measures and criteria, by formal, theoretically grounded estimates of the system stability, robustness or homeostasis. These concepts are intuitively realized as determinative for the course and outcome of aging, yet still lack commonly acknowledged formal, mathematical definitions. The definition of homeostasis, using information-theoretical measures, is yet a task for the future. Yet, some tentative directions may be outlined, as follows.  


Let a system S be described by parameters P1, P2,…, Pn. We will define the “information metabolism” of system S as the exchange of information between the parameters P1, P2,…, Pn (on the model of “energy metabolism” and “material metabolism” or exchange). This definition of metabolism is in the spirit of Walter Cannon’s original conception of homeostasis as due to a constant exchange of energy and materials of the organism with the environment, whereby “the internal, proximate environment of the cells is made favorable by keeping the fluids on the move and constantly fresh and uniform” (Cannon, 1932). The material and energy exchange, and the uniformity of the internal environment, can be made perceptible by information exchange between the various parameters and components of the organism. Or more precisely, let SPi, where 1 ≤ i ≤ n, be the amount of information contained in parameter Pi about all the parameters P1, P2,…, Pn. Then the information metabolism of system S will be defined as the vector (SP1, SP2,…, SPn). The system S will be defined as regulated (information-regulated) if, among the parameters P1, P2,…, Pn, there is one or several parameters that contain “significantly” more information about all the parameters P1, P2,…, Pn, as compared to the information contained in the rest of the parameters. Or more precisely, among the coordinates of the vector (SP1, SP2,…, SPn) there is one or several coordinates, which significantly exceed the other coordinates of the vector. Intuitively, this concept of information metabolism implies enhanced flow of information in the system. Also intuitively, this concept of information regulation may be grasped as positing a parameter or component of the system that dominates the system’s information content flow, one parameter “to rule them all”, or a group of such parameters “to rule the rest.”  


An example is shown in an earlier study (Blokh and Stambler, 2015a). The Pima Indians Diabetes Database of the Johns Hopkins University was analyzed for the association of diagnostic parameters with type 2 diabetes in women. The data set included 9 parameters: P1—Number of times pregnant; P2—Plasma glucose concentration at 2 h in an oral glucose tolerance test; P3—Diastolic blood pressure (mm Hg); P4—Triceps skin fold thickness (mm); P5—2-hour serum insulin (mu U/ml); P6—Body mass index (weight in kg/(height in m)2); P7—Diabetes pedigree function; P8—Age (years); P9—Presence of diabetes. This system of parameters serves as the “organism” of the sample of choice. Though any other “organism”, comprising other parameters, can be considered in the same way. We cluster the 9 parameters according to sums of normalized mutual information values (uncertainty coefficients) ranks. Here the mutual information values are established between each and every parameter (including the diagnostic parameters and the presence of disease itself) and each and every other parameter. The highest ranking parameters clusters contain the largest amount of information. The results are shown in Table 1. Here, the column “Sum of ranks” in fact represents the vector of information metabolism. According to the results, the system under consideration is regulated, insofar as there are two parameters, P2 − Plasma Glucose and P9-Diabetes, that contain “significantly” more information about the other parameters as compared to the other parameters. This implies that if we wish to change (or normalize) such parameters as P5-Serum Insulin, P6-Body Mass Index, P3-Diastolic Blood Pressure, then we need first of all to manipulate the “ruling” parameter—P2-Plasma Glucose. This also implies, perhaps tautologically, that the parameter P9, the presence of the diabetes disease itself, contains in itself all the diagnostic aspects, hence if a person were “cured” − all the rest of the parameters would significantly change.  


Table 1. Clustering of 9 parameters according to sums of normalized mutual information values (uncertainty coefficients) ranks.  


No	Clusters	Parameter name	Sum of ranks  


1	Cluster 1	P2—Plasma Glucose	61  


2		P9—Diabetes	60  


3	Cluster 2	P8—Age (years)	53  


4		P5—Serum Insulin	51  


5		P6—Body Mass Index	49  


6	Cluster 3	P4—Triceps Fold Thickness	38  


7		P3—Diastolic Blood Pressure	37  


8		P1—Number Times Pregnant	36  


9	Cluster 4	P7—Diabetes Pedigree	20  


Note: Here the mutual information values are established between each and every parameter (including the diagnostic parameters and the presence of disease itself) and each and every other parameter. The highest ranking parameters clusters contain the largest amount of information.  



Inseparably linked with the concept of metabolism is the concept of system homeostasis or stability, understood either as preserving the constancy of some attributes or continued efficient function. Often, the concepts of stability and homeostasis have been used interchangeably, or tautologically as “stable homeostasis.” There have been several approaches to mathematically formalize the concept of “stable homeostasis” and its impairment, in particular in aging. The mathematical apparatus commonly involves differential equations and Lyapunov’s stability theory (Jones, 1973; Hershey and Lee, 1994); reliability theory (Gavrilov and Gavrilova, 2001); nonlinear dynamics, in particular using heart rate variability as a proxy measure of homeostasis (Li et al., 2014). Kitano further applied the complex systems dynamics approach within a larger systems biology perspective, including such key features as structure, dynamics, control, and design. He combined the applications from reliability engineering, demonstrating conservation of robustness and showing tradeoffs between robustness and performance (Kitano, 2007). An overview of the efforts to create a formal mathematical definition of homeostasis in aging has been given (Cohen, 2016). In that study, the statistical Mahalanobis distance from the “norm” or “standard” was employed as a tentative measure of system deregulation. Though the need for further development of such measures was emphasized. Among other approaches, the degree of complexity (as shown by the entropy level, e.g. the Shannon entropy) was yet again mentioned as a possible measure of the system variability, and hence adaptability and homeostasis (Cohen, 2016). The variety of approaches testifies to the complexity of the problem.  


Yet, information theory may provide additional tentative approaches for the definition of stability. We can define the stability of the system (homeostasis) in information-theoretical terms, as follows. Let (SP1, SP2,…, SPn) be the metabolism of system S. We assume that the parameters of the information metabolism are ordered according to the amount of information that they contain. If after an operation on system S, the consequent order of the parameters in the metabolism vector did not change, then the system is defined as stable in relation to that operation. The measure of change of the consequent order of the parameters can be the Kemeny distance (Kemeny and Snell, 1973), as well as the Spearman coefficient of rank correlation (van der Waerden, 1969). The use of any of these measures permits to make the definition of stability less rigid. That is to say, the system can be considered stable, if after an operation (or in the course of time) the measure of change of the parameters consecutive order (or the absolute value of this measure) does not exceed a chosen value. These may be some of the preliminary directions for the estimation of homeostasis, and consequently the estimation of aging-related deregulation and deterioration, based on information-theoretical concepts. Yet the thorough elaboration of the application of information-theoretical apparatus to evaluate homeostasis generally, and its maintenance or impairment in aging in particular, as well as the practical clinical validation of this apparatus, will be a task of the future.  


Indeed, the practical validation and application of information theory in medicine for the aged, for actual clinical diagnosis and therapy of aging-related conditions, is yet much to be desired. The rationales for applying information-theoretical measures for the study and amelioration of aging are strong, both in practical terms, for improving diagnosis and suggesting better informed decisions for therapy, and in theoretical terms, for improving the theoretical understanding of the nature of aging and aging-related diseases as problems of deregulation and control. Yet, so far there have been very few attempts to apply such measures to general aging-related deterioration or frailty. Among them, the short-term heart rate variability was estimated in healthy subjects and was found to diminish with age (Voss et al., 2015). In further “macro” physiological studies, yet again, lower heart rate variability, as indicated by lower approximate entropy for the heart rate, has been associated with age-related frailty, and interpreted as due to impaired homeostatic capacity of the aging organism. Still the possibility of increasing variability not being associated with increased complexity and health, but rather with a morbid condition (as in arrhythmia characterized by high heart rate variability), as well as the possibility of reduced variability in the aging cohorts as due to selection bias and the “survivors effect”, have also been noted (Chaves et al., 2008). Further, mutual information analysis of EEG signals showed diminished cortical interdependence, between different areas of the brain, during sleep in the elderly as compared to middle-aged women (Ramanand et al., 2010).  


At the molecular level, genome-wide methylation profiles were analyzed using the Shannon entropy to discover quantitative markers of rates of aging in humans. Here the epigenetic drift was described in terms of the Shannon entropy, interpreted as loss of information content in the methylome with aging. An increase in entropy of the CpG marker in time was understood as that its methylation state becomes less predictable. Aging was associated with a marked increase in methylome entropy. Moreover, a strong correlation was found between excessive individual methylome entropy and excessive (accelerated) rate of aging (Hannum et al., 2013). In yet another study, aging and presence of coronary heart disease were associated with significantly lower communicative capacity of all circulating miRNA transport modalities, as assessed by Shannon's zero- and first-order entropies for the internal organization of circulating miRNA signals. Microparticles (MPs) demonstrated the lowest Shannon entropic slope, indicating a relatively high capacity for information transfer (Finn and Searles, 2013). Yet, such studies are still too few and of a too limited scope and access to form a basis for widely applicable clinical decision-making.  


In exploring the molecular mechanisms of aging, information theory can be fruitfully applied for the analysis of accumulation of mutations during the life course of a particular species or population or between different species and populations. There is considerable evidence to suggest that accumulation of mutations or DNA damage play a critical role in deteriorative aging. And conversely, good DNA stability and efficient DNA repair mechanisms may play a vital role for promoting healthy longevity (Freitas and de Magalhães, 2011; Gorbunova et al., 2007). There have been several approaches attempting to mathematically model the accumulation of mutations with aging. One of the more influential approaches was proposed by Penna, offering the “bit-string model of aging” and employing the Monte Carlo simulation method (Penna, 1995). Yet, one of the major criticisms against this approach was its limited applicability to the actual genomic data measured in living organisms (Novoseltsev and Novoseltseva, 2007). Information theory can provide a helpful tool to model available biological data. Mutual information can be particularly useful for estimating the predictability of genome changes and stability. The measures of predictability may help clarify whether the aging process occurs in a programmatic way (showing a certain predictable trajectory or “homeorhesis”) or rather randomly and unpredictably (de Magalhães, 2012; Mitteldorf, 2004). A high value of mutual information would indicate a high value of correlation or predictability. Thus auto-mutual information can be utilized for time series analysis of different time points during the life course of an individual or a population (e.g. measuring and correlating gene expression at different time points of the life course). Or else, normalized mutual information can be useful for comparisons and correlations between older and impaired vs. younger and healthier populations. Entropy (variability) measurements too can be employed to estimate genome stability. Furthermore, the ability of mutual information to estimate combined influences may allow the establishment of clusters of related changes. These capabilities of information theory for genomic analysis in aging are beginning to be explored (Bastien and Maréchal, 2008; Dua et al., 2013; Hsu et al., 2013; Sucheston et al., 2010). Yet much more research will be possible in this area.  


Another potentially very fruitful application of information theory for basic biological and clinical research could be for the assessment of age-related multimorbidity. It is increasingly appreciated that degenerative aging brings in its train a host of degenerative, malignant and other chronic diseases, diverse functional, physical and mental impairments. This multitude of troubles has been often termed as “multimorbidity” or “comorbidity” and it has been suggested that a promising approach to address the entire host of morbidities would be by treating their underlying determinative factor—“aging” (Fontana et al., 2014; Rae et al., 2010; Kennedy et al., 2014; Jin et al., 2015). For example, recently the US Food and Drug Administration (FDA) approved the “TAME” study—“Targeting Aging with Metformin”, testing the ability of metformin (a well known anti-diabetic medication) to reduce or postpone multiple age-related diseases and dysfunctions (Hall, 2015). Apparently this is the first time that a regulatory agency approved a trial to intervene into the basic aging process (predominantly glycation) with the aim of reducing aging-related multimorbidity. Yet, it must be emphasized that the study does not test the effects on “aging” as such (for which there is presently no agreed formal or clinical definition or criteria), but on various age-related diseases and dysfunctions (which can be diagnosed in the clinic and which together are named “multimorbidity” or “comorbidity”). Yet, essentially, there is no agreed formal or clinical definition and criteria for multimorbidity either. Multimorbidities are usually estimated as scores, with particular diseases and dysfunctions assigned certain scoring points (e.g. Fortin et al., 2005). Yet, such assessments are often subjective and arbitrary, and lack essential indications, such as the precise weight of each kind of morbidity within the composite “multimorbidity”, as well as their cumulative weight (which may be more or less than the sum of weights of individual morbidities) and their precise relation to each other and to their diagnostic and risk factors and their combinations.  


There appears to be also no strict methodology to establish the risk factors and their combinations for several diseases and disabilities at once, comprising the “multimorbidity”. For example, even in the most authoritative studies, such as the Global Burden of Disease (GBD), the risk of a disease from various risk factors and the risk of death from various causes can exceed hundreds percents (when in fact it should be no more than 100%) (Lim et al., 2012; Lozano et al., 2012). Various scoring systems are used to establish combined risk factors (e.g. Pocock et al., 2001), which suffer from the same drawbacks as the multimorbidity scores, chiefly the inability to estimate cumulative or synergistic effects. The linear equations of the logistic regression method, that are also often used to estimate combined risk factors (e.g. Wahman et al., 2010), are usually insufficient to describe the complex non-linear relations of risk factors and morbidities.  


Information theory can provide an effective, theoretically grounded and adequate methodology to measure multimorbidities, as well as their combined risk factors. For example, the use of normalized mutual information as a measure of correlation between the morbidities and risk factors, will allow to establish the cumulative and non-linear influences and to compare those influences. In other words, out of several individual risk factor variables, a single multiple risk factors’ variable can be created combining the individual risk factors. Similarly, out of several individual disease variables, a single “multimorbidity” variable can be established composed of several diseases (diabetes and heart disease and dementia, etc.). And these two composite variables can be correlated by normalized mutual information. In addition, the estimation of influence of individual risk factors on the multimorbidity, as well as of multiple risk factors on an individual disease considered as a weighted part of the multimorbidity, will also be possible. (Among the other advantages, the value of correlation will never exceed unity or 100% due to the property of normalized mutual information.) Such a systemic approach may help to quantitatively and formally investigate the process of aging, as an underlying and common factor of multiple age-related diseases. In this way, the process of aging may be explored as a complex phenomenon depending on multiple factors of different etiology. That is to say, rather than attempting to infer from the poorly defined concept of biological aging toward its derivative conditions (diseases and morbidities), it may be possible to attempt to formally or operatively define pathological or early aging from the diagnosable morbidities, seeking common age-related denominators between them. It may also be possible to designate various types of “multimorbidity”—for example “degenerative multimorbidity” (combining various degenerative diseases) or “proliferative multimorbidity” (combining various forms of cancer and other proliferative diseases), which may exhibit discrepant patters that could be compared (Foster et al., 2012; Musicco et al., 2013). Other information-theoretical measures, such as entropy in such different multimorbidity systems, may also vary. There are beginning to emerge studies utilizing information theory to assess multimorbidities in aging, especially using normalized mutual information, yet there are very few such studies (Xu et al., 2015).  


In the many examples above, notice the somewhat discrepant semantic interpretations of information-theoretical measures, such as entropy changes with aging and aging-related diseases: “increase of complexity and/or variability or homeostatic ability” when high entropy is associated with a healthy status (often, but not always, in macroscopic physiological systems); and “increase of chaos and/or lack of synchronization or deregulation” when high entropy is associated with aging and disease (often, but not always, in microscopic or molecular-biological systems). Entropy is the foundational concept of information-theoretical analysis. Yet, entropy is a very intuitive concept for many biomedical researchers and it is understood by different people differently. For example, there is an intuitive “belief that age changes are characterized by increasing entropy, which results in the random loss of molecular fidelity, and accumulates to slowly overwhelm maintenance systems” (Hayflick, 2007). Higher sample entropy of the signal in Stage 2 and REM sleep of the elderly was associated with an “alertness promoting” increase of brain wave energy frequencies (Bruce et al., 2009). Higher entropy in body balance suggested an “increase of automatic (non-volitional) control” (greater in young individuals with good balance); as well as an increase in “chaotic excursions” (greater in older individuals with bad balance); “improved stability,” “increased complexity,” “a more self-organized system” (Borg and Laxåback, 2010). Moreover, lower entropy can be associated with better synchronicity and repair (Vyazovskiy and Harris, 2013). In view of this diversity of interpretations and case studies, it is hardly possible to speak of entropy “increases” or “decreases” with aging and disease generally, but it is always necessary to define the exact system that is being investigated, the parameters describing this system, as well as the kinds of entropy that are being calculated.  


Despite some discrepancy in interpretation, entropy is becoming an increasingly popular concept in biomedical research, and in aging research in particular. And the actual measures of entropy, and other information-theoretical measures, such as mutual information, are also becoming increasingly wide spread in biomedical research. Nowadays, more and more stationary, mobile, automatic and online diagnostic devices are beginning to emerge, utilizing information-theoretical (entropic) analytics (McManus et al., 2013; Zhou et al., 2014; Mohan et al., 2012). The increasing popularity of such measurements is exemplified by the recently established “Paolo Alto Longevity Prize” according to whose description “A $500,000Homeostatic Capacity Prize will be awarded to the first team to demonstrate that it can restore homeostatic capacity (using heart rate variability as the surrogate measure) of an aging reference mammal to that of a young adult” (Paolo Alto Longevity Prize, 2014). The information-theoretical indicators of variability are not directly specified here, but implied. Still, the information-theoretical statistics have not yet entered into routine clinical practice anywhere, either in geriatrics, neurology, cardiology, oncology or any other medical specialty. Part of the reason may be that still vast amounts of measurements and analyses are yet required to produce clinically reliable tools (the majority of related studies so far had rather limited sample sizes and rather furnished “proofs of principle” than clinically applicable guidelines). Another part of the reason (related to the first one) is that generally biomedical researchers have had little familiarity, exposure and training in these methods. Those methods by no means constitute some “secret knowledge” or require some outstanding expertise: the measures of entropy and mutual information (uncertainty coefficient) are included in major common analytics software packages such as SPSS (Buhl and Zofel, 2001; Acton and Miller, 2009; Rovai et al., 2014) and can be used routinely and conveniently. Still, most biomedical researchers have traditionally relied on linear statistics, without much use of the non-linear, information-theoretical statistics. It may be hoped that their increased use in research may considerably increase diagnostic and therapeutic capabilities as well as the fundamental theoretical mathematical understanding of aging and disease.  


## Conflict of interest  


The authors declare that they have no conflict of interest.  


## References  


Abásolo et al., 2007  


D. Abásolo, R. Hornero, P. Espino, J. Escudero, C. Gómez  


Electroencephalogram background activity characterization with approximate entropy and automutual information in Alzheimer’s disease patients  


Conf. Proc. IEEE. Eng. Med. Biol. Soc., 619 (2007), pp. 2-6  


Acton and Miller, 2009  


C. Acton, R. Miller  


SPSS for Social Scientists  


Palgrave Macmillan, New York (2009), pp. 298-304  


Alonso et al., 2011  


J.F. Alonso, J. Poza, M.A. Mañanas, S. Romero, A. Fernández, R. Hornero  


MEG connectivity analysis in patients with Alzheimer’s disease using cross mutual information and spectral coherence  


Ann. Biomed. Eng., 39 (2011), pp. 524-536  


Alshalalfa et al., 2013  


M. Alshalalfa, G.D. Bader, T.A. Bismar, R. Alhajj  


Coordinate microRNA-mediated regulation of protein complexes in prostate cancer  


PLoS One, 8 (2013), p. e84261  


Antanavicius et al., 2008  


K. Antanavicius, A. Bastys, J. Bluzas, L. Gargasas, S. Kaminskiene, G. Urbonaviciene, A. Vainoras  


Nonlinear dynamics analysis of electrocardiograms for detection of coronary artery disease  


Comput. Methods Programs Biomed., 92 (2008), pp. 198-204  


ArticlePDF (395KB)  


Arnol’d, 1998  


Arnol’d, V.I., 1998. On teaching mathematics. 1998 Russ. Math. Surv. 53, 229–234.  


Aziz and Arif, 2006  


W. Aziz, M. Arif  


Complexity analysis of stride interval time series by threshold dependent symbolic entropy  


Eur. J. Appl. Physiol., 98 (2006), pp. 30-40  


Barbaro et al., 2001  


V. Barbaro, P. Bartolini, G. Calcagnini, F. Censi  


Extraction of physiological and clinical information from intra-atrial electrograms during atrial fibrillation: review of methods  


Ann. Ist. Super. Sanita, 37 (2001), pp. 319-324  


Bastien and Maréchal, 2008  


O. Bastien, E. Maréchal  


Evolution of biological sequences implies an extreme value distribution of type I for both global and local pairwise alignment scores  


BMC Bioinform., 9 (2008), p. 332  


Bernstein et al., 1999  


L.H. Bernstein, A. Qamar, C. McPherson, S. Zarich, R. Rudolph  


Diagnosis of myocardial infarction: integration of serum markers and clinical descriptors using information theory  


Yale J. Biol. Med., 72 (1999), pp. 5-13  


Berretta and Moscato, 2010  


R. Berretta, P. Moscato  


Cancer biomarker discovery: the entropic hallmark  


PLoS One, 5 (2010), p. e12262  


Birdno et al., 2012  


M.J. Birdno, A.M. Kuncel, A.D. Dorval, D.A. Turner, R.E. Gross, W.M. Grill  


Stimulus features underlying reduced tremor suppression with temporally patterned deep brain stimulation  


J. Neurophysiol., 107 (2012), pp. 364-383  


Blokh and Stambler, 2014  


D. Blokh, I. Stambler  


Estimation of heterogeneity in diagnostic parameters of age-related diseases  


Aging Dis., 5 (2014), pp. 218-225  


Blokh and Stambler, 2015a  


D. Blokh, I. Stambler  


Applying information theory analysis for the solution of biomedical data processing problems  


Am. J. Bioinform., 3 (2015), pp. 17-29  


Blokh and Stambler, 2015b  


D. Blokh, I. Stambler  


Information theoretical analysis of aging as a risk factor for heart disease  


Aging Dis., 6 (2015), pp. 196-207  


Blokh et al., 2007  


D. Blokh, I. Stambler, E. Afrimzon, Y. Shafran, E. Korech, J. Sandbank, R. Orda, N. Zurgil, M. Deutsch  


The information-theory analysis of Michaelis-Menten constants for detection of breast cancer  


Cancer Detect. Prev., 31 (2007), pp. 489-498  


ArticlePDF (279KB)  


Blokh et al., 2008  


D. Blokh, N. Zurgil, I. Stambler, E. Afrimzon, Y. Shafran, E. Korech, J. Sandbank, M. Deutsch  


An information-theoretical model for breast cancer detection  


Methods Inf. Med., 47 (2008), pp. 322-327  


Blokh et al., 2009  


D. Blokh, I. Stambler, E. Afrimzon, M. Platkov, Y. Shafran, E. Korech, J. Sandbank, N. Zurgil, M. Deutsch  


Comparative analysis of cell parameter groups for breast cancer detection  


Comput. Methods Programs Biomed., 94 (2009), pp. 239-249  


ArticlePDF (819KB)  


Blokh, 2013  


D. Blokh  


Information-theory analysis of cell characteristics in breast cancer patients  


Int. J. Bioinform. Biosci., 3 (2013), pp. 1-5  


Borg and Laxåback, 2010  


F.G. Borg, G. Laxåback  


Entropy of balance—some recent results  


J. Neuroeng. Rehabil., 7 (2010), p. e38  


Bruña et al., 2012  


R. Bruña, J. Poza, C. Gómez, M. García, A. Fernández, R. Hornero  


Analysis of spontaneous MEG activity in mild cognitive impairment and Alzheimer’s disease using spectral entropies and statistical complexity measures  


J. Neural Eng., 9 (2012), p. 036007  


Bruce et al., 2009  


E.N. Bruce, M.C. Bruce, S. Vennelaganti  


Sample entropy tracks changes in EEG power spectrum with sleep state and aging  


J. Clin. Neurophysiol., 26 (2009), pp. 257-266  


Buhl and Zofel, 2001  


A. Buhl, P. Zofel  


SPSS Version 10  


Addison-Wesley, New York (2001)  


Butler et al., 2004  


R.N. Butler, R. Sprott, H. Warner, J. Bland, R. Feuers, M. Forster, H. Fillit, S.M. Harman, M. Hewitt, M. Hyman, K. Johnson, E. Kligman, G. McClearn, J. Nelson, A. Richardson, W. Sonntag, R. Weindruch, N. Wolf  


Biomarkers of aging: from primitive organisms to humans  


J. Gerontol. A Biol. Sci. Med. Sci., 59 (2004), pp. B560-567  


Cannon, 1932  


W.B. Cannon  


The Wisdom of the Body  


Norton, New York (1932), pp. 27-28  


Chan et al., 2013  


H.L. Chan, J.H. Chu, H.C. Fung, Y.T. Tsai, L.F. Meng, C.C. Huang, W.C. Hsu, P.K. Chao, J.J. Wang, J.D. Lee, Y.Y. Wai, M.T. Tsai  


Brain connectivity of patients with Alzheimer’s disease by coherence and cross mutual information of electroencephalograms during photic stimulation  


Med. Eng. Phys., 35 (2013), pp. 241-252  


ArticlePDF (2MB)  


Chanda et al., 2009  


P. Chanda, L. Sucheston, S. Liu, A. Zhang, M. Ramanathan  


Information-theoretic gene-gene and gene-environment interaction analysis of quantitative traits  


BMC Genom., 10 (2009), p. 509  


Chau and Edelman, 2001  


D. Chau, S.V. Edelman  


Clinical management of diabetes in the elderly  


Clin. Diabetes, 19 (2001), pp. 172-175  


Chaves et al., 2008  


P.H. Chaves, R. Varadhan, L.A. Lipsitz, P.K. Stein, B.G. Windham, J. Tian, L.A. Fleisher, J.M. Guralnik, L.P. Fried  


Physiological complexity underlying heart rate dynamics and frailty status in community-dwelling older women  


J. Am. Geriatr. Soc., 56 (2008), pp. 1698-1703  


Chen and Pham, 2013  


Y. Chen, T.D. Pham  


Sample entropy and regularity dimension in complexity analysis of cortical surface structure in early Alzheimer’s disease and aging  


J. Neurosci. Methods, 215 (2013), pp. 210-217  


ArticlePDF (2MB)  


Cohen, 2016  


A.A. Cohen  


Complex systems dynamics in aging: new evidence, continuing questions  


Biogerontology, 17 (2016), pp. 205-220  


Cornforth et al., 2014  


D.J. Cornforth, M.P. Tarvainen, H.F. Jelinek  


How to calculate Renyi entropy from heart rate variability, and why it matters for detecting cardiac autonomic neuropathy  


Front. Bioeng. Biotechnol., 2 (2014), p. 34  


Costa et al., 2010  


J. Costa, H.A. González, F. Valldeoriola, C. Gaig, E. Tolosa, J. Valls-Solé  


Nonlinear dynamic analysis of oscillatory repetitive movements in Parkinson’s disease and essential tremor  


Mov. Disord., 25 (2010), pp. 2577-2586  


Cronk, 2013  


L. Cronk  


Is it normal aging or Type 2 diabetes?  


Recognize the Symptoms of Type 2 Diabetes in Older Adults, Michigan State University Extension (2013)  


(accessed March, 2016)  


http://msue.anr.msu.edu/  


de Magalhães, 2012  


J.P. de Magalhães  


Programmatic features of aging originating in development: aging mechanisms beyond molecular damage?  


FASEB J., 26 (2012), pp. 4821-4826  


Diamond et al., 1981  


G.A. Diamond, M. Hirsch, J.S. Forrester, H.M. Staniloff, R. Vas, S.W. Halpern, H.J. Swan  


Application of information theory to clinical diagnostic testing: the electrocardiographic stress test  


Circulation, 63 (1981), pp. 915-921  


Ding et al., 2007  


H. Ding, S. Crozier, S. Wilson  


A new heart rate variability analysis method by means of quantifying the variation of nonlinear dynamic patterns  


IEEE Trans. Biomed. Eng., 54 (2007), pp. 1590-1597  


Dua et al., 2013  


P. Dua, S. Bais, W.J. Lukiw  


Analysis of network based co-expression modules for Alzheimer’s disease  


Stud. Health Technol. Inform., 192 (2013), p. 1227  


Eeckhoudt et al., 1985  


L. Eeckhoudt, J. Melin, R. Vanbutsele, J.C. Sailly, A. Robert, C. Brohet, T. Lebrun, J.M. Detry  


An information theory approach to the diagnosis of the presence and severity of coronary artery disease  


Methods Inf. Med., 24 (1985), pp. 141-148  


Fan et al., 2011  


R. Fan, M. Zhong, S. Wang, Y. Zhang, A. Andrew, M. Karagas, H. Chen, C.I. Amos, M. Xiong, J.H. Moore  


Entropy-based information gain approaches to detect and to characterize gene-gene and gene-environment interactions/correlations of complex diseases  


Genet. Epidemiol., 35 (2011), pp. 706-721  


Finn and Searles, 2013  


N.A. Finn, C.D. Searles  


Using information theory to assess the communicative capacity of circulating microRNA  


Biochem. Biophys. Res. Commun., 440 (2013), pp. 1-7  


ArticlePDF (806KB)  


Fontana et al., 2014  


L. Fontana, B.K. Kennedy, V.D. Longo, D. Seals, S. Melov  


Medical research: treat ageing  


Nature, 511 (2014), pp. 405-407  


Fortin et al., 2005  


M. Fortin, C. Hudon, M.F. Dubois, J. Almirall, L. Lapointe, H. Soubhi  


Comparative assessment of three different indices of multimorbidity for studies on health-related quality of life  


Health Qual. Life Outcomes, 3 (2005), p. 74  


Foster et al., 2012  


S.S. Foster, S. Dea, L.K. Johnson, J.H.J. Petrini, T.H. Stracker  


Cell cycle- and DNA repair pathway-specific effects of apoptosis on tumor suppression  


Proc. Natl. Acad. Sci. U. S. A, 109 (2012), pp. 9953-9958  


Freitas and de Magalhães, 2011  


A.A. Freitas, J.P. de Magalhães  


A review and appraisal of the DNA damage theory of ageing  


Mutat. Res., 728 (2011), pp. 12-22  


ArticlePDF (557KB)  


Gómez et al., 2006  


C. Gómez, R. Hornero, A. Fernández, D. Abasolo, J. Escudero, M. López  


Magnetoencephalogram background activity analysis in Alzheimer’s disease patients using automutual information  


Conf. Proc. IEEE Eng. Med. Biol. Soc., 1 (2006), pp. 6181-6184  


Galton, 1888  


F. Galton  


Co-relations and their measurement: chiefly from anthropometric data  


Proc. R. Soc., 45 (1888), pp. 135-145  


Garn et al., 2015  


H. Garn, M. Waser, M. Deistler, T. Benke, P. Dal-Bianco, G. Ransmayr, H. Schmidt, G. Sanin, P. Santer, G. Caravias, S. Seiler, D. Grossegger, W. Fruehwirt, R. Schmidt  


Quantitative EEG markers relate to Alzheimer’s disease severity in the Prospective Dementia Registry Austria (PRODEM)  


Clin. Neurophysiol., 126 (2015), pp. 505-513  


ArticlePDF (913KB)  


Gavrilov and Gavrilova, 2001  


L.A. Gavrilov, N.S. Gavrilova  


The reliability theory of aging and longevity  


J. Theor. Biol., 213 (2001), pp. 527-545  


ArticlePDF (323KB)  


Goldberger et al., 2002  


A.L. Goldberger, C.K. Peng, L.A. Lipsitz  


What is physiologic complexity and how does it change with aging and disease?  


Neurobiol. Aging, 23 (2002), pp. 23-26  


ArticlePDF (82KB)  


Goldberger, 1997  


A.L. Goldberger  


Fractal variability versus pathologic periodicity: complexity loss and stereotypy in disease  


Perspect. Biol. Med., 40 (1997), pp. 543-561  


Gorbunova et al., 2007  


V. Gorbunova, A. Seluanov, Z. Mao, C. Hine  


Changes in DNA repair during aging  


Nucleic Acids Res., 35 (2007), pp. 7466-7474  


Gunasekaran and Gannon, 2011  


U. Gunasekaran, M. Gannon  


Type 2 diabetes and the aging pancreatic beta cell  


Aging (Albany NY), 3 (2011), pp. 565-575  


Gutierrez Diez et al., 2012  


P.J. Gutierrez Diez, I.H. Russo, J. Russo  


The Evolution of the Use of Mathematics in Cancer Research  


(first ed.), Springer, New York (2012)  


Hall, 2015  


S.S. Hall  


A trial for the ages  


Science, 349 (2015), pp. 1275-1278  


Hannum et al., 2013  


G. Hannum, J. Guinney, L. Zhao, L. Zhang, G. Hughes, S. Sadda, B. Klotzle, M. Bibikova, J.B. Fan, Y. Gao, R. Deconde, M. Chen, I. Rajapakse, S. Friend, T. Ideker, K. Zhang  


Genome-wide methylation profiles reveal quantitative views of human aging rates  


Mol. Cell, 49 (2013), pp. 359-367  


ArticlePDF (1MB)  


Hashida et al., 1978  


E. Hashida, N. Yoshitani, T. Tasaki  


A study on the irregularity of the sequence of R-R intervals in chronic atrial fibrillation in man based on the time series analysis and the information theory  


Jpn. Heart J., 19 (1978), pp. 839-851  


Hayflick, 2007  


L. Hayflick  


Entropy explains aging genetic determinism explains longevity, and undefined terminology explains misunderstanding both  


PLoS Genet., 3 (2007), pp. 2351-2354  


Hershey and Lee, 1994  


D. Hershey, W.E. Lee III  


Entropy as a biological marker in human aging  


A.K. Balin (Ed.), Practical Handbook of Human Biologic Age Determination, CRC Press, Boca Raton FL (1994), pp. 233-264  


Hess et al., 2013  


C.W. Hess, D.E. Vaillancourt, M.S. Okun  


The temporal pattern of stimulation may be important to the mechanism of deep brain stimulation  


Exp. Neurol., 247 (2013), pp. 296-302  


ArticlePDF (280KB)  


Hibi et al., 2013  


S. Hibi, Y. Yamaguchi, Y. Umeda-Kameyama, K. Iijima, M. Takahashi, T. Momose, M. Akishita, Y. Ouchi  


Respiratory dysrhythmia in dementia with Lewy bodies: a cross-sectional study  


BMJ Open, 3 (2013), p. e002870  


Hong et al., 2012  


S.L. Hong, S.J. Barton, G.V. Rebec  


Altered neural and behavioral dynamics in Huntington's disease: an entropy conservation approach  


PLoS One, 7 (2012), p. e30879  


Hornero et al., 2009  


R. Hornero, D. Abásolo, J. Escudero, C. Gómez  


Nonlinear analysis of electroencephalogram and magnetoencephalogram recordings in patients with Alzheimer’s disease  


Philos. Trans. A Math. Phys. Eng. Sci., 367 (2009), pp. 317-336  


Hsu et al., 2012  


W.C. Hsu, C.C. Liu, F. Chang, S.S. Chen  


Cancer classification: Mutual information, target network and strategies of therapy  


J. Clin. Bioinf., 2 (2012), p. 16  


Hsu et al., 2013  


W.C. Hsu, C. Denq, S.S. Chen  


A diagnostic methodology for Alzheimer’s disease  


J. Clin. Bioinf., 3 (2013), p. 9  


Javorka et al., 2008  


M. Javorka, Z. Trunkvalterova, I. Tonhajzerova, J. Javorkova, K. Javorka, M. Baumert  


Short-term heart rate complexity is reduced in patients with type 1 diabetes mellitus  


Clin. Neurophysiol., 119 (2008), pp. 1071-1081  


ArticlePDF (570KB)  


Jeonga et al., 2001  


J. Jeonga, J.C. Gore, B.S. Peterson  


Mutual information analysis of the EEG in patients with Alzheimer's disease  


Clin. Neurophysiol., 112 (2001), pp. 827-835  


Jin et al., 2015  


K. Jin, J.W. Simpkins, X. Ji, M. Leis, I. Stambler  


The critical need to promote research of aging and aging-related diseases to improve health and longevity of the elderly population  


Aging Dis., 6 (2015), pp. 1-5  


Joe and Sickles, 2014  


B.N. Joe, E.A. Sickles  


The evolution of breast imaging: past to present  


Radiology, 273 (Suppl. 2) (2014), pp. S23-44  


Jones, 1973  


R.W. Jones  


Principles of Biological Regulation. An Introduction to Feedback Systems  


Academic Press, New York (1973)  


Jonsson et al., 2003  


H. Jonsson, L.G. Larsson, P. Lenner  


Detection of breast cancer with mammography in the first screening round in relation to expected incidence in different age groups  


Acta Oncol., 42 (2003), pp. 22-29  


Kemeny and Snell, 1973  


J.G. Kemeny, J.L. Snell  


Mathematical Models in the Social Sciences  


MIT Press Cambridge, MA (1973)  


Kennedy et al., 2014  


B.K. Kennedy, S.L. Berger, A. Brunet, J. Campisi, A.M. Cuervo, E.S. Epel  


Geroscience: linking aging to chronic disease  


Cell, 59 (2014), pp. 709-713  


ArticlePDF (468KB)  


Khachaturian, 2012  


Z.S. Khachaturian  


Perspectives on Alzheimer’s disease: past: present and future  


Adv. Biol. Psychiatry, 28 (2012), pp. 179-188  


Kitano, 2007  


H. Kitano  


Towards a theory of biological robustness  


Mol. Syst. Biol., 3 (2007), p. 137  


Ledley and Lusted, 1959  


R.S. Ledley, L.B. Lusted  


Reasoning foundations of medical diagnosis: Symbolic logic, probability, and value theory aid our understanding of how physicians reason  


Science, 130 (1959), pp. 9-21  


Lenne et al., 2013  


B. Lenne, J.L. Blanc, J.L. Nandrino, P. Gallois, P. Hautecæur, L. Pezard  


Decrease of mutual information in brain electrical activity of patients with relapsing-remitting multiple sclerosis  


Behav. Neurol., 27 (2013), pp. 201-212  


Li et al., 2014  


N. Li, J. Cruz, C.S. Chien, S. Sojoudi, B. Recht, D. Stone, M. Csete, D. Bahmiller, J.C. Doyle  


Robust efficiency and actuator saturation explain healthy heart rate control and variability  


Proc. Natl. Acad. Sci. U. S. A., 111 (2014), pp. E3476-3485  


Lim et al., 2012  


S.S. Lim, T. Vos, A.D. Flaxman, G. Danaei, K. Shibuya, H. Adair-Rohani, et al.  


A comparative risk assessment of burden of disease and injury attributable to 67 risk factors and risk factor clusters in 21 regions, 1990–2010: a systematic analysis for the Global Burden of Disease Study 2010  


Lancet, 380 (2012), pp. 2224-2260  


ArticlePDF (803KB)  


Lipsitz and Goldberger, 1992  


L.A. Lipsitz, A.L. Goldberger  


Loss of ’complexity’ and aging: potential applications of fractals and chaos theory to senescence  


JAMA, 267 (1992), pp. 1806-1809  


Liu et al., 2014  


C.J. Liu, C.F. Huang, R.Y. Huang, C.S. Shih, M.C. Ho, H.C. Ho  


Solving reality problems by using mutual information analysis  


Math. Prob. Eng., 2014 (2014), p. 631706  


Lotka, 1925  


A.J. Lotka  


Elements of Physical Biology  


Wiliams & Wilkins Company, Baltimore (1925)  


Lozano et al., 2012  


R. Lozano, M. Naghavi, K. Foreman, S. Lim, K. Shibuya, V. Aboyans, et al.  


Global and regional mortality from 235 causes of death for 20 age groups in 1990 and 2010: a systematic analysis for the Global Burden of Disease Study 2010  


Lancet, 380 (2012), pp. 2095-2128  


ArticlePDF (1MB)  


McManus et al., 2013  


D.D. McManus, J. Lee, O. Maitas, N. Esa, R. Pidikiti, A. Carlucci, J. Harrington, E. Mick, K.H. Chon  


A novel application for the detection of an irregular pulse using an iPhone 4S in patients with atrial fibrillation  


Heart Rhythm, 10 (2013), pp. 315-319  


ArticlePDF (623KB)  


Meadows et al., 2007  


J. Meadows, J.S. Danik, M.A. Albert  


Primary prevention of ischemic heart disease  


E.M. Antman (Ed.), Cardiovascular Therapeutics: A Companion to Braunwald’s Heart Disease (third ed.), Saunders Elsevier, Philadelphia PA (2007), pp. 178-220  


ArticlePDF (768KB)  


Melamed et al., 2015  


R.D. Melamed, J. Wang, A. Iavarone, R. Rabadan  


An information theoretic method to identify combinations of genomic alterations that promote glioblastoma  


J. Mol. Cell Biol., 7 (2015), pp. 203-213  


Mitteldorf, 2004  


J. Mitteldorf  


Ageing selected for its own sake  


Evol. Ecol. Res., 6 (2004), pp. 937-953  


Mohan et al., 2012  


A. Mohan, F. James, S. Fazil, P.K. Joseph  


Design and development of a heart rate variability analyzer  


J. Med. Syst., 36 (2012), pp. 1365-1371  


Molina-Pena and Alvarez, 2012  


R. Molina-Pena, M.M. Alvarez  


A simple mathematical model based on the cancer stem cell hypothesis suggests kinetic commonalities in solid tumor growth  


PLoS One, 7 (2012), p. e26233  


Morabito et al., 2015  


F.C. Morabito, M. Campolo, D. Labate, G. Morabito, L. Bonanno, A. Bramanti, S. de Salvo, A. Marra, P. Bramanti  


A longitudinal EEG study of Alzheimer’s disease progression based on a complex network approach  


Int. J. Neural Syst., 25 (2015), p. 1550005  


Morrison et al., 2012  


D.H. Morrison, D. Rahardja, E. King, Y. Peng, V.R. Sarode  


Tumour biomarker expression relative to age and molecular subtypes of invasive breast cancer  


Br. J. Cancer, 107 (2012), pp. 382-387  


Musicco et al., 2013  


M. Musicco, F. Adorni, S. Di Santo, F. Prinelli, C. Pettenati, C. Caltagirone, K. Palmer, A. Russo  


Inverse occurrence of cancer and Alzheimer disease: a population-based incidence study  


Neurology, 81 (2013), pp. 322-328  


Na et al., 2015  


Y.J. Na, K.A. Sohn, J.H. Kim  


Interpretation of personal genome sequencing data in terms of disease ranks based on mutual information  


BMC Med. Genom., 8 (Suppl. 2) (2015), p. S4  


Neves et al., 2012  


V.R. Neves, A.C. Takahashi, M.D. do Santos-Hiss, A.M. Kiviniemi, M.P. Tulppo, S.C. de Moura, M. Karsten, A. Borghi-Silva, A. Porta, N. Montano, A.M. Catai  


Linear and nonlinear analysis of heart rate variability in coronary disease  


Clin. Auton. Res., 22 (2012), pp. 175-183  


Nicolis and Prigogine, 1990  


G. Nicolis, I. Prigogine  


Exploring Complexity  


W.H. Freeman, New York (1990)  


Novoseltsev and Novoseltseva, 2007  


V.N. Novoseltsev, J.A. Novoseltseva  


Modeling the life history and the balance of resources  


G.I. Marchuk, V.N. Anisimov, A.I. Romaniukha, A.I. Iashin (Eds.), Gerontology In Silico: The Emergence of a New Discipline (in Russian), Binom, Moscow (2007), pp. 148-174  


Palmer et al., 2010  


S.J. Palmer, P.W. Lee, Z.J. Wang, W.L. Au, M.J. McKeown  


Theta, beta but not alpha-band EEG connectivity has implications for dual task performance in Parkinson’s disease  


Parkinsonism Relat. Disord., 16 (2010), pp. 393-397  


ArticlePDF (535KB)  


Paolo Alto Longevity Prize, 2014  


Paolo Alto Longevity Prize, 2014. Retrieved from http://paloaltoprize.com/ (accessed March 2016).  


Penna, 1995  


T.J.P. Penna  


A bit-string model for biological aging  


J. Stat. Phys., 78 (1995), pp. 1629-1633  


Perkiömäki et al., 2005  


J.S. Perkiömäki, T.H. Mäkikallio, H.V. Huikuri  


Fractal and complexity measures of heart rate variability  


Clin. Exp. Hypertens., 27 (2005), pp. 149-158  


Pocock et al., 2001  


S.J. Pocock, V. McCormack, F. Gueyffier, F. Boutitie, R.H. Fagard, J.P. Boissel  


A score for predicting risk of death from cardiovascular disease in adults with raised blood pressure: based on individual patient data from randomised controlled trials  


Br. Med. J., 323 (2001), pp. 75-81  


Poza et al., 2007  


J. Poza, R. Hornero, D. Abásolo, A. Fernández, J. Escudero  


Analysis of spontaneous MEG activity in patients with Alzheimer’s disease using spectral entropies  


Conf. Proc. IEEE Eng. Med. Biol. Soc., 2007 (2007), pp. 6180-6183  


Preckova et al., 2012  


P. Preckova, J. Zvarova, K. Zvara  


Measuring diversity in medical reports based on categorized attributes and international classification systems  


BMC Med. Inform. Decis. Mak., 12 (2012), p. 31  


Quastler, 1958  


Quastler, H., 1958. The domain of information theory in biology. In: Yockey, H.P., (Ed.), Symposium on Information Theory in Biology, Gatlinburg, Tennessee, October 29–31, 1956, Pergamon Press, New York, 187–196.  


Radtke et al., 2009  


M.A. Radtke, K. Midthjell, T.I. Nilsen, V. Grill  


Heterogeneity of patients with latent autoimmune diabetes in adults: linkage to autoimmunity is apparent only in those with perceived need for insulin treatment: results from the Nord-Trøndelag Health (HUNT) study  


Diabetes Care, 32 (2009), pp. 245-250  


Rae et al., 2010  


M.J. Rae, R.N. Butler, J. Campisi, A.D.N.J. de Grey, C.E. Finch, M. Gough  


The demographic and biomedical case for late-life interventions in aging  


Sci. Transl. Med., 2 (2010), p. 40cm21  


Ramanand et al., 2010  


P. Ramanand, M.C. Bruce, E.N. Bruce  


Mutual information analysis of EEG signals indicates age-related changes in cortical interdependence during sleep in middle-aged versus elderly women  


J. Clin. Neurophysiol., 27 (2010), pp. 274-284  


Reiman et al., 2011  


E.M. Reiman, J.B. Langbaum, A.S. Fleisher, R.J. Caselli, K. Chen, N. Ayutyanont, Y.T. Quiroz, K.S. Kosik, F. Lopera, P.N. Tariot  


Alzheimer’s Prevention Initiative: a plan to accelerate the evaluation of presymptomatic treatments  


J. Alzheimers Dis., 26 (Suppl. 3) (2011), pp. 321-329  


Rovai et al., 2014  


A.P. Rovai, J.D. Baker, M.K. Ponton  


Social Science Research Design and Statistics: A Practitioner’s Guide to Research Methods and IBM SPSS Analysis  


(2nd edition), Watertree Press, Chesapeake VA (2014), pp. 367-370  


Shannon and Weaver, 1949  


C.E. Shannon, W. Weaver  


Mathematical Theory of Communication  


University of Illinois Press, Urbana (1949)  


Stambler, 2015  


I. Stambler  


Stop Aging Disease! ICAD 2014  


Aging Dis., 6 (2015), pp. 76-94  


Staudinger and Polikar, 2011  


T. Staudinger, R. Polikar  


Analysis of complexity based EEG features for the diagnosis of Alzheimer’s disease  


Conf. Proc. IEEE Eng. Med. Biol. Soc., 2011 (2011), pp. 2033-2036  


Strehler, 1960  


B.L. Strehler  


Discussion session IX. Methodology, information theory, design and approach  


B.L. Strehler (Ed.), The Biology of Aging: A Symposium Held at Gatlinburg, Tennessee, May 1–3, 1957, Washington (1960), pp. 93-94  


Subramaniam et al., 2014  


B. Subramaniam, K.R. Khabbaz, T. Heldt, A.B. Lerner, M.A. Mittleman, R.B. Davis, A.L. Goldberger, M.D. Costa  


Blood pressure variability: can nonlinear dynamics enhance risk assessment during cardiovascular surgery?  


J. Cardiothorac. Vasc. Anesth., 28 (2014), pp. 392-397  


ArticlePDF (253KB)  


Sucheston et al., 2010  


L. Sucheston, P. Chanda, A. Zhang, D. Tritchler, M. Ramanathan  


Comparison of information-theoretic to statistical methods for gene-gene interactions in the presence of genetic heterogeneity  


BMC Genom., 11 (2010), p. 487  


Tarvainen et al., 2013  


M.P. Tarvainen, D.J. Cornforth, P. Kuoppa, J.A. Lipponen, H.F. Jelinek  


Complexity of heart rate variability in type 2 diabetes—effect of hyperglycemia  


Conf. Proc. IEEE Eng. Med. Biol. Soc., 2013 (2013), pp. 5558-5561  


Ulm et al., 1981  


K. Ulm, E. Sauer, H. Sebening  


Evaluation of non-invasive examinations of coronary artery disease using information theory  


Methods Inf. Med., 20 (1981), pp. 213-216  


van der Waerden, 1969  


B.L. van der Waerden  


Mathematical Statistics  


Springer-Verlag, Berlin (1969)  


Vaillancourt and Newell, 2002  


D.E. Vaillancourt, K.M. Newell  


Changing complexity in human behavior and physiology through aging and disease  


Neurobiol. Aging, 23 (2002), pp. 1-11  


ArticlePDF (113KB)  


Volterra, 1931  


V. Volterra  


Lecons sur la Theorie Mathematique de la Vie  


Gauthier-Villars, Paris (1931)  


Voss et al., 2015  


A. Voss, R. Schroeder, A. Heitmann, A. Peters, S. Perz  


Short-term heart rate variability—influence of gender and age in healthy subjects  


PLoS One, 10 (2015), p. e0118308  


Vyazovskiy and Harris, 2013  


L.V. Vyazovskiy, K.D. Harris  


Sleep and the single neuron: the role of global slow oscillations in individual cell rest  


Nat. Rev. Neurosci., 14 (2013), pp. 443-451  


Wahman et al., 2010  


K. Wahman, M.S. Nash, J.E. Lewis, A. Seiger, R. Levi  


Cardiovascular disease risk factors in persons with paraplegia: the Stockholm spinal cord injury study  


J. Rehabil. Med., 42 (2010), pp. 272-278  


Warner et al., 1961  


H.R. Warner, A.K. Toronto, L.G. Vezsy, R.A. Stephenson  


Mathematical approach to medical diagnosis: application to congenital heart disease  


JAMA, 177 (1961), pp. 177-183  


Wigner, 1960  


E.P. Wigner  


The unreasonable effectiveness of mathematics in the natural sciences  


Comm. Pure Appl. Math., 13 (1960), pp. 1-14  


Xie et al., 2011  


H. Xie, M. Wang, A. de Andrade, M.F. Bonaldo, V. Galat, K. Arndt, V. Rajaram, S. Goldman, T. Tomita, M.B. Soares  


Genome-wide quantitative assessment of variation in DNA methylation patterns  


Nucleic Acids Res., 39 (2011), pp. 4099-4108  


Xu et al., 2015  


H. Xu, M.A. Moni, P. Liò  


Network regularised Cox regression and multiplex network models to predict disease comorbidities and survival of cancer  


Comput. Biol. Chem., 59 (Pt B) (2015), pp. 15-31  


ArticlePDF (4MB)  


Yang et al., 2008  


M. Yang, H. Zhang, H. Zheng, H. Wang, Q. Lin  


Mutual information-based approach to the analysis of dynamic electrocardiograms  


Technol. Health Care, 16 (2008), pp. 367-375  


Young and Schuff, 2008  


K. Young, N. Schuff  


Measuring structural complexity in brain images  


Neuroimage, 39 (2008), pp. 1721-1730  


ArticlePDF (821KB)  


Yu and Lee, 2012  


S.N. Yu, M.Y. Lee  


Conditional mutual information-based feature selection for congestive heart failure recognition using heart rate variability  


Comput. Methods Programs Biomed., 108 (2012), pp. 299-309  


ArticlePDF (469KB)  


Zhou et al., 2014  


X. Zhou, H. Ding, B. Ung, E. Pickwell-MacPherson, Y. Zhang  


Automatic online detection of atrial fibrillation based on symbolic dynamics and Shannon entropy  


Biomed. Eng. OnLine, 13 (2014), p. 18