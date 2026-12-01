# Free Java Books: Legally Free Java and JVM Programming Books, Beginner to Advanced

A curated list of free Java books and free JVM language books (Kotlin, Scala, Clojure) that you can read legally online or download from the author, university or official project. It runs from your first `main` method through object-oriented design, data structures and algorithms, concurrency, the JVM itself and frameworks like Spring, and says what each book is best for so you can choose quickly.

> Last reviewed: December 2026. At review time the current Java release referenced on dev.java was **Java 27**, and the most recent long-term-support (LTS) release was **Java 25**. "Free" means free from an official source (author, university, publisher, official docs or open license).

---

## Table of Contents

- [Quick Picks](#quick-picks)
- [What Counts as Legally Free](#what-counts-as-legally-free)
- [Which Java Version Should Books Cover](#which-java-version-should-books-cover)
- [Reading Paths with Time Estimates](#reading-paths-with-time-estimates)
- [Level 1: Absolute Beginner](#level-1-absolute-beginner)
- [Level 2: Object-Oriented Programming and Problem Solving](#level-2-object-oriented-programming-and-problem-solving)
- [Level 3: Data Structures and Algorithms in Java](#level-3-data-structures-and-algorithms-in-java)
- [Level 4: Professional Java](#level-4-professional-java)
- [The JVM, Specifications and Performance](#the-jvm-specifications-and-performance)
- [Frameworks and Build Tools](#frameworks-and-build-tools)
- [Kotlin](#kotlin)
- [Scala](#scala)
- [Clojure](#clojure)
- [Interpreters and Compilers in Java](#interpreters-and-compilers-in-java)
- [Free Courses and Practice](#free-courses-and-practice)
- [Excellent Paid Books (Clearly Marked)](#excellent-paid-books-clearly-marked)
- [Old Resources to Use Carefully](#old-resources-to-use-carefully)
- [Comparison: Which First Java Book](#comparison-which-first-java-book)
- [Practice Projects](#practice-projects)
- [FAQ](#faq)
- [Where to Go Next](#where-to-go-next)
- [Contributing](#contributing)
- [License](#license)

---

## Quick Picks

| You are... | Best free pick | Why |
|---|---|---|
| New to programming | [Think Java, 2nd ed.](https://greenteapress.com/wp/think-java-2e/) | Short, clear, designed for first-time programmers; also aligned with AP Computer Science A topics. |
| A student wanting a complete textbook | [Introduction to Programming Using Java (Javanotes 9)](https://math.hws.edu/javanotes/) | Over 770 pages covering basics to GUI (JavaFX), threads, networking; free HTML and PDF. |
| Want lots of exercises | [Java Programming MOOC (University of Helsinki)](https://java-programming.mooc.fi/) | Hundreds of auto-graded exercises; one of the most effective free ways to learn Java. |
| Already code in another language | [dev.java Learn](https://dev.java/learn/) | The official, modern tutorial: records, pattern matching, virtual threads, JShell. |
| Studying data structures and algorithms | [Algorithms, 4th ed. booksite](https://algs4.cs.princeton.edu/home/) and [Open Data Structures](https://opendatastructures.org/) | Princeton's companion site with code and summaries, plus a fully open DSA textbook. |
| Want design patterns | [Java Design Patterns](https://java-design-patterns.com/) | Hundreds of patterns with code, explanations and diagrams. |
| Moving to Kotlin | [Kotlin documentation](https://kotlinlang.org/docs/home.html) and [Kotlin Koans](https://kotlinlang.org/docs/koans.html) | Official, excellent, interactive. |

---

## What Counts as Legally Free

Only books deliberately made free are listed: open licenses (Creative Commons), free-to-read official websites, university course texts and official documentation. No "free PDF" mirror sites. Report anything that stops being free.

---

## Which Java Version Should Books Cover

Java changes fast now (a release every six months). Many free books were written for Java 8 or 11. That is fine for fundamentals: loops, classes, collections and generics have not changed. But modern code uses features that older books lack:

| Feature | Arrived in | Why it matters |
|---|---|---|
| `var` local type inference | Java 10 | Less boilerplate. |
| Switch expressions | Java 14 | Cleaner branching. |
| Text blocks | Java 15 | Multi-line strings. |
| Records | Java 16 | Concise immutable data classes. |
| Sealed classes | Java 17 | Closed hierarchies for safer modeling. |
| Pattern matching for `switch`, record patterns | Java 21 | Data-oriented programming. |
| Virtual threads | Java 21 | Cheap concurrency for servers. |

**Practical advice:** use an older free book for fundamentals, then read [dev.java Learn](https://dev.java/learn/) for modern features. Install a current LTS JDK.

---

## Reading Paths with Time Estimates

Roughly one hour a day, five days a week, exercises included.

### Path A: Zero to confident Java (12 to 16 weeks)

| Weeks | Read | Do |
|---|---|---|
| 1-5 | [Think Java](https://greenteapress.com/wp/think-java-2e/) | Every exercise; read the debugging appendices. |
| 6-10 | [Java Programming MOOC](https://java-programming.mooc.fi/), parts 1-7 | Submit all exercises; aim for full marks. |
| 11-14 | [Javanotes](https://math.hws.edu/javanotes/) chapters on OOP, generics, collections | Build a small library management app. |
| 15-16 | [dev.java Learn](https://dev.java/learn/) on records, pattern matching, streams | Refactor your app to modern Java. |

### Path B: Programmer from another language (3 to 5 weeks)

| Week | Read | Do |
|---|---|---|
| 1 | [dev.java: Getting Started](https://dev.java/learn/getting-started/) and language basics | Port a program you know. |
| 2 | dev.java collections, streams, generics, lambdas | Rewrite loops as streams, then decide when not to. |
| 3 | [Maven getting started](https://maven.apache.org/guides/getting-started/) or [Gradle user guide](https://docs.gradle.org/current/userguide/userguide.html), and [JUnit user guide](https://docs.junit.org/current/user-guide/) | Set up a project with tests. |
| 4-5 | [Spring guides](https://spring.io/guides) | Build a REST service with persistence. |

### Path C: Data structures and algorithms (8 to 12 weeks)

| Weeks | Read | Do |
|---|---|---|
| 1-3 | [Think Data Structures](https://greenteapress.com/wp/think-data-structures/) | Implement each structure; run the profiling exercises. |
| 4-8 | [Algorithms booksite](https://algs4.cs.princeton.edu/home/) | Sorting, searching, graphs, strings; use the provided code. |
| 9-12 | [Open Data Structures](https://opendatastructures.org/) | Analysis-heavy chapters for depth. |

---

## Level 1: Absolute Beginner

| Book | Author(s) | Best for | License / access |
|---|---|---|---|
| [Think Java, 2nd ed.](https://greenteapress.com/wp/think-java-2e/) | Allen B. Downey, Chris Mayfield | First programming book. [Read online](https://chrismayfield.github.io/ThinkJava2/), [PDF](http://greenteapress.com/thinkjava7/thinkjava2.pdf), [example code](https://github.com/ChrisMayfield/ThinkJavaCode2). | CC BY-NC-SA 4.0 |
| [Introduction to Programming Using Java, 9th ed.](https://math.hws.edu/javanotes/) | David J. Eck | Complete free textbook (version 9.0, 2022, covers Java 17 and JavaFX). Linked and print-ready PDFs available. | CC BY-NC-SA 4.0 |
| [Introduction to Programming in Java booksite](https://introcs.cs.princeton.edu/java/home/) | Robert Sedgewick, Kevin Wayne | Princeton's intro course companion: summaries, code and exercises (the full textbook is sold separately). | Free online booksite |
| [Java Programming (Wikibook)](https://en.wikibooks.org/wiki/Java_Programming) | Wikibooks contributors | Broad community reference; use as a supplement. | CC BY-SA |
| [The Java Tutorials](https://docs.oracle.com/javase/tutorial/) | Oracle | Classic official tutorial; written for JDK 8, still good for fundamentals. | Free (official) |
| [dev.java Learn](https://dev.java/learn/) | Oracle Java team | The modern official tutorial: first steps, language, APIs, JVM tools, JavaFX. | Free (official) |
| [Java Introduction notes](https://cs.lmu.edu/~ray/notes/javaintro/) | Ray Toal (LMU) | Fast, example-heavy overview for people who already program. | Free online |

**Best pick:** *Think Java* to start; *Javanotes* if you want one big book that goes much further.

---

## Level 2: Object-Oriented Programming and Problem Solving

| Book | Author(s) | Best for | License / access |
|---|---|---|---|
| [Java, Java, Java: Object-Oriented Problem Solving, 3rd ed.](https://open.umn.edu/opentextbooks/textbooks/java-java-java-object-oriented-problem-solving) | Ralph Morelli, Ralph Walde | OOP-first CS1 textbook; PDF, LaTeX and online. Older (2016). | CC BY 4.0 |
| [Javanotes](https://math.hws.edu/javanotes/) chapters 5-10 | David J. Eck | Objects, inheritance, interfaces, generics, collections, GUI. | CC BY-NC-SA 4.0 |
| [Java Design Patterns](https://java-design-patterns.com/) | Community ([GitHub](https://github.com/iluwatar/java-design-patterns)) | Pattern catalog with runnable code for each. | MIT |
| [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html) | Google | A concrete, widely used style standard. | CC BY 3.0 |

---

## Level 3: Data Structures and Algorithms in Java

| Book | Author(s) | Best for | License / access |
|---|---|---|---|
| [Think Data Structures](https://greenteapress.com/wp/think-data-structures/) | Allen B. Downey | Short, practical DSA through building a search engine; with profiling. | CC BY-NC-SA |
| [Open Data Structures (Java edition)](https://opendatastructures.org/) | Pat Morin | Rigorous, open DSA textbook with analysis; also C++ and Python editions. | CC BY |
| [Algorithms, 4th ed. booksite](https://algs4.cs.princeton.edu/home/) | Robert Sedgewick, Kevin Wayne | Code, summaries and exercises for the famous Princeton algorithms course. The printed book is paid; the booksite is free. | Free booksite |
| [CS61B textbook](https://cs61b-2.gitbook.io/cs61b-textbook) | UC Berkeley CS61B staff | Data structures course notes in Java. | Free online |
| [Java Structures](https://www.cs.williams.edu/~bailey/JavaStructures/) | Duane A. Bailey | Classic data structures text from Williams College. Older Java. | Free online |
| [Data Structure Visualizations](https://www.cs.usfca.edu/~galles/visualization/Algorithms.html) | David Galles (USF) | Watch structures and algorithms animate. | Free |

**Best pick:** *Think Data Structures* first, then the *Algorithms* booksite with the free Coursera-style lectures it links to.

---

## Level 4: Professional Java

| Resource | Best for | Access |
|---|---|---|
| [dev.java Learn: Mastering the API](https://dev.java/learn/) | Collections, streams, dates, regex, reflection, virtual threads, modules, jlink. | Free (official) |
| [JUnit user guide](https://docs.junit.org/current/user-guide/) | Testing (current major version is JUnit 6). | Free (official) |
| [Inside.java](https://inside.java/) | News, articles and podcasts from the Java team at Oracle. | Free |
| [The Java Specialists' Newsletter archive](https://www.javaspecialists.eu/archive/) | Hundreds of deep articles on concurrency and the JDK. | Free |
| [Aleksey Shipilëv's site](https://shipilev.net/) | JVM performance, benchmarking, JMM. | Free |
| [JMH](https://github.com/openjdk/jmh) | The standard microbenchmark harness; its samples teach benchmarking pitfalls. | Free (GPL with classpath exception) |
| [Java Concurrency in Practice site](https://jcip.net/) | Code listings and errata for the (paid) classic. | Free site, **paid** book |

---

## The JVM, Specifications and Performance

- [Java SE Specifications](https://docs.oracle.com/javase/specs/) - the Java Language Specification and JVM Specification for every release, e.g. [JLS SE 25](https://docs.oracle.com/javase/specs/jls/se25/html/index.html) and [JVMS SE 25](https://docs.oracle.com/javase/specs/jvms/se25/html/index.html).
- [Java SE documentation](https://docs.oracle.com/en/java/javase/) - API docs, tool guides, GC tuning guides per release.
- [OpenJDK](https://openjdk.org/) and [JEP index](https://openjdk.org/jeps/0) - every enhancement proposal explains why a feature exists.
- [VisualVM](https://visualvm.github.io/) - free profiler; learning it is worth a book chapter.

---

## Frameworks and Build Tools

| Guide | Notes |
|---|---|
| [Spring guides](https://spring.io/guides) | Short task-focused guides (REST service, data JPA, security). |
| [Spring Boot reference](https://docs.spring.io/spring-boot/) and [Spring Framework reference](https://docs.spring.io/spring-framework/reference/) | The full official docs. |
| [Quarkus guides](https://quarkus.io/guides/) | Cloud-native Java with fast startup. |
| [Maven getting started](https://maven.apache.org/guides/getting-started/) | Build basics. |
| [Gradle user manual](https://docs.gradle.org/current/userguide/userguide.html) | Build basics with Gradle. |
| [Java on Microsoft Learn](https://learn.microsoft.com/en-us/java/) | Java on Azure and VS Code. |

---

## Kotlin

| Resource | Best for | Access |
|---|---|---|
| [Kotlin documentation](https://kotlinlang.org/docs/home.html) | The official language guide; reads like a book. | Free |
| [Kotlin Koans](https://kotlinlang.org/docs/koans.html) ([online](https://play.kotlinlang.org/koans/overview)) | Learn by fixing small failing exercises. | Free |
| [Coroutines guide](https://kotlinlang.org/docs/coroutines-guide.html) | Structured concurrency in Kotlin. | Free |
| [Android: Kotlin first](https://developer.android.com/kotlin/first) and [Android courses](https://developer.android.com/courses) | Android development with Kotlin and Jetpack Compose. | Free |
| [Exercism Kotlin](https://exercism.org/tracks/kotlin) | Practice with mentoring. | Free |
| *Kotlin in Action*, 2nd ed. ([Manning](https://www.manning.com/books/kotlin-in-action-second-edition)) | In-depth book from Kotlin team members. | **Paid** |

---

## Scala

| Resource | Best for | Access |
|---|---|---|
| [Scala 3 Book](https://docs.scala-lang.org/scala3/book/introduction.html) | The official introduction to Scala 3. | Free |
| [Creative Scala](https://www.creativescala.org/) | Learning Scala and functional programming through drawing; good for beginners. | Free online |
| [Essential Scala](https://underscore.io/books/essential-scala/) | Core Scala patterns for programmers; older (Scala 2). | Free |
| [Scala with Cats](https://www.scalawithcats.com/) | Type classes, functors, monads with the Cats library. The site now recommends its successor, *Functional Programming Strategies*. | Free online |
| [Typelevel Cats docs](https://typelevel.org/cats/) | Functional abstractions reference. | Free |
| *Functional Programming in Scala*, 2nd ed. ([Manning](https://www.manning.com/books/functional-programming-in-scala-second-edition)) | The classic "red book" for FP. | **Paid** |

---

## Clojure

| Resource | Best for | Access |
|---|---|---|
| [Clojure for the Brave and True](https://www.braveclojure.com/clojure-for-the-brave-and-true/) | Fun, thorough beginner book. Free online; print is paid. | Free online |
| [Learn Clojure guide](https://clojure.org/guides/learn/clojure) and [Getting started](https://www.clojure.org/guides/getting_started) | Official short guides. | Free |
| [Exercism Clojure](https://exercism.org/tracks/clojure) | Practice exercises. | Free |

---

## Interpreters and Compilers in Java

[Crafting Interpreters](https://craftinginterpreters.com/) by Robert Nystrom is free to read online. Its first half builds a tree-walking interpreter in Java (the second half switches to C). It is one of the best books for intermediate Java developers who want to understand how languages work and practise writing a substantial program.

---

## Free Courses and Practice

| Resource | Notes |
|---|---|
| [Java Programming MOOC](https://java-programming.mooc.fi/) | University of Helsinki; two parts, hundreds of exercises. |
| [CodingBat Java](https://codingbat.com/java) | Short warm-up problems with instant feedback. |
| [Programming by Doing](https://www.programmingbydoing.com/) | A long sequence of small assignments for beginners. |
| [Exercism Java](https://exercism.org/tracks/java) | Practice with optional mentoring. |
| [HackerRank Java domain](https://www.hackerrank.com/domains/java) | Language-feature drills. |
| [CMU 15-121](https://www.cs.cmu.edu/~mrmiller/15-121/) | Intro to data structures course pages in Java. |

---

## Excellent Paid Books (Clearly Marked)

| Book | Why recommended | Status |
|---|---|---|
| *Effective Java*, 3rd ed. (Joshua Bloch) | The standard book on writing good Java APIs and code. | **Paid** |
| *Java Concurrency in Practice* (Brian Goetz et al.) | Still the reference for the Java memory model and thread safety. | **Paid** |
| *Algorithms*, 4th ed. (Sedgewick, Wayne) | The book behind the free booksite above. | **Paid** |
| *Head First Java*, 3rd ed. | Very visual beginner book. | **Paid** |

---

## Old Resources to Use Carefully

- **The Java Tutorials (Oracle)** - says it targets JDK 8; still accurate for fundamentals, but use dev.java for modern Java.
- **Java, Java, Java** (2016) and **Java Structures** - solid concepts, older syntax.
- **Essential Scala** - Scala 2 era.
- Anything that teaches Applets or Java Web Start - obsolete; skip those chapters.

---

## Comparison: Which First Java Book

| | Think Java | Javanotes | Java Programming MOOC | dev.java Learn | Java, Java, Java |
|---|---|---|---|---|---|
| Length | Short | Very long | Course | Medium | Long |
| Java version | Java 8+ | Java 17 | Recent | Current | Older |
| Exercises | Yes | Yes, with solutions | Hundreds, autograded | Few | Yes |
| GUI coverage | Minimal | JavaFX | Some | JavaFX section | Swing |
| Best for | First-time programmers | Full CS1/CS2 textbook | Practice volume | Experienced programmers | OOP-first classes |

---

## Practice Projects

**Beginner:** temperature converter; grade calculator reading from a text file; tic-tac-toe in the console; bank account class with deposits and withdrawals and tests.

**Intermediate:** library management system using collections and records; command-line contact book with file persistence; a JSON parser for a small subset; implement `ArrayList`, `HashMap` and a binary heap with JUnit tests.

**Advanced:** a Spring Boot REST API with PostgreSQL, validation and integration tests; a multithreaded web crawler using virtual threads; a tree-walking interpreter following *Crafting Interpreters*; a JMH benchmark comparing collection choices, with a write-up.

---

## FAQ

**What is the best free Java book for beginners?**
*Think Java* for a short first book, or *Introduction to Programming Using Java* (Javanotes) for a complete textbook. Pair either with the Helsinki Java MOOC for practice.

**Is there a free Java PDF that's legal?**
Yes: *Think Java* and *Javanotes* both offer official free PDFs from their authors, and *Java, Java, Java* is CC BY with a PDF on the Open Textbook Library.

**Which Java version should I learn in 2026?**
Install the latest LTS (Java 25 at review time). Concepts from books written for Java 8-17 still apply; learn records, switch expressions and pattern matching from dev.java.

**Is Java still worth learning?**
Yes. It is widely used for back-end services, Android (alongside Kotlin), big data tools and enterprise systems, and it is a common university teaching language.

**Java or Kotlin first?**
For Android, Kotlin. For back-end jobs and university courses, Java first is common; Kotlin is easy to pick up after.

**How long does it take to learn Java?**
Core language in 2-3 months part time; junior back-end readiness (Java, Spring, SQL, Git, testing) usually 6-12 months.

---

## Where to Go Next

- [free-programming-books-python](https://github.com/Ralpberry-Labs/free-programming-books-python), [free-programming-books-javascript](https://github.com/Ralpberry-Labs/free-programming-books-javascript), [free-programming-books-cpp](https://github.com/Ralpberry-Labs/free-programming-books-cpp), [free-programming-books-go-rust](https://github.com/Ralpberry-Labs/free-programming-books-go-rust)
- The big multilingual index: [free-programming-books](https://github.com/EbookFoundation/free-programming-books)
- More open textbooks: [Open Textbook Library](https://open.umn.edu/opentextbooks/)

---

## Contributing

Open an issue or pull request with the official URL (no mirrors), license or access terms, edition and the Java version it covers, plus one sentence on who it is best for. Broken links and books that stop being free get removed.

## License

This list is released under [CC BY 4.0](LICENSE). The books belong to their authors and publishers under their own terms.

If this helped you, a star helps others find it.

## More free resources
Part of the [Ralpberry Labs](https://github.com/Ralpberry-Labs) open-source collection. See also [Top 100 Open Source](https://github.com/Ralpberry-Labs/top-100-oss).
