Our components are organized as follows:

* Root
  * App
      * NavBar
      * (main component goes here)
      * Footer

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
   * Home
* `/login`
   * SessionForm
* `/signup`
   * SessionForm
* `/questions/new`
   * QuestionForm
* `/questions`
   * QuestionIndex
* `/question/:questionId`
   * QuestionShow
      * AnswerIndex
         AnswerItem
* `/users/:userId`
   * UserShow
 
   

