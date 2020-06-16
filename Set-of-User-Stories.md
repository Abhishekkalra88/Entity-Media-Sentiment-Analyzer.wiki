User Story Title: Search Query Input User Interface(Web based)
Priority: [High]
Level of Effort (LOE) Estimate: [TBD]

The user (compliance investigations team) should be able to access the Entity media sentiment analyzer application via a web url . They should be able to submit their queries using a webpage.

Acceptance Criterion:
Input:

***********************************************************************************************************************
User Story Title: Input Information Ingestor and Webpage Extractor
Priority: Medium
Level of Effort (LOE): 
Estimate: [TBD]

The users should be able to submit the entity information using an interface hosted as a web service. The requisite entity information should be collected using the web page interface, searched on the web using the user defined parameters and parsed from web-pages.

Acceptance Criterion:
Input:
Search parameters (entered by the user in web interface)

Output:
The user should be able to submit a query to the application through a web interface and the same should be used to deduce results. 
**************************************************************************************************************************
User Story Title: Hosting the Entity Media Analyzer on Cloud Server
Priority: [High]
Level of Effort (LOE) Estimate: [High]

As the developers of the application, we wish to host the application on a cloud server to allow for scalability and ease of availability. The could server of choice is Amazon web services.

Acceptance Criterion:

Input:
The implementer needs to set up account, satisfy all dependencies and host the application on the server.

Output:
Application hosted on the cloud server should be accessible via web URL allowing for submitting input entities using a landing web-page and return results via a result template. The application should be available around the clock and allow for concurrent user access.
**************************************************************************************************************************
User Story Title: Sentiment Classifier Bench-marking
Priority: Optional
Level of Effort (LOE): High
Estimate:

As the developer of the application, we wish to benchmark the performance of commonly available sentiment classifiers such as NLTK's Vader, Naive Bayes amongst others. Further, we wish to incorporate Anti Money Laundering (AML) , TF (Terrorist Financing) and Anti Bribery Corruption(ABC) keywords to broaden the definition of a negative sentiment The accuracy of the classifier to correctly classify the sentiment would help increase the application efficacy.

Acceptance Criterion:
Input:

1)Available sentiment corpora such as NLTK's movie review repository for training the classifier.
2) Refine classifier performance by including Anti Money Laundering (AML) , TF (Terrorist Financing) and Anti Bribery Corruption(ABC) keywords.
3) Research the commonly available and used classifiers.

Output:
Performance bench-marking by comparing precision, recall and F1 weighted scores across the classifiers.
**************************************************************************************************************************


