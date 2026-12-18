# Quiz Game

A True/False mythology quiz for the terminal, built with a small object-oriented design: a `Question` model, a `QuizBrain` that runs the game and tracks the score, and a question bank in `data.py`.

![Quiz Game running in a terminal](docs/demo.png)

## Run it

```bash
python main.py
```

Python 3.8+, no dependencies.

## Structure

```
main.py            builds the question bank and runs the quiz
quiz_brain.py      asks questions, checks answers, keeps score
question_model.py  Question(text, answer)
data.py            the question bank (Open Trivia DB format)
logo.py            ASCII title
```

## Credits

Based on [MetinKagit/QuizGame](https://github.com/MetinKagit/QuizGame).
