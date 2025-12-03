# Amazon Shopping Experience Survey

This project is a survey created using the [surveydown](https://surveydown.org) R package. It is designed to gather feedback on users' shopping experiences on Amazon.

## Survey Structure

The survey consists of the following sections:

1.  **Welcome Page**: Introduces the survey and its purpose.
2.  **Start Page**: Asks for the respondent's name.
3.  **Shopping Habits**: Questions about shopping frequency, preferred categories, and Prime membership.
4.  **Satisfaction & Experience**: Questions regarding overall satisfaction, delivery speed, pricing, and website usability.
5.  **Support & Feedback**: Questions about customer service interactions and suggestions for improvement.
6.  **End Page**: A thank you message upon completion.

## Key Features

-   **Interactive Navigation**: Users can navigate between pages.
-   **Dynamic Content**: The survey greets the user by name on the "Shopping Habits" page using `sd_output`.
-   **Question Types**: Utilizes multiple-choice (`mc`) and text (`text`) questions.

