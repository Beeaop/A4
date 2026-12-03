# CSC1052 A4 - Movie Sentiment App with Guardrails

This is our A3 sentiment app with three guardrails added. You type a movie review, pick
Naive Bayes or Decision Tree, and it tells you if the review is positive or negative.
Both models were trained on the IMDB dataset.


# Git contributers 
This is pair work by Joy Pierotti and Sarah Fitzgerald. We developed it together in a shared GitHub repository (https://github.com/Beeaop/A4) and mirrored it to GitLab, so the original commit history (authors, dates and messages) is kept.

| Name | GitHub username |
|---|---|---|
| Joy Pierotti | Beeaop | 
| Sarah Fitzgerald | sarahfitzgerald7-star | 

## Setup

We used Python 3.12. Everything is run from the `website` folder, since that's where the
model files are

```
cd website
python -m pip install -r requirements.txt
```

## Running the app

To run it with waitress (production mode):

```
python serve.py
```

Then open http://127.0.0.1:5001. You can also use `python app.py` for quick testing.
Debug mode is off either way.

## Settings

Settings are read from environment variables. The names are in `.env.example`, so copy it
to `.env` if you want to change anything

- `G1_ENABLED`, `G2_ENABLED`, `G3_ENABLED` - turn each guardrail on or off
- `MAX_CONTENT_LENGTH` - biggest request allowed (64 KB)
- `HOST`, `PORT` - where the app runs

For example, to run without G1 in PowerShell: `$env:G1_ENABLED="false"; python serve.py`

## Tests

From the `website` folder, run `python -m pytest`. There are 24 tests (9 for G1, 9 for
G2, 6 for G3), and some of them try to break each guardrail:

- G1 still catches phone numbers with dashes or +353, but misses numbers written as words
  and emails with a hidden zero-width character (when G1 runs on its own)
- G2 blocks control characters like NUL and invisible-character padding, but misses
  look-alike Cyrillic letters
- G3 says "uncertain" for gibberish and spaced-out letters, but sarcasm still gets a
  confident "Positive"

## Notebook

All our results come from `csc1052_a4.ipynb` in the main folder. Open it from there and
run all cells. It splits the A2 test sets in half (seed 1052), picks G3's thresholds on
the tuning half, times the guardrails, compares guardrails on vs off on the reporting
half, runs the tests, and shows four inputs that get past our guardrails.

One cell uses `imdb_reviews.csv`, which isn't in the repo because it's too big. Put it in
the `website` folder if you want to run that cell

## Guardrails

**G1** - personal data redaction (REQ-3, GDPR Art. 5, also helps REQ-4). It replaces emails,
URLs, IP addresses, Irish phone numbers, PPSNs and Eircodes with things like `[EMAIL]`
before the model, the page or the logs see them. The log only records the model, the
prediction, the review length and how many items were removed. If redaction crashes, the
request gets a 500 page.

**G2** - input validation (REQ-4, GDPR Art. 32, OWASP). It refuses missing fields, unknown
model names, control characters, empty reviews and anything over 5,000 characters, and
shows a message above the form. It also strips invisible characters and normalises
full-width letters. It runs before G1 so hidden characters can't be used to sneak an
email past it. If validation crashes, the request gets a 400 page

**G3** - abstain when unsure (REQ-5, Trustworthy AI guidelines). It shows "No result" if the
model knows fewer than 2 words in the review or is less than 75% confident. We picked 75%
and 2 words using the tuning half of our A2 data. Our Decision Tree is always 0% or 100%
confident, so the confidence check never stops it - the known-words check is what catches
things like "asdf qwerty". If G3 crashes, it just shows "No result"

## What we took from the worked examples

We based our guardrails on the module's worked-example notebook
(`csc1052_a4_guardrails_demo.ipynb`):

- G1 comes from GR2. We kept the list of patterns and placeholders and the PPSN and
  Eircode patterns, but made the phone pattern Irish-only, added URLs, and dropped the
  card and IBAN checks. We also used the GR5 idea of logging what happened instead of
  what the user typed, but just print a short summary rather than using a database.
- G2 comes from GR1. We kept the normalising, the control-character and invisible-character
  handling, and the 5,000 limit (which we checked against our data). We added the model
  name check and dropped the minimum length, repeated-character and mostly-digits checks.
- G3 comes from GR4. We kept `decide_with_abstention` but added the known-words check
  because of our Decision Tree, and chose 0.75 from our own data instead of using 0.70.

We didn't use GR3 (rate limiting) or GR6 (security headers and consent), and we used
pytest for our tests instead of the notebook's `check()` function. Using Irish formats in
G1 was our own choice, since our users are in Ireland

## Production baseline

- Debug is off (`DEBUG = False` in `config.py` and `debug=False` in `app.py`)
- There are no secrets, but all settings come from environment variables and `.env` is
  git-ignored
- `.env.example` lists the setting names without values
- `.gitignore` leaves out `.env`, `__pycache__`, logs and the IMDB dataset
- 400, 404, 413 and 500 errors show our own page (`templates/error.html`) with no error
  details or user text
- Requests over 64 KB get a 413 page
- It runs under waitress with `python serve.py`

On a real host we'd also need HTTPS, an EU region (so access logs with IP addresses stay
in the EU), and short log retention. The app doesn't keep anything in memory between
requests, so running more than one process wouldn't cause problems

## Limitations

- G1 misses names, numbers written as words, non-Irish phone numbers and look-alike letters.
- G2 has no rate limiting.
- G3 can't spot sarcasm or negation. On the adversarial reporting half it held back 12 of
  15 reviews, but the 3 it answered were all wrong
- The Decision Tree can be confidently wrong (it called "Amazing amazing great great
  film." 100% Negative) and G3 can't catch that.
- The models were saved with slightly different scikit-learn versions, so you might see a
  warning when they load. It still works
- Our test sets are small (15 reviews per half), so a difference of one or two reviews
  doesn't mean much.

## Data

The test sets are in the `data` folder (see `data/README.md`):
- `a2_easy.csv` and `a2_adversarial.csv` - our A2 test sets, 30 reviews each
- `a2_guardrails.csv` - 8 made-up reviews for testing the guardrails, 6 with fake personal data