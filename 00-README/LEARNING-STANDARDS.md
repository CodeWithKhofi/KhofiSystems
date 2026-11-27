# How I Learn and Document Things Here

This is my engineering notebook. I use it to understand concepts properly, practise them, make mistakes, and keep track of what I learn. I don't want this repo to become a collection of code I copied from somewhere without knowing how it works.

I'm still learning, so my notes don't have to sound like a textbook. They should sound like me explaining what I have understood to another developer — clearly and honestly.

## How I approach a new topic

When I start something new, I try to:

1. Understand the problem first. What are we trying to solve, and why does it matter?
2. Break the idea down and make sure I understand the important terms.
3. Work through a small example before jumping into a big implementation.
4. Write the code or build the experiment myself as much as I can.
5. Test it, change things, and see what happens when something goes wrong.
6. Write down what I learned, what confused me, and what I still need to figure out.

I won't pretend I understand something just because the code runs. If I used a reference, followed a guide, or got help, I can mention that too. The important thing is that I take time to understand the result.

## For Data Structures and Algorithms

When I study a problem or a pattern, I want to be able to explain:

- What problem does it solve?
- How do I recognise when it might be useful?
- What's the idea behind the solution?
- Can I walk through an example without skipping steps?
- What's the time and space complexity, and why?
- What edge cases or mistakes should I watch out for?

I'll include implementations and tests where they make sense. I want to understand the reasoning, not just memorise solutions.

## For System Design

When I work on a design, I'll write down:

- What the system is supposed to do.
- The assumptions I'm making, including how much traffic or data I expect.
- How the main parts communicate.
- How data is stored and moved around.
- What could fail and how the system should handle it.
- The security issues I need to think about.
- Other approaches I considered and why I chose one.

I'll use diagrams when they actually make the design easier to understand. I also want to be honest about trade-offs. Not every design decision has one perfect answer.

## For Embedded Systems and IoT

For my ESP32, NFC, PCB, and other hardware experiments, I'll try to record the details that I may forget later:

- The board and modules I'm using, including useful model or version numbers.
- Pin connections, voltage levels, and communication interfaces.
- How I'm powering the setup.
- What the firmware is expected to do.
- How I tested it and what actually happened.
- Errors I ran into and how I approached debugging them.
- Any security concerns I notice.

If something doesn't work, I'll document that too. A failed test can teach me something useful. I won't publish private keys, passwords, device credentials, or other secrets.

## How I want the work to look

I prefer small experiments that I can explain and repeat. I'll add tests where possible, use clear names, and keep the code organised. When I make a claim about performance or hardware behaviour, I'll try to show whether it came from an actual measurement or is just an estimate.

My notes can be simple. I don't need to use complicated words to explain something I understand.

## Commit messages

I'll try to keep commit messages clear. These prefixes are useful:

- `docs:` for notes and documentation
- `feat:` for a new feature or experiment
- `test:` for tests
- `fix:` for corrections
- `refactor:` for code improvements without changing the behaviour
- `chore:` for general maintenance

## When I consider a lab complete

I don't consider a topic mastered just because I've created a folder for it or made the code run once.

For a lab to be worth showing, I should be able to explain what I built, how it works, how I tested it, what limitations it has, and what I would improve next. Someone else should also be able to follow my notes and try it out.

This repo will grow as I learn. It's okay for the work to show that I'm still figuring things out — that's the whole point.
