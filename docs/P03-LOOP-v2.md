# Project 03 - LOOP (Live Object-Oriented Playground)

Last updated: 6 November 2026

Duration: 3 - 4 October 2026

Source code: [github.com/Asorajx/LOOP](https://github.com/Asorajx/LOOP)

## 1. Overview

LOOP (Live Object-Oriented Playground) is an interactive Python OOP visualizer designed to make object-oriented programming concepts easier to understand through visual execution.

It uses three scenarios: Cybersecurity, Library, and Smart Home, where users can interact with different objects and methods. As Python methods execute, LOOP visually shows method calls, object interactions, state changes, inheritance, and the corresponding source code step by step.

### 1.1 Problem

Python source code shows what a class defines, but not what happens when it runs: which object calls a method, how objects pass work to each other, or how their attributes change.

A debugger can show this line by line, as variables and a call stack, but it does not relate what it shows to concepts such as inheritance or encapsulation.

### 1.2 Solution

LOOP runs each action as real Python code, records what happened, and plays it back step by step in the browser. Source highlighting, animated circuits, object indicators and a Terminal explain each step.

All scenarios are simulations and do not interact with real-world systems.

### 1.3 Goals

- Show Python OOP concepts visually as the code runs
- Clearly distinguish classes from object instances
- Show method calls and object interactions during execution
- Demonstrate encapsulation, inheritance, composition, abstraction, and polymorphism
- Keep Python as the source of truth for simulation state
- Let users run, pause and step through each action at their own pace
- Support different scenarios that demonstrate OOP concepts in various contexts

### 1.4 Key Features

| Feature | Description |
|---|---|
| Scenarios | Three interactive scenarios: Cybersecurity, Library and Smart Home. |
| Real Python Execution | Each action runs real Python methods, and the page plays back what happened. |
| Code Visualization | Source highlighting, animated circuits and object indicators show the code as it runs. |
| Terminal | Step-by-step Story, Code, Concept and Changed explanations. |
| Playback Controls | Step through, pause, replay and reset an action. |
| OOP Fundamentals | Expandable explanations of nine OOP concepts, with examples from the scenarios. |
| Themes & Accessibility | Light and dark themes, responsive layouts, keyboard navigation and reduced-motion support. |

## 2. Scope

The current implementation does not provide:

- Interaction with real-world systems or external devices
- User-written Python code or custom scenarios
- Full Python debugging or interpreter-level tracing
- User accounts, authentication, or progress tracking
- Database storage or persistent simulation states
- Multiplayer or collaborative features
- AI or machine learning
- Game mechanics such as scores or win/loss conditions

## 3. Requirements

### 3.1 Functional Requirements

| ID | Requirement |
|---|---|
| FR-01 | Switch between the Cybersecurity, Library and Smart Home scenarios. |
| FR-02 | Select predefined Python methods to run actions. |
| FR-03 | Run the selected action as real Python methods through FastAPI. |
| FR-04 | Show the actual Python source code for each scenario. |
| FR-05 | Visually distinguish executing, waiting, previously executed and unrelated code. |
| FR-06 | Show method calls, inheritance and property access as animated circuits. |
| FR-07 | Highlight a method's connected circuits on hover, without running code. |
| FR-08 | Show object instances separately from their classes, with indicators of their current state. |
| FR-09 | Show changes to object attributes during execution. |
| FR-10 | Show execution history, code explanations and the relevant OOP concepts in the Terminal. |
| FR-11 | Play, pause, step forward, step backward, replay and reset an execution. |
| FR-12 | Follow executing code with automatic scrolling, with an option to turn it off. |
| FR-13 | Keep a compact Terminal in view when the main Terminal scrolls out of view. |
| FR-14 | Toggle source line numbers, switch themes, and show a legend of the visual indicators. |
| FR-15 | Expand an OOP concept to show its explanation and an example from LOOP, with navigation between concepts. |
| FR-16 | Reflect the actual result in Terminal explanations and action summaries, for both successful and unsuccessful actions. |
| FR-17 | Keep a separate simulation state for each browser session between actions, until Reset or one hour without use. |

### 3.2 Non-Functional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-01 | Safety | The simulations never interact with real-world systems or external devices. |
| NFR-02 | Simplicity | Clear labels, intuitive controls and short explanations. |
| NFR-03 | Readability | Source code, visual indicators and explanations are easy to read in both themes. |
| NFR-04 | Accuracy | Visualized execution and object states reflect the actual Python simulation. |
| NFR-05 | Performance | Animations, playback and scrolling run smoothly without unnecessary delays. |
| NFR-06 | Responsiveness | The interface adapts to desktop and mobile screen sizes. |
| NFR-07 | Accessibility | Keyboard navigation, and reduced motion when the system asks for it. |
| NFR-08 | Maintainability | Python logic, JavaScript behaviour and CSS styling are kept separate. |
| NFR-09 | Extensibility | New scenarios can be added as separate Python modules without changing the playground. |
| NFR-10 | Local Execution | Runs locally with Python and two commands. |

## 4. Setup & Design

### 4.1 Technology Stack

| Technology | Purpose |
|---|---|
| Python | OOP classes, simulation logic, object states, and execution tracing |
| FastAPI | Connects the Python backend to the browser |
| HTML | Structure of the interface |
| CSS | Layout, themes, highlighting, and animations |
| JavaScript | User interactions, playback, circuits, and source-code visualization |

### 4.2 System Architecture

LOOP separates Python execution from the browser visualization.

The main execution flow is: Python Scenario → Execution Tracer → FastAPI → JavaScript Playback → Browser Visualization

- Python contains the actual object states and methods.
- The execution tracer records method calls, executed lines, and state changes.
- FastAPI sends the execution data to the frontend.
- JavaScript uses this data to update the source-code highlighting, circuits, object indicators, and Terminal.

### 4.3 Design Decisions

- Python as the source of truth: Object states and execution results come from real Python methods rather than frontend simulations.
- Real execution tracing: The tracer records actual Python source lines and method calls.
- Shared visualization system: All scenarios use the same playback, highlighting, circuit, and Terminal components.
- Separate classes and objects: The interface displays Python classes alongside their object instances.
- Consistent circuit colours: Blue represents normal method calls, purple represents `super()` calls, and amber dashed lines represent property access.
- Extensible scenarios: New scenarios can be added through separate Python modules while reusing the existing frontend.

### 4.4 Installation & Usage

LOOP runs in the browser at [loop-duzg.onrender.com](https://loop-duzg.onrender.com/), with nothing to install. The free hosting service may take a short time to wake up on the first load.

To run it from source, you need Python 3.11 or newer. Run `python -m pip install -r requirements.txt`, then `python -m uvicorn api:app --reload`, and open `http://127.0.0.1:8000` in a browser.

To run the automated tests, install the development dependencies with `python -m pip install -r requirements-dev.txt`, then run `python -m pytest`.

### 4.5 Main OOP Design

Each scenario uses different Python classes to demonstrate OOP concepts.

| Scenario | Main Classes | Purpose |
|---|---|---|
| Cybersecurity | Attacker, Attack, MalwareAttack, RansomwareAttack, InterceptAttack, Device, Connection, Victim | Demonstrates attack and recovery actions, inheritance, abstraction, and polymorphism. |
| Library | Member, Library, Book | Demonstrates object interactions, object references, properties, and encapsulation. |
| Smart Home | Resident, HomeHub, SmartDevice, Light, Fan, Thermostat, DoorLock | Demonstrates method delegation, inheritance, overriding, and polymorphism. |

LOOP also uses shared backend components:

| Component | Purpose |
|---|---|
| Tracer | Records method calls, executed source lines, and object state changes. |
| Scenario Manager | Loads scenarios, executes selected actions, and prepares data for the frontend. |
| Source Reader | Retrieves actual Python source code, class information, and line numbers. |

### 4.6 OOP Relationships

LOOP demonstrates several OOP concepts through the three scenarios:

- Encapsulation: Objects manage their own attributes through methods.
- Abstraction: The abstract `Attack` class defines a common `execute()` method.
- Inheritance: Classes such as `RansomwareAttack` and `Light` inherit from parent classes.
- Method overriding: Child classes provide their own implementations of inherited methods.
- Polymorphism: Different objects respond to the same method call using their own implementations.
- `super()`: Child methods reuse behaviour defined in their parent classes.
- Object relationships: Objects store references to and interact with other objects.
- Properties: The `@property` decorator provides controlled access to calculated values.
- These concepts are demonstrated through actual Python execution rather than predefined visual animations alone.

### 4.7 Execution Flow

When a user selects an executable method:

1. JavaScript sends the selected action and target to FastAPI.
1. FastAPI runs the corresponding Python method.
1. The tracer records the executed lines, method calls, and object state changes.
1. The backend returns the recorded execution steps to the browser.
1. JavaScript plays the steps in sequence.
1. The source code, circuits, and object indicators update to reflect each step.
1. The Terminal explains what happened and the OOP concepts involved.

Users can control the playback using Previous, Next, Play, Pause, Replay, and Reset.

Automatic scrolling can follow the executing code, while a compact sticky Terminal keeps the explanations visible when the original Terminal is out of view.

### 4.8 Scenario Design

LOOP currently includes three scenarios:

Cybersecurity

- Simulates fictional attacks and recovery actions involving devices and connections.
- Demonstrates abstraction, inheritance, method overriding, super(), and polymorphism.

Library

- Simulates borrowing, returning, renewing, and checking books.
- Demonstrates object references, method delegation, properties, and encapsulation.

Smart Home

- Simulates controlling lights, fans, thermostats, and door locks through a home hub.
- Demonstrates inheritance, method overriding, polymorphism, and controlled state changes.

Each scenario defines its own classes, objects, available actions, and Terminal explanations.

All scenarios use the same execution tracer and visualization system, allowing new scenarios to be added without rebuilding the playground.

### 4.9 Interactive OOP Fundamentals

LOOP includes an interactive Fundamentals section introducing nine OOP concepts: Classes and Objects, Attributes, Properties, Methods, Inheritance, Encapsulation, Polymorphism, Abstraction, and Object Relationships.

Each concept initially displays a short description. Selecting a concept expands it into a focused view containing:

- A beginner-friendly explanation.
- An example from LOOP's scenarios.
- A link to the relevant Python documentation.
- Previous, Next, and Collapse controls.

The selected concept grows into the expanded view through a smooth transition, while other concepts are temporarily hidden.

Users can return to the overview by collapsing the concept, clicking outside, or pressing Escape when appropriate.

The design retains the website's flat layout and supports smaller screens, keyboard navigation, and reduced-motion preferences.

## 5. Methodology

LOOP was built in two versions. The first version, in October, was a guided website where animations showed OOP ideas alongside the scenario code.

The second version, in November, rebuilt LOOP as a code-first playground. Python now runs each action for real, a tracer records what happens, and the browser plays the recorded steps back. Once the shared playback, circuits and Terminal worked for the Cybersecurity scenario, the Library and Smart Home scenarios were added as separate folders without changing the playground.

## 6. Testing & Findings

Features were tested by hand in the browser. The results, with screenshots referenced as Figures, are in [P03v2-test-results.pdf](P03v2-test-results.pdf).

LOOP also has 59 automated pytest tests in [tests](../tests), covering each scenario, the tracer, the action summaries, story coverage and the frontend files.

## 7. Limitations & Risks

- The scenarios are simplified examples and may not fully represent real-world systems.
- Users can only execute predefined actions and cannot write or run their own Python code.
- LOOP focuses on selected OOP concepts rather than covering all Python features.
- The execution tracer records relevant Python events rather than providing full interpreter-level debugging.
- Python actions execute before the browser plays back the recorded steps, so animation timing does not represent actual execution speed.
- Complex method relationships and multiple visual indicators may be difficult for beginners to follow.
- Long classes and frequent automatic scrolling may make execution harder to follow, especially on smaller screens.
- The frontend must remain synchronized with the recorded Python execution and object states.
- The interface and explanations may need further refinement based on user feedback.

## 8. Challenges

| Challenge | How it was handled |
|---|---|
| Frontend animations were initially separate from the real Python simulation. | FastAPI endpoints and execution tracing were used so the interface follows actual Python execution events. |
| Keeping playback controls synchronized with execution events was difficult. | Playback state was centralized so Previous, Next, Play, Pause, and Replay use the same recorded event sequence. |
| Previous playback did not restore source-code highlighting and scrolling correctly. | Playback reconstruction and scrolling logic were improved to follow the selected execution step. |
| Reset stopped working correctly during playback development. | Reset was reconnected to the backend endpoint, with playback and interface states cleared before rebuilding the simulation. |
| Supporting multiple scenarios without duplicating the visualization logic was challenging. | A shared execution and visualization system was developed so all three scenarios use the same playback, circuits, and Terminal components. |
| It was difficult to distinguish classes from object instances and identify which object was affected. | Object-instance indicators were added, and state-change effects were applied to individual objects instead of entire panels. |
| Inherited method calls using super() were difficult to understand visually. | Parent-method calls were represented through dedicated circuit connections and explained in the Terminal. |
| Multiple method relationships caused circuits to overlap, making them difficult to follow. | Circuit paths were separated where necessary, with consistent colours and line styles for different relationship types. |
| Too many colours and highlighting effects made execution confusing. | Code highlighting was simplified into four states, while circuit colours were separated from actor colours. |
| Code highlighting had inconsistent readability between light and dark modes. | Theme-specific contrast and opacity values were used to keep active code clear and unrelated code readable. |
| Long source-code sections made it difficult to view the executing code and Terminal explanations together. | Automatic scrolling and a compact sticky Terminal were introduced, with manual scrolling taking priority when users want to explore independently. |
| The original JavaScript and CSS files became too large to maintain easily. | They were divided into smaller files based on responsibilities such as playback, circuits, source-code display, panels, and scrolling. |

## 9. Lessons Learned

- Drive visualizations from real execution, not imitation. Animations that only imitate the code drift away from it, while replaying what Python actually did keeps them accurate.
- Build one shared system before adding variations. One playback system for every scenario made new scenarios cheap to add, while separate logic for each would have multiplied every fix.
- Use fewer visual signals, consistently. More colours and effects made execution harder to follow, while fewer highlight states explained more.
- Split large files by responsibility early. The JavaScript and CSS files became hard to change before they were divided.

## 10. Future Improvements

- **Content**
  - Add more interactive scenarios to show OOP concepts in different contexts.
  - Introduce optional guided lessons for beginners.
- **Explanations**
  - Link Terminal OOP concept labels directly to their expanded Fundamentals explanations.
  - Gather user feedback to improve the clarity of stories, explanations, and visualizations.
- **Accessibility & Layout**
  - Improve accessibility, particularly screen-reader navigation.
  - Refine mobile layouts and scrolling behaviour further.
