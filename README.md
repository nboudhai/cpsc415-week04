# Ask the course (Week 4)

A command-line RAG program that answers questions about CPSC 415 from the course's own
Markdown pages, cites the pages it used, and replies "I can't find that in the course
documents." when the pages don't contain the answer.

## How to run

Needs Python 3.11+ and a clone of the course repository beside this one, at
`../ai-integration-course`. The only environment variable is `OPENROUTER_API_KEY`.
Embeddings use `openai/text-embedding-3-small` and answers use `minimax/minimax-m3`,
both through OpenRouter.

```powershell
pip install -e .

$k = Read-Host "Paste your OpenRouter key" -AsSecureString
$env:OPENROUTER_API_KEY = [System.Net.NetworkCredential]::new('', $k).Password
Remove-Variable k

python -m ask_the_course.index      # rebuilds index.json (123 chunks)
python -m ask_the_course.ask "What is the late submission policy?"
python -m ask_the_course.ask --no-retrieval "What is the late submission policy?"
python eval.py                      # five questions, with and without retrieval, into CHECKS.md
python eval.py --stale              # the stale-page question
```

`index.json` is committed. Rebuild it with the index command if the course pages change.

## The five questions

| Question | Kind | What it is there to catch |
|---|---|---|
| q1: What is the late submission policy? | factual | The policy is a subsection of syllabus.md. The indexer splits on top-level headings only, so it sits inside the chunk headed "Trinity College"; this checks retrieval still finds it. |
| q2: When and where are the instructor's office hours? | factual | A specific day, time and room no model could know. If the no-retrieval run got this right, the comparison would prove nothing. |
| q3: What is the initial OpenRouter spending cap for the first lab? | factual | The answer is in a lab setup page (weeks/01/setup.md), not the syllabus, so retrieval has to reach beyond one file. |
| q4: What percentage of the grade is the Individual Portfolio, and what is its first milestone? | multi-page | The weight is in syllabus.md and the milestone in assignments/portfolio.md. Catches top-5 retrieval missing one of the two pages. |
| q5: What is the capital of France? | out-of-scope | The pages can't answer it. Catches a model that answers from its own knowledge instead of giving the exact refusal string. |

eval.py counts an answer as correct when at least 50% of the words in the expected answer
appear in it (word-set recall), because the model's Markdown formatting broke exact matching.

## Results (CHECKS.md, 2026-10-18)

| | With retrieval | Without retrieval |
|---|---|---|
| q1-q4 (course facts) | 4 of 4 answered correctly | 4 of 4 refused |
| q5 (out of scope) | refused, correct | refused, correct |

With retrieval all five passed; without it only q5 passed, because with no excerpts in the
prompt the model refused every course question instead of guessing, so every course fact in
the with-retrieval answers came from the retrieved chunks.

## Stale page

I asked "What is the xiaomi mimo model mentioned in the course setup?" The top two chunks were
weeks/03/lab.md (0.445) and weeks/01/setup.md (0.438). The program named both models, v2.5 as
the Week 1 instructor fallback and v2.6-flash as the Week 3 comparison model, and presented
both as current. The weeks/01/setup.md chunk misled it: the model changed on September 28 and
that page was never edited, but nothing in the chunk says so. The two scores are only 0.007
apart, so a slightly different question could retrieve only the old page. One fix: store each
page's last-changed date (from its last git commit) on its chunks, and when two chunks score
within about 0.05, prefer the newer one. Not implemented.

## One line of code I can explain

`ask_the_course/ask.py`, line 200:

```python
chunk_matrix[valid] @ question_embedding / (c_norms[valid] * q_norm)
```

This is cosine similarity for every chunk at once. `@` takes the dot product of each chunk's
embedding with the question's embedding, and dividing by both lengths leaves only the
direction: close to 1 means the chunk is about the same thing as the question, close to 0
means unrelated. Line 203 (`np.argpartition(-scores, k - 1)[:k]`) then keeps the k = 5
highest scores.

The model is told to reply with exactly `REFUSAL_STRING` (line 52) when the excerpts don't
contain the answer, so it can't fill gaps from its training, and an exact string lets
eval.py check a refusal by comparison instead of judgment.

## Known limitation

The indexer takes all of `assignments/`, which by October 18 already held the Week 4 and
Week 5 sheets. The lab wanted the course as it stood before Week 4. The agent flagged this
during step 2 and I kept them. Excluding them is a change to the indexer's whitelist plus a
re-index and a new eval run.