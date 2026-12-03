# Aleksandr Uvarov

**Backend engineer · Kotlin & Java · Payments and clearing · Belgrade, Serbia**

I've been writing backend code in banking and payments since 2021. Right now I'm at Solanteq, on a core banking product for payment processing: I build the clearing logic that exchanges data with Visa, Mastercard, UnionPay, Diners Club, NSPK and other payment systems. Before that I spent almost four years at Raiffeisenbank building Java and Kotlin microservices.

I came to development from QA, after about five years of testing at VK, Delimobil, where I led the QA team, and Raiffeisenbank.

**Stack:** Kotlin · Java · Spring Boot · Hibernate / JPA · JDBC · PostgreSQL · IBM DB2 · Redis · Flyway · Gradle · Maven · Docker · JUnit · Mockito · Cucumber. Python for side projects.

## How I build side projects

With agentic AI, Claude Code and Codex. I decide what each project does and how it behaves. The agents write the code under a shared set of rules, roles and hooks I maintain across all my repos, and I check the result the way it matters for a tool I use myself: by using it. The code is theirs, the decisions stay mine.

## Projects

### [monitor-handoff](https://github.com/Applemoon/monitor-handoff)

Swift · macOS menu bar app · [v0.1.2](https://github.com/Applemoon/monitor-handoff/releases)

One external monitor shared by two computers. When the monitor switches to the other one, macOS keeps drawing on a screen nobody sees. The app reads the monitor's current input over DDC every two seconds, removes the display from macOS while it shows the other computer and brings it back when it returns.

- Switches inputs, sets the monitor's own brightness or matches it to the built-in display, picks picture modes from the menu.
- Hands the monitor over to another input when this Mac locks or sleeps.
- Built on private macOS APIs (IOAVService, CGSConfigureDisplayEnabled). GitHub Actions builds and publishes a release on every version tag, and the app offers updates itself.

### [flashcards](https://github.com/Applemoon/flashcards)

Kotlin · Spring Boot 4 · Thymeleaf

A browser trainer for my Serbian vocabulary, started in 2022.

- Four modes: pick an answer, type the translation, recall a card and rate yourself, or a mix of all three.
- Reviews are scheduled with FSRS, the algorithm also used in Anki. Its tests replay a reference sequence computed with py-fsrs.
- A missed word comes back a few questions later. Keyboard answers, word search, answer sounds and a combo counter.
- 96 tests across the services, the controller and the scheduler.

### [nabor](https://github.com/Applemoon/nabor)

Python · Textual

A terminal typing trainer that types your books. Point it at an fb2 or txt file and it walks you through the whole book, keeping your position, speed and the characters you miss most.

- A wrong character blocks the text until you fix it, and mashing five wrong keys counts as one error.
- Book typography is normalized on load, so you never hunt for a character your keyboard doesn't have.
- Stats for today, the last 7 days and all time. Random Obsidian notes as one-off exercises, with the Markdown rendered.

Find me on [LinkedIn](https://www.linkedin.com/in/aleksandr-uvarov/).
