# PawPal+ Reflection

## Design

I started with four classes. `Owner` holds the time available for the day, `Pet` holds the pet's profile, `Task` holds a duration and priority, and `Scheduler` turns them into an ordered daily plan.

The main change during implementation was how the time budget is tracked. My first `has_time_for()` check never reduced the available time, so it could approve two tasks that together went over budget. The scheduler now keeps track of the time used as it builds the plan.

## Scheduling tradeoffs

Priority matters most because a missed meal or missed medication is a real welfare issue. The time budget is a hard limit: the plan can never ask for more time than the owner has. Scheduled times mainly affect how the day is organized, not which tasks make the cut.

The conflict detector only compares start times. It catches two tasks at 08:00, but not a 30-minute task at 08:00 that runs into another at 08:15. I accepted this because owners tend to think in slots like "morning walk" or "evening meds" rather than exact minutes. It is also the first thing I would improve, by checking whether the time ranges overlap.

## Working with AI

I used Copilot to implement methods, debug errors, and build features one at a time. Specific prompts worked best. "Return tasks sorted chronologically, with untimed tasks last" got better results than "improve the scheduler."

**A helpful suggestion:** when the app crashed with `'NoneType' object has no attribute 'pets'`, Copilot traced it to how Streamlit reruns the script and restructured the guard around the owner object. That saved me a lot of debugging time.

**A flawed suggestion:** Copilot's first version of `next_occurrence()` always counted from today's date. Completing a daily task twice in one day would have given both new tasks the same due date. I caught this by tracing the logic by hand, then had it count from the task's own due date instead.

## Testing

The tests check each behavior separately: completion, sorting, recurrence, conflicts, and the AI layer. This matters because the features depend on each other, so a failing test should point straight to the cause.

Two things surprised me:

- **Malformed responses:** I expected a missing API key to be the most common failure. In practice, Claude sometimes added a sentence before the JSON or wrapped it in markdown, which broke parsing. The app now strips markdown fences and falls back to the built-in guidelines if parsing still fails.
- **Silent fallback:** a typo in my API key meant the app was using the fallback while I thought Claude was responding. The `used_ai` flag made that obvious, and the app now shows where suggestions came from.

My confidence in the system is 4 out of 5. The main gaps are overlapping durations and the lack of automated tests for the interface.

## Responsible AI

**Limitations:** only dogs and cats have specific guidelines, so a rabbit gets generic advice. Life stages use fixed ages, although large dogs age faster than small ones. The app also doesn't account for health conditions, breed, or a vet's instructions, and Claude's suggestions can vary for the same pet.

**Risks:** the biggest risk is an owner treating suggestions as veterinary advice. The README says they are not, but the app itself should too. A wrong age or species also leads to unsuitable suggestions, so a quick confirmation step would help. Finally, the API key belongs in `.env`, which git ignores, and should never be committed.

## Takeaways

I'm most satisfied with the recurrence design. A task knows how to create its next occurrence, a pet manages its own task list, and the scheduler doesn't need to know the details of either.

The biggest lesson is that AI is a strong implementer but a poor architect. It can write a method in seconds, but I still have to define what "correct" means, check the code against it, and push back when it falls short.
