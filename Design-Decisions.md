# Design Decisions:

## Start with Vue CDN:
- First start the easiest way to create an application in Vue 3, using CDN
    - Created a bare minimum application in Vue 3 using Options API(CDN) while relying mostly on pure javascript
- Meanwhile Familiarise with concepts with Vue such as State management, prop drilling, lifting states, and sharing them using emits and props

After that, I recreated the application using Vue 3 Composition API

## Use Judge0 for local executions
- I knew that I'd have to run the API a lot, and since I was making 25 API calls in one quiz test,
 I'd reach 200 API requests really quickly, Search for a docker-based compiler API, found judge0 and ran it on another system. It also increase my feedback cycle since there was minimal network latency. 

## Use CodeMirror as Online Text Editor for quiz:
- CodeMirror is a lightweight with decent community adaption. It had better documentation than the others and looked easy to integrate. There were other nice alternatives as well, such as Monaco editor (VS code) and Ace.

- Ace: It looks like Ace is on par with CodeMirror, lightweight and well documented, however observed that more major companies have opted for CodeMirror. 

- Monaco: The VS Code UI library; absolutely Gorgeous, Powerful tool, but can be quite heavy for a web application if not optimised properly which takes time.

## No UI library, just CSS
- Using UI library would have been convenient but it is not as lightweight as CSS. I would have considered using Ui library for a much more complex application.

## QuestionBank is the Object Model:
- Tried to keep the overhead as low as possible, Using state Management would have taken more time to learn and implement, so I organised the questionBank such as it can represent a database schema that I can use as a ref and keep updating value into it. In my opinition, this turned out to be a good choice.

`src/data/questionBank.js`
```
const questionBank: {
    id: number;
    question: string;
    input_format: string;
    output_format: string;
    testcase: {
        input: string;
        output: string;
        testResult: null;
    }[];
}[]
```

## Language code has some extra data
- JDoodle uses `language_code` to identify the language, while judge0 uses `id`, there was languageMetadata was created to map both of them together so that User's code can be executed on both JDoodle as well as Judge0 APIs.  

`src/data/questionBank.js`
```
const languageMetadata: {
    id: number;
    name: string;
    language_code: string;
    version_index: number;
}[]
```

## Use Vercel to deploy the application
- I have used vercel before, it is easy to use, and integration with Github is smooth. It also provides a Previews application for git branches so that you can test your changes before they get merged to master and deployed on production.

## Not using JDoodle's WebSocket APIs
 
 Interactive code execution did look amazing, I had to deprioritise integrating websockets.

 Why de-prioritize websockets API integration?
 
 - Didn't have prior knowledge of WebSockets and I was repeatedly running into rabbit-hole while playing with it. I'll have to go through Websockets and try again. 
 
 - Issues:
    - while trying to get token using `/auth-token` route `clientID` and `ClientSecert` kept on expiring intermittently
    - localhost was blocked on CORS so had to use a proxy, and the proxy wasn't stable either and it could have been the issue. (I'm not too sure about this, I'll have to investigate more.)
