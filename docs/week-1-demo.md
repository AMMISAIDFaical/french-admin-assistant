# Week 1 demo video script

Target length: about 2 min 30 s.

## 1. The problem and the user (40 s)

**Show:** the top of the README on GitHub.

> Hi, I'm Faiçal. Imagine you are a foreign student in France and you want to become a
> micro-entrepreneur. Which residence permit do you ask for? Which documents? In what order?
> Today, students piece the answer together from Facebook groups, YouTube videos and chatbots
> that don't know their situation. My users are these students, mostly from Algeria, Tunisia
> and Morocco. Their nationality matters, because bilateral agreements can change their path.

## 2. What I am building (40 s)

**Show:** "How it will work" in the README.

> I'm building a website that asks six questions, then gives you your steps, your documents and
> the official links. Two rules guide it. First, official sources only, each with its link and
> the date it was checked. Second, if the sources don't cover your case, it says "I don't know".
> So the language model never decides a fact. Plain Python rules do that. The model, which I
> host myself, understands the question and phrases the answer.

## 3. The 8-week pace (25 s)

**Show:** the 8-week plan table.

> I have eight weeks. This week is setup. Weeks 2 and 3 are for prompts and choosing a local
> model. Weeks 4 and 5 are the rules and the search over official pages. Week 6 is the website,
> week 7 is Docker, and week 8 is the launch.

## 4. Why Python, and its pitfalls (30 s)

**Show:** `pyproject.toml`, then `uv.lock`.

> I chose Python because I know it, it has the strongest libraries for local models, plus
> FastAPI and pytest, and AI coding agents support it well. It has pitfalls: it can be slow,
> environments drift, and type errors only show up at run time. So I use a uv lock file, ruff,
> type hints, and tests from day one.

## 5. What works today (15 s)

**Show:** `uv run pytest` in a terminal, then the green CI run on GitHub.

> Today I have the repository, one passing test, and checks that run on every push.
> Next week, I start talking to models. Thanks for watching.

## Before recording

- [ ] The CI run is green.
- [ ] The repository is public.
- [ ] Browser zoom and terminal font are large enough to read.
- [ ] No private tabs, notifications or tokens are visible.
