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

## Detailed guide for reviewers

### What this project is
I am Arpit Kumar Dubey from Prayagraj, a final-year B.Tech CSE student at United Institute of Technology. For the Reducate.ai AI and Data Science internship assignment, I built a small campus assistant that runs fully on a laptop. There is no paid API and no cloud key. It reads a 42-page syllabus PDF, searches it, and answers with the page number and the exact lines it used, so anyone can check the answer in seconds.

### How it works, step by step
1. The syllabus PDF text is split into small chunks, and each chunk keeps its page number.
2. When you ask a question, TF-IDF search (scikit-learn) finds the chunks that match your words best.
3. A local Qwen2.5 0.5B model (llama-cpp-python, GGUF file) writes a short answer using only those chunks.
4. The answer is printed with its source page and exact supporting lines. If the PDF does not contain the answer, it says so instead of guessing.
5. If the model file is missing, the program still shows the best matching lines directly, so it runs on a small laptop too.

### How to run it
The full project (app.py, evaluate.py, universities.py, questions, data, results and docs folders) is inside `reducate-assignment.zip` in this repository. Download and unzip it first, then:

```bash
cd reducate-assignment
python3 -m venv .venv
.venv/bin/pip install pypdf scikit-learn pandas llama-cpp-python
mkdir -p models
curl -L -o models/qwen2.5-0.5b-instruct-q4_k_m.gguf https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct-GGUF/resolve/main/qwen2.5-0.5b-instruct-q4_k_m.gguf
.venv/bin/python app.py "How many credits is Linear Algebra and Calculus?"
.venv/bin/python evaluate.py
.venv/bin/python universities.py
```

The model download is a one-time step of about 469 MB. The syllabus PDF is already in the `data/` folder inside the zip.

### Files in this repository
- `README.md` - this guide
- `reducate-assignment.zip` - the complete project: app.py, evaluation code, questions, data, results and docs
- `evaluation.csv` - all 25 test questions with answers, source pages and scores
- `universities.csv` - my scored list of 25 private universities
- `one-page-note.md` - tools used, time taken and my week-one plan
- `demo-run.txt` - a sample run of the assistant

### My results: 19 out of 25
I tested 25 questions: 10 easy, 10 hard, and 5 that are not in the PDF at all. After my first run I changed one thing, the chunk size, and ran everything again. The final score was 19 correct out of 25. The full question-by-question record is in `evaluation.csv`, so every score can be checked against the PDF page it came from.

### Universities list
Along with the assistant, I made a scored list of 25 private universities in `universities.csv`. Each university is scored so they can be compared side by side instead of only listed by name.

### AI help disclosure
AI tools helped me in coding and testing, and in cleaning up my writing. The idea, the test questions, the scoring and the final checking are mine. I checked the results myself and I can explain every part of this project.

### About me
- Name: Arpit Kumar Dubey, Prayagraj
- College: United Institute of Technology, Prayagraj (final-year B.Tech CSE, 2023-2027)
- GitHub: https://github.com/arpitdubey25
- LinkedIn: https://www.linkedin.com/in/arpit-kumardubey
- Portfolio: https://arpitdubey25.github.io/Portfolio/
