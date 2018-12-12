# Setting up your computer for local testing of the azure function

## Before you start
As discussed in the meeting i am writing this guide inorder to explain how to test your azure function intent handler locally. First, if you didnt set up eclipse integration with azure, it is neacesery to do that before continuing with this guide, please refer to the following link for more info about setting up azure with eclipse: [https://github.com/TechnionYP5779/team1-bot/issues/1](https://github.com/TechnionYP5779/team1-bot/issues/1).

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

![pic1](https://user-images.githubusercontent.com/44427296/49904026-a05cdc80-fe71-11e8-928a-8661c8d3fbc6.png)

Next click "environment variables":

![pic2](https://user-images.githubusercontent.com/44427296/49904033-a18e0980-fe71-11e8-86ff-6f970b7b96b2.png)

If at this point you already see a variable named JAVA_HOME and its set to the jdk directory, skip to Step 3.
Now this window should open, click on "new":

![pic3](https://user-images.githubusercontent.com/44427296/49904034-a357cd00-fe71-11e8-8709-5634b460b523.png)

### Step 2: Set the JAVA_HOME environment variable to contain the path to the jdk 1.8 directory
For the name fill out "JAVA_HOME", and for the value enter the path to you jdk directory:

![pic5](https://user-images.githubusercontent.com/44427296/49904036-a652bd80-fe71-11e8-8077-b58b416e4930.png)

And Click "accept".
Your environment variables list should now contain an entry named JAVA_HOME:

![pic6](https://user-images.githubusercontent.com/44427296/49904040-a81c8100-fe71-11e8-8599-5591115c8387.png)


### Step 3: Check that JAVA_HOME was set correctly
You do this by running the following command from your command line:
java -version
The output should be this:

![pic7](https://user-images.githubusercontent.com/44427296/49904043-abb00800-fe71-11e8-8c48-0ac4cf7b1406.png)


### Step 4: Install Postman
Download the Postman installer from: [https://www.getpostman.com/](https://www.getpostman.com/)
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

![pic4](https://user-images.githubusercontent.com/44427296/49904064-b9fe2400-fe71-11e8-90d3-e66a6a7ebc76.png)

Now you just have to generate the request using Postman. Start Postman and close this screen:

![pic8](https://user-images.githubusercontent.com/44427296/49904047-ad79cb80-fe71-11e8-974a-7cee54a282f8.png)

Set you new request to be a POST request and enter the url of the local function as the destination:

![pic9](https://user-images.githubusercontent.com/44427296/49904050-b074bc00-fe71-11e8-9193-f7cb1768b086.png)

Set the Header section as shown here:

![pic10](https://user-images.githubusercontent.com/44427296/49904055-b36fac80-fe71-11e8-9afe-3643e9aa6cd0.png)

Lastly, set the body as the JSON you extracted from DialogFlow:

![pic11](https://user-images.githubusercontent.com/44427296/49904058-b5d20680-fe71-11e8-9915-d2d935771f7d.png)

And click "Send".

AND YOU ARE DONE!
You should be able to see the response if you scroll down in the Postman window.
Also be sure to watch the logs of your local function for any exceptions or errors.

## Troubleshooting:
### Running java -version didnt return the desired output:
This is most probably a result of not setting up the JAVA_HOME environment variable correctly.
Check again that its set to the root of the jdk 1.8 directory.

If you have any other problems please consult Itamar for further help.


