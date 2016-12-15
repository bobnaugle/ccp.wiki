This is a simple application that was created to learn how to use Google cloud.  It is not production quality code.  The application has three deployments.
* Mongodb - Used to store json documents for credit card transactions
* cpp - Endpoint that accepts json data for new credit card transactions and stores it in Mongoldb.  There can be many instances of this application.
* cpp-batch - Periodically process all unsettled transactions in Mongodb and marks them as settled.  There should be only one instance of this application.

