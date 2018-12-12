# Setting up your computer for local testing of the azure function

## Before you start
As discussed in the meeting i am writing this guide inorder to explain how to test your azure function intent handler locally. First, if you didnt set up eclipse integration with azure, it is neacesery to do that before continuing with this guide, please refer to the following link for more info about setting up azure with eclipse: [Insert setup guide link].
This guide assumes these assumptions:
* You have JDK 1.8 installed
* You are using eclipse
* Your eclipse is using Java 8
* You completed the guide mentioned above

## Rough steps
* Create a JAVA_HOME environment variable (skip this if its already created)
* Set the JAVA_HOME environment variable to contain the path to the jdk 1.8 directory.
* Check that JAVA_HOME was set correctly.
* Install Postman.
* Run the "package" maven goal
* Run your code locally.
* Create a request for the local test.
* Send the request and see the results.
* Optional: Setup maven command line support [Insert other guide link]
 As experienced by me, running the application locally ,using maven on the command line makes troubleshooting easier.


## Detailed instructions:
### Step 1: Create a JAVA_HOME environment variable
first access your computer's environment variables panel by searching "environment" on the windows search function:
[Insert pic1 here]
Next click "environment variables":
[Insert pic2 here]
If at this point you already see a variable named JAVA_HOME and its set to the jdk directory, skip to Step 3.
Now this window should open, click on "new":
[Insert pic3 here]
### Step 2: Set the JAVA_HOME environment variable to contain the path to the jdk 1.8 directory
For the name fill out "JAVA_HOME", and for the value enter the path to you jdk directory:
[Insert pic5 here]
And Click "accept".
Your environment variables list should now contain an entry named JAVA_HOME:
[Insert pic6 here]

### Step 3: Check that JAVA_HOME was set correctly
You do this by running the following command from your command line:
java -version
The output should be this:
[Insert pic7 here]

### Step 4: Install Postman
Download the Postman installer from: [Insert Postman link]
Once the download is done install Postman.

### Step 5: Run the "package" maven goal
Run the following maven goal in eclipse (like in the initial guide) or in the command line (if you have setup maven on the command line):
package
Wait for it to finish.

### Step 6: Run your code locally.
Running the code locally should be done using the following maven goal:
azure-functions:run
Wait some time until you see the local url (e.g. http://localhost:7071/api/CoolFunc) 


### Step 7: Create a request for the local test using postman.
First we need to generate the json that will be recived by the local function.
The easiest way to do that is go to Dialogflow, generate an intent for the function you want to test and set it to be handeled by a webhook.
once that is done run the intent and wait for it to time out or fail.
Now access the diagnostic info and copy the json from the "Fulfilment Request" segment:
[Insert pic4 here]
Now you just have to generate the request using Postman. Start Postman and close this screen:
[Insert pic8 here]
Set you new request to be a POST request and enter the url of the local function as the destination:
[Insert pic9 here]
Set the Header section as shown here:
[Insert pic10 here]
Lastly, set the body as the JSON you extracted from DialogFlow:
[Insert pic11 here]
And click "Send".

AND YOU ARE DONE!
You should be able to see the response if you scroll down in the Postman window.
Also be sure to watch the logs of your local function for any exceptions or errors.

## Troubleshooting:
### Running java -version didnt return the desired output:
This is most probably a result of not setting up the JAVA_HOME environment variable correctly.
Check again that its set to the root of the jdk 1.8 directory.

If you have any other problems please consult Itamar for further help.


