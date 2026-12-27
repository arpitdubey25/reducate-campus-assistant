# On-device AI assistant — my Reducate assignment

Hi, I am Arpit Kumar Dubey, final year BTech CSE student from Prayagraj.
This is my try for the AI and Data Science intern assignment.

The idea is simple. A college has lots of PDFs, like syllabus, rules,
notices. Students keep asking the same small questions. My assistant
reads one PDF on the same computer, finds the right page, and answers
from that page only. It also shows the page number, so anyone can check.
If the answer is not in the PDF, it says so instead of guessing.

No paid API is used. The small model runs locally on the machine.

## What I used

- Document: CBIT (Chaitanya Bharathi Institute of Technology) B.E.
  Artificial Intelligence and Data Science syllabus, 42 pages, public PDF.
  It follows the AICTE model curriculum.
  Source: https://www.cbit.ac.in/wp-content/uploads/2024/12/BE-B.Tech-AIDS_R22A-I-II-Sem-syllabus-17.03.2025.pdf
- Model: Qwen2.5-0.5B-Instruct, GGUF Q4_K_M file, about 469 MB.
  It is a 0.5 billion parameter model, so well below the 4B limit.
  It runs through llama-cpp-python on CPU.
- Search inside the PDF: TF-IDF from scikit-learn. I split the PDF into
  small chunks, then match the question with the closest chunks.
- Python, pypdf for reading the PDF, pandas only for the sheets.

Honest note: I also kept a fallback. If the model file is not present,
the program shows the best matching lines from the PDF directly. That
way it still runs on a small laptop, just the answer looks less smooth.

## How to run (should take under 10 minutes)

```bash
python3 -m venv .venv
.venv/bin/pip install pypdf scikit-learn pandas llama-cpp-python
# download the model file (one time, about 469 MB)
mkdir -p models
curl -L -o models/qwen2.5-0.5b-instruct-q4_k_m.gguf \
  https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct-GGUF/resolve/main/qwen2.5-0.5b-instruct-q4_k_m.gguf

.venv/bin/python app.py "How many credits is Linear Algebra and Calculus?"
.venv/bin/python evaluate.py      # runs my 25 test questions
.venv/bin/python universities.py  # makes the university sheet
```

The PDF is already in the `data/` folder, so no need to download that.

## Files

- `app.py` — the assistant
- `evaluate.py` + `questions.json` — my 25 test questions and scoring
- `universities.py` — my scored list of 25 private universities
- `results/evaluation.csv` — all 25 questions, answers, pages, scores
- `results/universities.csv` — the university sheet
- `docs/one-page-note.md` — tools, time, my week one plan
- `docs/pitch-script.md` — script for my 3 minute demo video
- `docs/intro-script.md` — script for the short 1-2 minute intro video

## My test results

See `results/evaluation.json` for the full numbers. In short, I tested
25 questions — 10 easy, 10 hard, 5 which are not in the PDF at all.
Then I changed one thing, the chunk size, and ran everything again.
The before and after numbers are in the one-page note.

## AI tools disclosure

I used an AI coding assistant to help me write and check parts of the
code and to clean up my writing. The idea, the questions, the scoring
and the final checking are mine, and I can explain every part.
