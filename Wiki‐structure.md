# CotuAmplicon Wiki structure

## Top-level design principle

The wiki should be written as a **self-sufficient operational manual** for new users.

It should assume that the reader:
- may be new to GitHub
- may be new to Linux
- may be new to amplicon data processing
- may not know your laboratory conventions
- may not be able to contact the team for help

Therefore, every page should answer four questions:
1. What is this step?
2. Why is it needed?
3. What does the user do exactly?
4. What can go wrong and how is it fixed?

---

## Recommended page structure

### 1. Orientation pages
1. `Home`
2. `01.-What-CotuAmplicon-is`
3. `02.-Before-you-start`

### 2. Setup pages
4. `03.-Installation`
5. `04.-Input-files`
6. `05.-Quick-start`

### 3. Full workflow pages
7. `06.-Full-step-by-step-workflow`
8. `07.-Understanding-the-outputs`

### 4. Support pages
9. `08.-Troubleshooting`
10. `09.-FAQ`
11. `10.-Error-index`
12. `11.-Decision-trees`

### 5. Reference pages
13. `12.-Parameter-reference`
14. `13.-Barcode-and-linker-logic`
15. `14.-Consensus-and-curation-logic`

### 6. Operational pages
16. `15.-Using-demo-data`
17. `16.-Running-on-a-server`
18. `17.-Updating-the-workflow`
19. `18.-Release-notes-and-versioning`

---

## What each page should do

### Home
Repository-independent wiki homepage.
Must answer:
- what this wiki is
- who it is for
- where first-time users should start
- where users should go when something fails

### 01.-What-CotuAmplicon-is
Explain:
- what the workflow does
- what problem it solves
- what types of data it supports
- what it is not meant to do

### 02.-Before-you-start
Checklist page.
Should include:
- required software
- required input files
- naming conventions
- file size expectations
- whether the user has enough disk space
- whether FLASH / VSEARCH / BLAST are available

### 03.-Installation
Detailed installation page.
Should include:
- Conda installation
- environment creation
- environment activation
- tool checks
- common installation failures

### 04.-Input-files
Detailed format specification.
Should include:
- read file types
- barcode.csv format
- primer.csv format
- config file
- examples
- common input mistakes

### 05.-Quick-start
Shortest route to a first run.
Should include:
- minimal commands
- minimal interpretation of outputs
- where to go next

### 06.-Full-step-by-step-workflow
Main manual.
This is the most important page after Home.
Each step should include:
- command
- explanation
- expected output
- common errors
- validation points

### 07.-Understanding-the-outputs
Output interpretation page.
Should explain:
- which files are primary outputs
- which files are diagnostic outputs
- which summaries must be checked first
- what unusual output patterns mean

### 08.-Troubleshooting
Narrative troubleshooting page.
Should group problems by stage:
- installation
- QC
- merge
- trim
- divide
- consensus
- curation

### 09.-FAQ
Short, practical answers to common questions.

### 10.-Error-index
Alphabetical or keyword-indexed error page.
Examples:
- `FLASH executable not found`
- `barcode file must contain columns`
- `Output directory already exists`
- `primer_pass very low`
- `barcode_valid = 0`

### 11.-Decision-trees
Decision-oriented page.
For example:
- If `primer_pass` is low, check X, Y, Z
- If `barcode_valid = 0`, check mode, barcode table, linker logic
- If no consensus files appear, check VSEARCH and minsize

### 12.-Parameter-reference
A dense reference page.
Must explain every important argument and config field:
- adapter
- barcode_mode
- strict_barcode
- barcode_required
- max_primer_mismatch
- search_window_extra
- identity
- minsize
- topn
- min_length
- max_n_fraction

### 13.-Barcode-and-linker-logic
This page is especially important for your workflow.
It should explain:
- barcode mode
- repeated barcode logic
- linker/adaptor role
- barcode-missing reads
- why real data may deviate from ideal structure

### 14.-Consensus-and-curation-logic
Should explain:
- why consensus is extracted
- what VSEARCH is doing
- what minsize means
- what topn means
- why flagging is not the same as biological truth

### 15.-Using-demo-data
Should walk through the demo dataset.
This is useful for first-time users.

### 16.-Running-on-a-server
Should explain:
- file paths
- permissions
- long runs
- output directories
- how to resume safely
- basic cluster/server habits

### 17.-Updating-the-workflow
For contributors.
Should explain how to update scripts and docs.

### 18.-Release-notes-and-versioning
Track version changes and major workflow behavior changes.

---

## Writing rules for the wiki

### Rule 1
Never assume prior lab knowledge.

### Rule 2
Every command must be accompanied by:
- what it does
- what it needs
- what it produces

### Rule 3
Every page should include a “common errors” or “common misunderstandings” section.

### Rule 4
Important output tables should be explicitly explained.

### Rule 5
Do not hide real-data messiness.
Document barcode-missing reads, malformed inputs, and ambiguous outputs.

### Rule 6
Prefer one problem per heading.
This makes the wiki searchable and easier to maintain.

### Rule 7
Whenever a user asks the same question twice, that answer belongs in the wiki.

---

## Suggested future special pages

You may later want to add:
- `19.-BLAST-workflow`
- `20.-Building-a-reference-database`
- `21.-Interpreting-barcode-not-in-table-patterns`
- `22.-Known-limitations`
- `23.-Case-studies`
