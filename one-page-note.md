# One page note — Arpit Kumar Dubey

## What I made

A small assistant which answers questions from one PDF, on the same
computer. I used the CBIT B.E. AI and Data Science syllabus PDF,
42 pages, public file. Every answer shows the page number and the
exact lines from the PDF. If the answer is not in the PDF, it is
supposed to refuse. I say "supposed to" because my testing shows it
does not refuse every time. Details below, I am not hiding that.

## Tools I used

Python, pypdf to read the PDF, scikit-learn TF-IDF to find the right
chunk, and Qwen2.5-0.5B-Instruct (GGUF, 469 MB) running locally
through llama-cpp-python. No paid API, no cloud model. I also used
an AI coding assistant for help with code and cleaning my writing.

Time I spent: about 3 to 4 hours in total, including downloading the
model, writing the test questions, and running the tests two times.

## My results (25 questions: 10 easy, 10 hard, 5 not in the PDF)

|  | Before | After |
|---|---|---|
| Chunk size | 800 chars | 350 chars |
| Correct | 16/25 (64%) | 19/25 (76%) |
| Average time per question | 8.2 sec | 6.3 sec |
| Hallucination rate | 36% | 24% |
| Peak memory | about 777 MB | about 779 MB |

The one change I made was smaller chunks. It helped because the
right lines were not buried inside big chunks, so the model got
cleaner text to read. Full sheet is in results/evaluation.csv.

## My 3 worst failures, and what I will fix next

1. "How many students took admission in 2025?" — it answered
   "1,000,000". Fully made up. Fix: raise the refusal level, and
   check that any number in the answer actually appears in the
   source lines before showing it.
2. "On which date does the semester exam start?" — it invented
   "December 10th". Same fix as above. Dates and fees are exactly
   where guessing is dangerous.
3. "Who is the principal and his phone number?" — it gave a phone
   number and called the institute itself the principal. The number
   may be from the PDF footer, but the answer is still wrong.
   Fix: a slightly bigger model (1.5B) should read better, and I
   should show the source lines above the answer, not below.

## University list (Part C)

I scored 25 private universities out of 25 on five simple things:
student size, tech programmes, ranking/name, city industry, and how
digital they already look. Scores are my judgement from public
information, not official numbers. Full sheet: results/universities.csv.

Top 5 came out as VIT Vellore, SRM Chennai and Amity Noida (23 each),
then Manipal and Bennett (21 each). They rank high because they have
big student numbers, strong CSE/AI programmes, and already use
digital systems, so an on-device assistant fits them first. Bennett
scores well on tech and city even though it is smaller.

## My week one plan, if selected

Day 1-2: understand the team's current work and set up properly.
Day 3-4: fix the refusal problem above, test again with 25 questions.
Day 5-7: add 2-3 more document types and a simple web page for
asking questions, then show a small demo to the team and take feedback.

I have my final semester papers in January 2027. I can do interviews
and assessments now, and join properly after my papers.
