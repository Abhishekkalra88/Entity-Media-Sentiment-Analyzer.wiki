Overall workflow diagram and webpage template

[Workflow Diagram](https://github.com/Abhishekkalra88/Entity-Media-Sentiment-Analyzer/blob/master/EA-workflow%20diagram%20and%20Webpage%20design.pdf)

User Story Title: Application User Input Interface (Web based)

Priority: [High]

Level of Effort (LOE):
 
Estimate: [TBD]

The user (compliance investigations team) should be able to access the Entity media sentiment analyzer application via a web url . They should be able to submit their queries using a webpage.

Acceptance Criterion:

Input: A react based user interface that provides user the ability to enter the following parameters:
1) Entity Name
2) Number of webpages to search
3) Geographic domain to search

Output:
The application should be able to take in the above listed parameters and use them for processing.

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
User story Title: Application Integration with a database

Priority : Optional

Level of Effort (LOE): 

Estimate: [TBD]

As the Data analytics engineer, we want to prepare a database to store legacy collected information.When the same focal entity name triggered then instead of scrapping again from web, collect the information from database and utilize.

Acceptance Criterion:

Input:
Output from Entity media analyzer result (above list)

Output: Store all 7 fields in database.
Database Structure :
Entity name
Web page URL
Web page content
Creation timestamp
Entity analyser sentiment (Positive / Negative)
Entity analyser sentiment score
Sentiment determined key words / phrases
Money Laundering/ Terrorist financing / Anti bribery corruption key words

**************************************************************************************************************************
User Story Title: Application Results User Interface (Web based)

Priority: Medium

Level of Effort (LOE): High

Estimate: [TBD]

The user (Compliance investigator) of the application should be able to view the results on a web-page.

Acceptance Criterion:

Input:

A web template displaying information required by a compliance investigator to make a decision about the entity.

Process: TBD

Output:

Results displayed can have the following attributes:

    a. Actual sentiment (Positive / Negative)
    b. Sentiment Score
    c. Sentiment determination key words / phrases
    d. Money laundering / Terrorist Financing / Anti-Bribery and Corruption key words.
    e. Ability for Case Narrative Generation
**************************************************************************************************************************

User Story Title: Case Narrative Generation

Priority: Medium

Level of Effort (LOE): high

Estimate:

As a user of the application, it would be beneficial to be able to generate a summary about the findings from the sentiment analysis.

Acceptance Criterion:

Input:

Entity analyser output
a. Actual sentiment (Positive / Negative)
b. Sentiment Score
c. Sentiment determination key words / phrases
d. Money laundering / Terrorist Financing / Anti-Bribery and Corruption key words.

Process:

Identify the focal entity name from Transaction monitoring case (Excel spreadsheet)
Web scraping and collect entity profile such as nature of work, branches, head quarters, product and services, etc.,
Collect the basic information from system generated cases such as Focal entity name, Transaction coverage period, value of the total transaction, Detection scenario etc..,
Consolidate all above three bullet point and create the case narrative.

Output:

Attached the template
[Case Narrative Template](https://github.com/Abhishekkalra88/Entity-Media-Sentiment-Analyzer/blob/master/Case%20Narrative%20Template.docx)