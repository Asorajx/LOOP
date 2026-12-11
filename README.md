<img src="assets/images/loop-apple-icon.png" alt="" width="64">

# LOOP - Live Object-Oriented Playground

An interactive Python OOP visualizer that uses scenario-based simulations to make object-oriented programming concepts visible during execution.

Learners read the real Python source of a scenario and click a method to run it. As the code executes, LOOP highlights each line, lights up the method calls between objects, shows how object state changes, and explains every step in plain language.

![The LOOP home page](docs/images/loop.png)

## Features

- Real Python execution, traced line by line, with the genuine source visible
- Three scenarios: Cybersecurity, Library and Smart Home
- Highlighting of the running line and of methods waiting in the call stack
- Animated circuits between methods, including `super()` calls
- A Terminal that explains each step: the story, the code and the OOP concept
- Play, Pause, Previous, Next, Replay and Reset controls

## Live demo

Use LOOP in your browser at [loop-duzg.onrender.com](https://loop-duzg.onrender.com/). The free hosting service may take a short time to wake up on the first load.

## Running from source

You'll need Python 3.11 or newer. Open a terminal in the project folder, then install the dependencies and start the app:

```bash
python -m pip install -r requirements.txt
python -m uvicorn api:app --reload
```

Open **http://127.0.0.1:8000**.

LOOP is built with Python, FastAPI, JavaScript, HTML and CSS.

## Documentation

- [Project report (V2)](docs/P03-LOOP-v2.md)
- [Test results (V2)](docs/P03v2-test-results.pdf)
- [Original report (V1)](P03-LOOP-v1.pdf)

## Feedback

Report a bug or suggest a feature on [GitHub Issues](https://github.com/Asorajx/LOOP/issues).
