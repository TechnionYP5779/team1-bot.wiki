In the [link](https://developers.google.com/tasks/quickstart/java?authuser=0) you can find the quickstart guide to print the name and ID of all the account's task lists

First, the following requirements have to be met:
- Java 7 or higher
- [Gradle 2.3 or higher](https://gradle.org/install/#manually)
- A Google account with Tasks API enabled

All of the projects' contributors have at least Java 8.
Gradle can be simply downloaded via the link, there is a step by step manual to Windows and Linux users.
When entering this link above, if the API is not enabled, a special button should appear.

Then a new project has to be created (like the guide suggests), and the file "credentials.json" can be downloaded to the project directory.

After copying the given configuration and code, run the project using the command "gradle -q run".
On the first time, you will have to log in, but then all the tasks lists are printed.

The code for each operation can be found in our repo.

