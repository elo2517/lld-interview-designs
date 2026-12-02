# LLD Interview Questions: 15 Designs That Come Up Most, How to Spend Your 45 Minutes, and a Practice Plan That Sticks (Patterns and Data Structures Included)

Park a car, run an elevator, book a movie ticket, split a dinner bill. Those scenarios, plus a chess game, cover most of the LLD interview questions candidates report from Amazon and similar companies, and every one of them fits a 45-minute structure you can rehearse at home. Below you'll find the designs that actually come up, the pattern and data structure each one is really testing, a minute-by-minute plan for the round, and a prep path, including where a course like AlgoMonster helps and where it doesn't.

> **Short on time?** If you want structured, pattern-first prep and have four to eight weeks, AlgoMonster Pro bundles a dedicated Low-Level Design course with its coding-pattern content. Pro Yearly ran $99/year at the most recent check of the pricing page (October 2026), and the official offer page currently shows Pro Lifetime at $170.10 one-time with the code LEARNPATTERNS. There's no monthly plan and no published refund policy, so try the free lessons first. 👉 [See AlgoMonster's current plans and prices](https://algo.monster/subscribe?fpr=li69)

## AlgoMonster plans and prices at a glance

AlgoMonster sells one paid product, Pro, in two billing forms, plus a free tier. The official subscribe page lists everything Pro includes: Core Patterns, company question banks, AI coding interviews, the Low-Level Design course, the Foundation course, LLM Fundamentals, and Agentic Workflows.

| Plan | Price (last verified) | Billing | What's included | Link |
| --- | --- | --- | --- | --- |
| Free | $0 | n/a | Sample lessons, enough to test whether the text-and-template teaching style works for you | [Start free](https://algo.monster?fpr=li69) |
| Pro Yearly | $99/year at the latest check (October 2026); some AlgoMonster pages have listed $119/year | Yearly, no monthly option | All Pro content: Core Patterns, company question banks, AI coding interviews, the Low-Level Design course, Foundation, LLM Fundamentals, Agentic Workflows, plus free updates | [View Pro Yearly](https://algo.monster/subscribe?fpr=li69) |
| Pro Lifetime | $170.10 one-time with the code LEARNPATTERNS (an extra 10% off) on the official offer page | One-time | The same Pro content, with free updates to it | [View Pro Lifetime](https://algo.monster/subscribe?fpr=li69) |

> Three things worth knowing before you pay: there is no monthly plan, so full access means at least a year up front. AlgoMonster's terms had no refund or cancellation section at the October 2026 check, and cancelling stops the next billing period rather than refunding a charge already taken; users on the company's own forum report mixed results after emailing support@algo.monster about refunds. Prices also move with sales, and third-party reviews logged the one-time plan anywhere from roughly $99 to $459 across 2026.

## What an LLD round actually tests

Low-level design is the stage where a high-level architecture turns into something buildable: concrete classes, their responsibilities, their relationships, and the data structures underneath. Interviewers compress that into one prompt, a 40–45 minute slot on a whiteboard or shared editor, and a mix of modeling and theory. Both SDE and SDET candidates report these rounds.

The modeling leans on the usual toolkit: arrays, linked lists, stacks, queues, hash maps, trees, graphs, and heaps. Which one fits depends on lookup speed, insertion and deletion cost, ordering needs, and how the system has to scale. Say that reasoning out loud in the interview and you're already ahead of candidates who pick a HashMap by reflex.

## The LLD interview questions that come up most

A list compiled from recent Amazon candidate reports and refreshed for 2026 ranks ten designs by how often they appear. Work through them in this order and you cover the ground that repeats.

1. **Design a Parking Lot.** The list calls it "THE most common LLD interview question." Core features: park and unpark vehicles, search parked vehicles by plate number, and count free spots for a given vehicle type on a given floor. The entities write themselves (a ParkingLot holds a list of ParkingFloors, each floor a 2-D array of ParkingSpots), and multiple allocation and fee strategies point you to the strategy pattern.
2. **Design Pizza Pricing.** Initialize a pizza, add toppings such as corn or onion, and compute the final price. Some interviewers expect the decorator pattern here; the candidate who compiled the list argues it "just complicates the solution without adding any benefit." A defensible middle path: name the pattern out loud, keep the implementation simple, and split the rules into a separate class with two modules. Mutual exclusion rules block combinations ("cheese burst and mushroom can never be added together, or cheese burst cannot be added on small pizza"). Price calculation rules handle things like a 30% discount on corn from the second serving.
3. **Unix file search.** Search files by size, extension, or a substring of the name ("list all files under 2 MB"), then handle follow-ups that combine criteria ("greater than 2 MB AND extension .jpg"). The specification pattern exists for exactly this kind of composable criteria.
4. **Amazon Locker.** Lockers of different sizes in an e-commerce warehouse: add lockers, assign incoming packages, and free lockers when packages get picked up.
5. **Design Chess.** Rook moves straight, bishop moves diagonally, knight moves in a 2+1. A chess piece factory creates the pieces, and the strategy pattern implements the moves.
6. **Splitwise-style expense sharing.** Record group expenses, meaning who paid how much, then track what each person owes or is owed after the bill is split evenly.
7. **Food app.** Users search restaurants by dish name, order, and rate. Results can be sorted by average rating, and those sorted views must refresh whenever a rating lands: a clean observer pattern use case.
8. **Stock broker platform.** Think Zerodha or Groww. The system manages stocks and their prices, handles buy and sell orders, and tracks balances and holdings. The follow-up interviewers probe: close the relevant open orders when a stock price changes.
9. **Movie ticket booking.** Add cinema halls and shows, book and cancel tickets, list cinemas in a city showing a movie, list shows in a hall. The search views need updating whenever a new show is added, which is observer again, and deeper versions add seat locking with timeouts, where concurrency enters.
10. **Elevator system.** A lift sits in one of three states (Moving Up, Moving Down, Idle) and decides differently in each whether to stop at a floor or accept a new request. That maps straight onto the state pattern.

Two more prompts tend to surface in DSA rounds but bleed into LLD: designing a file system and designing search autocomplete.

## Why good engineers still fail the parking lot question

One candidate described his 2012 Amazon new-grad onsite in a comment that still circulates: the LLD prompt was the parking garage question, he "went down the path of modeling a physical thing," the interviewer never stopped him, and he failed the round. His summary of the aftermath: "learning a valuable lesson lol."

The lesson travels. An LLD design models responsibilities and data: who validates tickets, who finds the next free spot, who calculates fees. It doesn't model furniture. And knowing the classic prompts ahead of time is no longer rare, which is exactly why the list above is worth finishing before your loop starts.

## How to spend your 45 minutes

Most rounds give you 40 to 45 minutes, which is enough if every block has a job:

| Minutes | What to do |
| --- | --- |
| 0–5 | **Requirements.** Ask questions, list must-haves, and state explicitly what's out of scope. |
| 5–12 | **Entities.** Nouns become classes, verbs become methods; sketch a class diagram with the relationships. |
| 12–15 | **Variation points.** Find where the rules will change, put an interface there, and name the pattern. |
| 15–35 | **Code the core.** Enums, records, the main classes, and two or three key methods, with data structures chosen deliberately. |
| 35–40 | **Walk through a scenario.** Out loud, including one error case. |
| 40–45 | **Extensions.** Concurrency, scale, and how the design absorbs a new feature. |

While you work, keep this checklist within reach:

- Requirements written down before any class appears.
- One clear responsibility per class.
- Enums for fixed sets like types and statuses; records for immutable data.
- Interfaces only where variation is expected: pricing, scheduling, payments, notifications.
- Composition by default, inheritance only for a true is-a relationship.
- Data structures picked per operation: HashMap for lookup by id, TreeMap or TreeSet for nearest and ordered access, Deque for FIFO queues, PriorityQueue for the most urgent item.
- Invalid input refused with a reason, not silently ignored.
- Time and randomness passed in as parameters so the design stays testable.
- Thread safety discussed the moment several users can act at once.

## Which pattern and data structure each question calls for

A cheat sheet updated in late 2026 maps fifteen classics to their core classes and the pattern or data structure each one really tests. The overlaps with Amazon's list are intentional; those are the questions that repeat across companies:

| Question | Key classes | Pattern / data structure |
| --- | --- | --- |
| Parking lot | Vehicle, ParkingSpot, Ticket, ParkingLot | TreeSet of free spots per size; Strategy for fees |
| Vending machine | Item, VendingMachine, State | State pattern; bounded-knapsack change-making |
| Elevator | Elevator, Request, Scheduler, Dispatcher | TreeMap of stops; LOOK scheduling as a Strategy |
| Library management | Book, Copy, Member, Loan, Hold | FIFO reservation deque per book |
| LRU cache | Cache, Node | HashMap + doubly linked list |
| Movie ticket booking | Theatre, Show, Seat, Booking | Seat locking with timeouts; concurrency |
| Splitwise-style expenses | User, Expense, Split, BalanceSheet | Map of net balances; Strategy for split types |
| Snake and ladder | Board, Player, Dice, Game | Map of jumps; queue of players |
| Tic-tac-toe | Board, Player, Game | Row/column/diagonal counters for O(1) win checks |
| Rate limiter | RateLimiter, Bucket | Token bucket or sliding-window queue of timestamps |
| Logger | Logger, Appender, Level | Chain of handlers; Singleton or injected instance |
| ATM | Account, Card, ATM, Transaction | State pattern; cash dispensing as change-making |
| Hotel booking | Room, Booking, Guest | Interval overlap checks with a TreeMap per room |
| Food delivery | Restaurant, Order, DeliveryPartner | Order state; Strategy for assignment |
| Chess | Board, Piece, Move, Game | Polymorphic move validation per piece |

Read down the last column and the same few names keep appearing: Strategy, State, Observer, Factory. That repetition is the entire reason a practice plan works.

## Theory questions and interview-day habits

Theory shows up before, after, or woven through the design. The questions that recur:

- Which OOP principles matter most? Answer with SOLID, as popularized by Robert C. Martin: single responsibility, open-closed, Liskov substitution, interface segregation, dependency inversion.
- What YAGNI and DRY mean, and when they pull against each other.
- How UML diagrams classify: structural for static structure, behavioral for how objects interact and change over time.
- What design patterns are, how they're grouped (creational, structural, behavioral), and the standard criticism that overusing them adds indirection without benefit.
- How to protect a Singleton against reflection, serialization, and cloning. The standard Java answers: throw from the constructor on a second instantiation attempt, add a readResolve() method for serialization, disable cloning, or use a single-element enum.

On the day itself, read the whole prompt and list the requirements before designing anything, because that list becomes your base. When 40–45 minutes can't cover every requirement, agree with the interviewer on the core ones rather than rushing all of them. If time remains, do a little more than asked: a test case, exception handling. Narrate each step so the interviewer can steer you without being asked for answers, and learn the whiteboard tool before the interview starts, not during it.

## How to practice so it sticks

Pick five classic problems: a parking lot, an elevator system, a library, a Splitwise-style expense sharer, and a rate limiter. Run each one twice. First pass: design on paper with a 45-minute timer running. Second pass: code the core flow and review it against the checklist above.

After five problems, the same building blocks start repeating: entities with single responsibilities, a service layer that coordinates them, strategies wherever rules vary, and a short discussion of concurrency and extension. One classic per week is enough cadence. The repetition is what makes a new prompt feel like one you've already done.

## Is AlgoMonster enough for LLD prep?

For the pattern half of the round, yes. For senior-level distributed design depth, plan a supplement.

Pro includes a dedicated Low-Level Design course, described on the offer page as object-oriented and system design for non-algorithm rounds, alongside roughly 48 reusable code templates, a decision flowchart that maps any problem to its pattern, speedrun drills, AI coding interview practice, company question banks, an AI teaching assistant, and a Discord community. The whole method trains pattern recognition instead of grinding thousands of one-off problems, and that transfers directly to LLD, where naming the pattern at a variation point is half the round. It pairs naturally with the drill above: learn a pattern in the course, then run the timed paper design on your own.

Third-party reviews through 2026 are positive on the structure and templates, with two recurring criticisms: the template style can feel like memorization, and system design coverage runs thin for senior prep, which reviewers say needs dedicated design platforms. AlgoMonster's own pages carry a note from a senior SDE at Amazon crediting the platform's guidance for helping him land the role, which tells you the audience it suits best: candidates who need structure and pattern fluency, not architects designing for ten million users.

If you buy, the free plan tells you within a lesson or two whether the style suits you. Given the refund situation described earlier, the Lifetime one-time price ($170.10 with LEARNPATTERNS on the offer page) or a calendar reminder before a Yearly renewal protects you. Partner courses such as Quant interview prep are sold separately, and the discount code carries no listed expiry, so treat it as perishable anyway. 👉 [Check the current Pro offer and the LEARNPATTERNS discount](https://algo.monster/special-offer?fpr=li69)

## LLD interview questions: quick answers

### What's the difference between LLD and HLD interviews?

HLD stays at the architecture level: which services exist, how they store data, how they scale and fail. LLD drops into one component and asks how it works at the code level: classes, responsibilities, relationships, patterns, and data structures. Same time slot, different altitude.

### Do you write full code or just a class diagram?

Neither extreme. Sketch the class diagram and relationships first, then code the core: enums and records for the simple types, the main classes, and two or three key methods. The clock decides how far you get, which is why the 15–35 minute block matters most.

### Should you bring up concurrency yourself?

Yes, whenever several users can act at the same time. Seat locking with timeouts in movie booking, thread-safe balance updates in an ATM or expense splitter, and a note on which structures need protection all score well. The extension minutes at the end are the natural place for it.

### How many design patterns do you actually need?

The reported questions rotate through a short set: Strategy for rules that vary, State for machines with modes, Observer for views that follow data, Factory for families of objects, plus the occasional Singleton or decorator debate. Interfaces belong only where variation is expected, and a clean simple design reads better than forced patterns.

### Are LLD rounds asked for SDET roles?

Yes. Candidate reports place these rounds in both SDE and SDET loops, drawn from the same question pool.

## Where that leaves you

Match the prep to your runway. If you only need the question list and the 45-minute frame, the five-classics drill on paper is free and covers the recurring ground. If you want structured pattern training with an LLD course in the same subscription, that's AlgoMonster Pro's fit, and four to eight weeks is enough runway for it. Senior candidates facing deep distributed-design rounds should treat it as pattern fluency training and add a dedicated system-design resource alongside.

Two checks before you buy: confirm the live price at checkout, since it moves with sales, and weigh Yearly against Lifetime with the refund situation in mind. A one-time payment or a calendar reminder before renewal keeps a year-long subscription from renewing unnoticed. 👉 [Compare AlgoMonster's plans and current prices](https://algo.monster/subscribe?fpr=li69)
