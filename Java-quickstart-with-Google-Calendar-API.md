In the [link](https://developers.google.com/calendar/quickstart/java) you can find the quickstart guide to print the name and ID of all the account's task lists

First, the following requirements match the insturctions & orders [here](https://github.com/TechnionYP5779/team1-bot/wiki/Java-Quickstart-with-Google-Tasks)

then, the default build.gradle should contain:

`apply plugin: 'java'`
`apply plugin: 'application'`

`mainClassName = 'CalendarQuickstart'`
`sourceCompatibility = 1.8`
`targetCompatibility = 1.8`
`version = '1.0'`

`repositories {`
    `mavenCentral()`
`}`

`dependencies {`
    `compile 'com.google.api-client:google-api-client:1.23.0'`
    `compile 'com.google.oauth-client:google-oauth-client-jetty:1.23.0'`
    `compile 'com.google.apis:google-api-services-calendar:v3-rev305-1.23.0'`
`}`

afterwards, as stated in the link the calenndarrs are accesable by including:
`import com.google.api.client.auth.oauth2.Credential;`
`import com.google.api.client.extensions.java6.auth.oauth2.AuthorizationCodeInstalledApp;`
`import com.google.api.client.extensions.jetty.auth.oauth2.LocalServerReceiver;`
`import com.google.api.client.googleapis.auth.oauth2.GoogleAuthorizationCodeFlow;`
`import com.google.api.client.googleapis.auth.oauth2.GoogleClientSecrets;`
`import com.google.api.client.googleapis.javanet.GoogleNetHttpTransport;`
`import com.google.api.client.http.javanet.NetHttpTransport;`
`import com.google.api.client.json.JsonFactory;`
`import com.google.api.client.json.jackson2.JacksonFactory;`
`import com.google.api.client.util.DateTime;`
`import com.google.api.client.util.store.FileDataStoreFactory;`
`import com.google.api.services.calendar.Calendar;`
`import com.google.api.services.calendar.CalendarScopes;`
`import com.google.api.services.calendar.model.Event;`
`import com.google.api.services.calendar.model.Events;`
and usage examples are found in the link above. to build & run execute: `gradle -q run`