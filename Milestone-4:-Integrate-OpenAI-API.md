## Objective:

Connect the app to OpenAI GPT-4 to handle user input and generate chatbot responses.

## Tasks:

1. **Obtain OpenAI API Key**
* Create an OPENAI_API_KEY

2. **Create Backend API Endpoint**
We use [AWS Lambda](https://docs.aws.amazon.com/lambda/) or [Firebase Cloud Functions](https://firebase.google.com/docs/functions).

`Firebase Cloud Functions might be a better option since it already integrates directly with our Firestore database and Firebase Authentication`. Consider these tutorials on how to setup `Firebase Cloud Functions` with the `OpenAI` API.

* [Tutorial 0](https://medium.com/firebase-developers/mastering-firebase-cloud-functions-and-openai-in-a-react-app-a-step-by-step-guide-1dfa58176009)
* [Tutorial 1](https://medium.com/@makiex/how-to-safely-use-openai-in-your-app-with-firebase-cloud-functions-10a55ba95d11)

3. **Frontend Integration**
Call the generated API Endpoint from a React front-end:
* Authenticate the request
* Pass the user query
* Format response using the [react-markdown](https://www.npmjs.com/package/react-markdown) javascript library.

## Result:
Users should be able to perform the following tasks using the API Endpoint:

1. Send a query,
2. Receive a response,
3. See the formatted response from the LLM.

## Stretch Goals:

* Real-Time response streaming from the LLM to reduce [time to first byte](https://en.wikipedia.org/wiki/Time_to_first_byte)
* Add functionality to format latex from the LLM to display any mathematical formulations.