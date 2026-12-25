# PawPal+

PawPal+ is a Streamlit app that helps busy pet owners plan daily care. It suggests tasks based on each pet's species and age, then builds a schedule that fits the time you have.

![PawPal+ app demo](pawpal+final.gif)

## Features

- **AI task suggestions:** Claude recommends 3–5 tasks based on built-in care guidelines.
- **Priority scheduling:** high-priority tasks go first, and anything that doesn't fit your time budget is listed as skipped.
- **Conflict warnings:** the app flags tasks that start at the same time and suggests a new slot.
- **Recurring tasks:** completing a daily or weekly task creates the next one.

## Setup

Run these from the project folder:

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

To turn on AI suggestions, copy `.env.example` to `.env` and add your Anthropic API key. Without a key, the app suggests tasks directly from its care guidelines.

## Example

Suggestions for Luna, a 12-year-old cat, without an API key:

| Task | Time | Duration | Priority |
|---|---|---|---|
| Senior diet meal | 8:00 AM | 5 min | High |
| Medication administration | 8:30 AM | 5 min | High |
| Litter box cleaning | — | 5 min | Medium |
| Gentle brushing | — | 10 min | Medium |
| Comfort and warmth check | 8:00 PM | 5 min | Medium |

With a 45-minute budget, all five tasks fit, leaving 15 minutes free.

## How it works

![System diagram](Pet%20Care%20AI.png)

| File | Role |
|---|---|
| `app.py` | Streamlit interface |
| `ai_recommender.py` | Retrieves guidelines, calls Claude and validates the response |
| `pet_care_kb.json` | Care guidelines by species and life stage |
| `pawpal_system.py` | `Owner`, `Pet`, `Task` and `Scheduler` classes |

## Design decisions

- **Retrieval before generation (RAG):** giving Claude the matching guidelines keeps its suggestions tied to a known source, and the same guidelines serve as the fallback if the API fails.
- **Greedy scheduling:** taking tasks in priority order is easy to understand and predict, even if it doesn't always fill the time perfectly.

## Testing

```bash
python -m pytest tests/ -v
```

All 32 tests pass. They cover scheduling, recurrence, conflicts, response validation and the AI fallback. Claude's responses are simulated, and the interface was checked manually.

## Limitations

- Suggestions are general guidance, not veterinary advice.
- Only dogs and cats have specific guidelines; other animals get a generic set.
- Conflict warnings catch identical start times, not overlapping durations.
- Data is lost when the browser session ends.

See [reflection.md](reflection.md) for the design process, AI collaboration and responsible AI notes.
