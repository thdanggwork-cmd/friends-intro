# Friend Introduction

An interactive Python terminal game designed to help me break the ice with new people.

## 1. The Problem

Getting to know new people can sometimes feel awkward, especially when both sides don't know each other very well.

I wanted to create a more interactive and engaging way to break the ice and let people discover my personality, interests, and habits beforehand.

## 2. How It Works

Friend Introduction is a terminal-based interactive program that introduces me through five main menu options:

1. **Background:** Learn about my background and personal journey.
2. **Hobbies:** Explore some of my interests, including photography, cooking, and sleeping.
3. **Behaviors:** Answer interactive questions and compare responses with mine.
4. **Friend Manual:** Take a compatibility quiz and receive a score based on your answers.
5. **Goodbye:** View your completion progress and receive a personalized farewell.

Users can explore the sections in any order and revisit them anytime.

If you attempt to break the program, it will ruthlessly roast you with a random message! Please don't do that... unless you want to collect all the invalid messages!

### System Diagram

![Friend Introduction System Diagram](system-diagram.png)

[View the editable system diagram](https://lucid.app/lucidchart/03738eb4-ac8a-464e-b5ea-f7eb9b28923b/edit?invitationId=inv_01ec9650-ae6a-4883-acc3-3a68c5bc9a2b&page=0_0#)

## 3. Tech Stack

| Category | Technology |
|---|---|
| Programming Language | Python 3 |
| Libraries | `time`, `random`, `sys` |
| Interface | Terminal / Command Line |
| Development Tools | Python IDLE 3.15, Git, GitHub |
| Diagram Tool | Lucidchart |
| Data Storage | In-memory Python sets and variables; no persistent storage |

## 4. Setup and Installation

### Prerequisites

- Python 3 installed on your computer.
- Git installed on your computer.

### Clone the Repository

Open a terminal and run:

```bash
git clone https://github.com/thdanggwork-cmd/friends-intro
```

Navigate to the project folder:

```bash
cd friends-intro
```

### Run the Program

For macOS and Linux:

```bash
python3 main.py
```

For Windows:

```bash
python main.py
```

No additional Python packages are required.

## 5. Example Run

**Example Input:**

```text
Please enter your name here:
Alex

Choose what you want to know about me:

1. Background
2. Hobbies
3. Behaviors
4. Friend Manual
5. Goodbye

Option: 1
```

**Example Output:**

```text
Hello there, Alex!
My name is Dang, but you can call me Jake.

[✓] Background selected!
Loading Jake's background...
```

*Note: This is a shortened example. Actual program output includes additional messages and animations.*

## 6. Roadmap

- [x] Create an interactive terminal-based introduction.
- [x] Implement the main menu and section navigation.
- [x] Add Background, Hobbies, Behaviors, and Friend Manual sections.
- [x] Implement input validation and randomized error messages.
- [x] Add compatibility scoring.
- [x] Implement completion tracking using Python sets.
- [x] Add a personalized goodbye sequence.
- [ ] Improve visual presentation with additional colors.
- [ ] Explore a graphical user interface.
- [ ] Experiment with interactive animations using Pygame or Tkinter.

## 7. Demo

[Watch the 3–4 minute project walkthrough](https://youtu.be/ePEtnrlv9zc?si=TB8qewBPDlZoX8Xe)

## 8. Author

Created by Dang (also known as Jake).

CS 193 Final Project  
Purdue University
