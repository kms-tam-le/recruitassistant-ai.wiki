# Overview
* Information of CoreNLP is at this website: https://nlp.stanford.edu/software/CRF-NER.shtml
* Source code of CoreNLP can be downloaded from CoreNLP homepage: https://stanfordnlp.github.io/CoreNLP/download.html,
* CoreNLP can be add to your project through Maven: https://stanfordnlp.github.io/CoreNLP/download.html
* Download Stanford Named Entity Recognizer version 3.9.2: https://nlp.stanford.edu/software/stanford-ner-2018-10-16.zip

# Train model:
## Approach 1
1. Source code for create training model: https://github.com/kms-tam-le/stanford-ner-customization.git
2. Run this source code

## Approach 2
* Training file is data label for training model: https://dataturks.com/projects/abhishek.narayanan/Entity%20Recognition%20in%20Resumes/export

* Property File for training model: create property file "Custom-ner.prop" with the below content:
* * * trainFile = training-data.col
* * * 	serializeTo = ner-model.ser.gz
* * * 	map = word=0,answer=1

* * * 	useClassFeature=true
* * * 	useWord=true
* * * 	useNGrams=true
* * * 	noMidNGrams=true
* * * 	maxNGramLeng=6
* * * 	usePrev=true
* * * 	useNext=true
* * * 	useSequences=true
* * * 	usePrevSequences=true
* * * 	maxLeft=1
* * * 	useTypeSeqs=true
* * * 	useTypeSeqs2=true
* * * 	useTypeySequences=true
* * * 	wordShape=chris2useLC
* * * 	useDisjunctive=true
	
* Command order for create model from training file: 
	+ java -mx600m -cp stanford-ner.jar edu.stanford.nlp.ie.crf.CRFClassifier -prop "property file"

# Classify CV:
* Source code can be download from git: https://github.com/kms-tam-le/recruitassistant-ai.git.
The web application gives an api for upload CV file and trained model to classify the name of skill(base on the training data the model had been trained before). 
You need to create the model with training data and use this model for run this web application.

# Java application for demo classifier: 
* Download Stanford NER application: https://nlp.stanford.edu/software/CRF-NER.html#Download
* Create an trained model like approach 2 or 1.
* Run stanford-ner0-3.9.2.jar and choose classifier -> upload trained model