## Incentive
From my experience using maven via the command line (and not from within eclipse) generally has less problems and saves us unnecessary troubleshooting

### **WARNING**
This guide involves changing the PATH environment variable which is important for many apps in your computer.
Please follow the guide by the word and try not to make any unnecessary changes to the PATH variable.

## Rough steps
* Download maven and save it somewhere.
* Add the path to maven's bin to the PATH environment variable
* Check That you set Maven correctly

## Detailed instructions:
### Step 1: Download maven and save it somewhere.
Download the maven executable zip from the following link: [https://maven.apache.org/download.cgi](https://maven.apache.org/download.cgi)

![cake](https://user-images.githubusercontent.com/44427296/49905358-0c414400-fe76-11e8-9e70-43170325126f.png)

Extract the downloaded zip somewhere on your computer (e.g. C:\Program Files\apache-maven-3.6.0).

### Step 2: Add the path to maven's bin to the PATH environment variable
Search for "environment" in window's search bar:

![pic1](https://user-images.githubusercontent.com/44427296/49904902-6fca7200-fe74-11e8-93e3-6c75162df5c5.png)

Click environment variables:

![pic2](https://user-images.githubusercontent.com/44427296/49904901-6fca7200-fe74-11e8-96df-ce7432b4cee0.png)

Highlight the PATH entry in the environment variables list and click "edit":

![pic12](https://user-images.githubusercontent.com/44427296/49904912-7c4eca80-fe74-11e8-9480-c47fa3a9db19.png)

Click "new" and then "navigate":

![pic13](https://user-images.githubusercontent.com/44427296/49904919-84a70580-fe74-11e8-941b-c6ca91b9b1fd.png)

Navigate to the bin folder inside the maven folder you extracted earlier and click "Done".

### Step 3: Check That you set Maven correctly
Open a command line terminal, and enter:
mvn
You should expect output similar to this:

![image](https://user-images.githubusercontent.com/44427296/49905032-f1ba9b00-fe74-11e8-89d3-d19bcc310900.png)

In case you don't see this input, check again that you changed the PATH variable as explained above. 



