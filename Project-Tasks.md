# Approach to working on Project 

Analyse the problem statement: Think about what do we want to achieve with your project. and what functionalities do we want to build.

### Approach:
- Don't go for perfection the first time
- Start small
- Go step by step
- One thing at a time
- And gradually make the way toward perfection

## Identify the tasks:

- Need an application that can test user's programming level
    - Need to create a quiz for that
        -  Quiz will have the:
            - Questions
            - Solutions
            - Tests
            - Result/Summary of Quiz
        - To execute the solution, use compiler APIs
            - For interactive code execution webSockets should be used
            - For validating the solution pre-defined tests should run using REST API
        - Persist solution somewhere

## Create tasks and order them from MVP to Good to have

- Re-visit some existing platforms such as CodeChef, Leetcode, JDoodle etc for ideas
- Took help of Github project to keep track of tasks and changes
- Create Wireframe for the application
- Explore jDoodle APIs and read the documentation
- Play around with jDoodle APIs in Javascript
- Explore Vue 3
- Create the initial application the simplest way, using CDN
- Take code script from the user and use that to execute on compiler API
- Create dummy questions and their test and show them in the application
- Create a quiz out of the imported question and execute them one by one using compiler API
- As soon as the application starts working, re-create it using Vue3 cli
- When code is executing using API, the state of their result should be stored and should be in sync
- Create UI theme for the application
- Try out color schemes, iterate, and choose whichever looks the best
- Deploy the application on a server
- Continuous Deployments on Vercel

### - Test the quiz, identify the issue and iterate
