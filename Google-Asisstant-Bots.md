Recommended Platform: Google’s Dialogflow
(previously API.ai)
https://www.dialogflow.

![](https://user-images.githubusercontent.com/37834992/48470174-61e3eb80-e7f9-11e8-8854-1fed91fb16ea.png)

useful data can also be found on https://developers.google.com/actions/assistant/responses

In this image, Dialog flow is the second column to the right.

-------------------------------------------
**User's Interaction**: Google Assistant. ( Hebrew not supported. English does )
User's talk with the assistant by saying "Hey Google, talk to BotName" and from that point, the users are feeding input into our bot.
Dialogflow also has one-click integrations to many leading messaging channels like Facebook Messenger, Line, Viber, and Telegram.

-------------------------------------------
**Intent and Entities:**
Intent contains phrases that user can say and their responses to be returned.
Training Phrases are the sentences that are used to trigger intent, training phrases can contain data that are extracted using entities

Entities are the data that is extracted from the user query

-------------------------------------------
**Integration with servers:**
Fulfillment let your agent connect with your server or cloud function
Primarily, supported with code written in Node.js. Might have support for Java and Python with open-sources and SDKs like:
https://github.com/dialogflow/fulfillment-weather-python
https://medium.com/@froger_mcs/building-google-actions-with-java-696cffedbd01