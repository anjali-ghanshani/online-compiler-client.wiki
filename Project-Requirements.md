## Requirements breakdown:

- [x]  An Application to test users’ programming knowledge
- [x]  A web app
- [x]  Use Vue 3
- [x]  A problem bank of at least 10 programming questions
- [x]  5 test cases to validate each answer
- [x]  The app will display five random programming problems one by one from the problem bank
- [x]  Display a detailed result page showing what test cases their program passed and failed 
    - We have got all the data, can show even the table but it wasn't going with the UI that I chose
    - Took the liberty to just show how many passed out of 25 tests (5 questions x 5 test cases for each) on summary screen.
    - Additionally, we're displaying How many tests passed for each question when the user is trying out the quiz

- [x]   Integrate an editor that allows users to type and test their programs
    - Using CodeMirror library to create text area for users to write their tests.

- [ ]   Integrate JDoodle's Websocket APIs into the editor, so users can test their programs before submitting 
    - Used REST API for testing the programs instead

- [x]  Once the user submits all their answers, use JDoodle's REST API to validate each answer against the test cases and display the results

- [x]  Gamification into the UI to make the problem-solving process more engaging
    - A consistent UI
    - Animated theme
    - Test cases result at each question
    - Progress bar

- [ ]  Additional features
    - Create an expressive mascot that reactes based on the each question's results
    - Login and Saving the results: Would have loved to do it, but ran out of time. I see that jDoodle is using Firestore, I was think of using the same to store the data.

- [x]  Documentation: Design decisions
- [x]  Documentation: Alternative approaches considered
- [x]  Documentation: Technical challenges encountered during development
- [x]  Documentation: Additional features that would enhance the user experience