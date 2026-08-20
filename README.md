# Can an LLM predict the results of a consumer survey?

Three notebooks accompanying the article *How to Run Market Research With AI Without Fooling Yourself, or Why LLMs Can't Not Have an Opinion*.

They walk through three ways of asking a language model to anticipate the outcome of a packaging test, and show what each of them actually produces. The same photo, the same question, the same price, three different winners.

| # | Notebook | Method | What it shows |
|---|---|---|---|
| 01 | [`01_silicon_sampling_naive.ipynb`](01_silicon_sampling_naive.ipynb) | Silicon sampling, naive | 100 identical calls collapse to a single answer |
| 02 | [`02_silicon_sampling_quota_control.ipynb`](02_silicon_sampling_quota_control.ipynb) | Silicon sampling with personas | Demographic quotas move the collapse, they do not remove it |
| 03 | [`03_distribution_elicitation.ipynb`](03_distribution_elicitation.ipynb) | Distribution elicitation | One call returns a plausible distribution, but segments are unstable |

## Quick start

1. Open a notebook in Colab (badges below).
2. Add your key under **Secrets** (key icon in the left panel) as `OPENAI_API_KEY`.
3. Upload `coffee.png` to `/content/`, or point the `IMAGE` constant at your own image.
4. Run the cells top to bottom.

Notebook 01 costs a few cents. Notebooks 02 and 03 cost slightly more because the image goes into every call. Set `N = 10` while testing.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/staniszewskimarek/llm-survey-simulation/blob/main/01_silicon_sampling_naive.ipynb) 01 Silicon sampling, naive

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/staniszewskimarek/llm-survey-simulation/blob/main/02_silicon_sampling_quota_control.ipynb) 02 Silicon sampling with quota control

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/staniszewskimarek/llm-survey-simulation/blob/main/03_distribution_elicitation.ipynb) 03 Distribution elicitation

## What each notebook does

**01. Silicon sampling, naive.** Asks the model the same question one hundred times, each in a separate API call with no memory and no history. Every answer is treated as one respondent. Reports the distribution of choices and, more importantly, the number of distinct justifications. In our run all one hundred calls returned the same variant, with the answers differing only in word order.

**02. Silicon sampling with quota control.** The same thing, but each call carries a persona drawn from a quota-controlled sample of 100 (gender, age, place of residence). Adds a breakdown by segment. In our run this produced 93 percent on a single variant, with women and men agreeing to the percentage point.

**03. Distribution elicitation.** Instead of asking the model to be a respondent, asks it to be a researcher and give the percentage distribution directly, for the whole sample and by segment. Repeats the call five times and reports the spread across runs, because one call is one draw rather than an estimate.

## Notes on method

Quotas are controlled marginally, that is separately for each attribute, which is what most online panels do on small samples. Expect small and noisy cells when you break the results down.

`random.seed(42)` in notebook 02 fixes the sample, so two different models receive identical respondents in identical order. Remove it if you want a fresh sample.

The extraction of the chosen letter is pattern based, because models rarely answer with the bare letter. All three notebooks report how many answers could not be parsed. If that number is high, look at the raw text before trusting the counts.

Notebook 03 repeats the call five times for a reason. In our runs the total-level result was stable, but in five out of nine segments the winning variant changed from run to run.

## Requirements

Python 3, `openai`, `pandas`, `numpy`, `matplotlib`. All preinstalled in Colab except `openai`, which the first cell installs.

The notebooks use `gpt-4.1` by default. Any model supporting Chat Completions with image input will work; change the `MODEL` constant.

## What this is not

These notebooks do not validate whether the numbers are correct. There is no ground truth here, only three ways of generating an estimate. Before taking any of these outputs to a decision maker, ask three experienced people on your team to fill in the same blank table on paper. Quite often they will guess just as well, and that comparison is the only baseline that matters.

## Related

- Article on Medium: *(link)*
- Polish version: *(link)*
- Previous study, three models predicting a real B2B survey in Brazil and Colombia before fieldwork: *(link)*

## Licence

MIT. Use freely, attribution appreciated.

---

Marek Staniszewski, [Heuristica](https://heuristica.pl)
