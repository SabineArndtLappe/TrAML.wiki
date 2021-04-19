# 2.1 Preparing input files for TrAML

TrAML requires **.txt files** as input. There are two types of input files, which both have to correspond to the same format: 

* a **lexicon** file: This file will be used as a lexicon by the program. New exemplars to be classified will be compared against the exemplars in the lexicon file.
* a **test** file: This file contains the exemplars to be classified by the algorithm on the  basis of the lexicon.

If the program is supplied with only one file, this file will serve as both the **lexicon** and the **test** file. This means then that the algorithm will use the same file for learning and for testing.

The required format of input .txt files is as follows:

**CLASS, FEATURE01 [tab] FEATURE02 [tab] FEATURE03 [tab] [...], IDENTIFIER**


**Legend**

**CLASS (comma-separated from FEATURES)**
the observed class
In the lexicon file the observed class will be used to determine the predictions of the algorithm.
In the test file the observed class will be used for assessment of predictive accuracy of the classifier. If class is unknown for the test set, leave blank but do start lines with a comma.

**FEATURE (tab-separated, comma-separated from CLASS and IDENTIFIER)**
A set of aligned features that characterise lexicon and test items. 'Aligned' means that all lines in lexicon and test files must have the same number of features, and that only corresponding features will be compared during classification. For example, FEATURE02 in one exemplar will only be compared to FEATURE02 in other exemplars. Empty features must be coded '='.

**IDENTIFIER** (comma-separated from FEATURE)
a code that the researcher might find useful in identifying an exemplar, but which will be ignored for classification by the algorithm


