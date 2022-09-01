
## Goal

to be added

## Features

to be added

## Tasks

All tasks should be recorded on [Project Board for Iteration 1](https://github.com/ku-polls-example/ku-polls/projects/1).

1. Create a task board on Github for this iteration, and enter tasks.
2. Create a polls application with `Question` and `Choice` model classes (Tutorial part 2).
3. Design the UI and navigation. 
   - home page (index) displays a list of poll questions with links to each question
   - question detail page displays poll question and list of choices with a way of selecting a choice
   - results page displays vote totals for a particular question, with navigation links
4. Implement the view for home page and start of question detail page (Tutorial part 3)
5. Implement a web form for question detail page, and back-end to handle the form submission and record a vote (Tutorial part 4)
6. Write Unit Tests (Tutorial part 5)
   - test that question is not displayed before starting date (`pub_date`)
   - test that question is displayed after the `pub_date`
   - test that index page displays correctly even if no poll questions available
   - test that "votes" are counted correctly - this is not in the tutorial
7. Add CSS styling (Tutorial part 6)
8. Add at least 2 interesting questions to the application, and delete the stupid "What's up?" question.
   - No trivial or boring questions like "*What's your favorite color?*", "*What is today?*".

## Evaluation Criteria

1. Application runs, displays list of current poll questions.
2. User can select a poll question, see a list of choices, select a choice, and submit his choice.  His selection is added to the "vote" count for the selected choice.
3. After user submits his choice, application shows vote totals for each answer to a question.
4. Application passes all unit tests.
5. All navigation links work correctly.
6. Application has some CSS styling and text is easy to read.
7. Application has at least 2 interesting questions. No dumb questions like "What's up?", "How do you feel?".
8. All code committed to Github on `iteration1` branch and merged into `master`.

## Retrospective Summary

> Review your work and what you learned about applying a process and/or technology.
>
> Summarize what you learned here. This is a reminder to yourself and an aid to other students.