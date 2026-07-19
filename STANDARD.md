# Introduction
This `STANDARD.md` file represents the standards that I will adhere to while building upon this project. The purpose of these documented standards is to make sure that the "feel" of the project remains consistent throughout its expected multi-year journey. It is primary for the writer's reference, but you may use it to critique certain portions of the project should they fail to meet the standards placed in this document

# 1. Learning Philosophy
The ideal end goal for each module is to contribute to a project, whether partially or whole. The idea being that something is not worth learning if it does not generate a marketable outcome (project).

# 2. Overall Learning Project Upkeep Standards
1. Frequency of review should be 2 months / 1 day taken for previous review. Meaning that if the previous review took 1 day, the next review will be in 2 months.
2. As an MVP, what content should be covered will be based SOLELY on what I think is required to get a job. Beyond v1.0 it will involve an automated process of perusing public job descriptions
3. There will be an additional goal on learning how to be a Forward Deployed Engineer, meaning to say this learning project will not be entirely (but still mostly) technical.
4. When committing updates to the repo, keep the topics separate. (e.g. Don't put material addition and typo fixing in the same commit)
5. Commit messages should use `fix:` for fixing typos or adding addendums or corrections to previous material. `feat:` should be used for general inclusion of new content, new material.
6. All markdown files need to include a (Last Updated: 19 Jul 2026) along with a small section of the latest changes.
7. Include by the second commit, the usage of a:
    - Markdown Linting Tool
    - Link Checker
    - Spell Checker
    - GitHub Action or pre-commit hook tool to handle the above 3

# 3. Curriculum Structure 
The curriculum will focus on building an inverted T-shape knowledge base in multiple stages.
The first stage will focus on "adequate exposure", which means enough about the topic to build a reasonable beginner project. A rule of thumb is whatever GPT-5 can spit out when you prompt it for a general learning roadmap for an AI engineer over 2 years will suffice.
The second stage will focus on "knowledge deepening", which means that topics will be diven deeper into. A rule of thumb is that what is taught should be expected by someone who may be assigned to coach a new joiner in a company. In this stage, modules may repeat themselves but with deeper topics in which case I should name them with roman numerals (Python II). Topics like refactoring codebases, tradeoffs between X vs Y, software architecture, management (if I intend to expand into a manager roadmap) should be put here.
The third stage will focus on "differentiation", which means that topics here will make you the "resident expert" in a company with a team of people in your field. A rule of thumb is that what is taught here will be hard to learn from books/Udemy courses and practically impossible to extract from ChatGPT.

# 4. Repo Structure
The primary repo structure as of 21-Jul-2026 will look something like this (more files may be added to main/ in the future as per the needs of the project)
```
main/  
├── README.md  
├── roadmap.md  
├── consolidated-resources.md  
├── projects/  
|   ├── 01-python-script/
|   └── 04-... 
└── modules/  
    ├── 01-python/  
    ├── 02-math/  
    ├── 03-fastapi/  
    └── 04-...  
```
# 5. Module Structure
The module structure as of 21-Jul-2026 will look something like this (more files may be added to main/ in the future as per the needs of the module)
```
01-python/  
├── README.md  
├── resources.md  
└── lecture-notes/  
    ├── 01-basic-syntax.md 
    ├── 02-data-types.md
    ├── 03-loops.md
    ├── 04-...
    └── exercises/  
        ├── 00-solution-outcomes.md <-This is where I will put either direct answers or expected outcomes of below code files.
        ├── 01-syntax-error.py
        ├── 02-incorrect-loop.ipynb
        └── assets/ <- This is where I will keep any assets (png images) that are needed for 00-solution-outcomes.md
    
```

# 6. Module Necessary Info
In the README file of the module, include this information
1. Module Overview - One paragraph (or more) describing what the module covers
2. Learning Objectives
3. Subtopics (try not to expand into sub-sub topics)
4. Learning Outcomes (generally tie to a project)

# 7. Lecture Notes Standards / Format / Style
1. Lessons should try to follow a sequential (build up on the previous lesson) style, to keep the reader engage and help quickly form connections
2. Use code examples, case studies, links, personal anecdotes where necessary.
3. Exercises that come in a code files are required to be obvious when a test has passed. May use `/assets` to attach screenshot of expected outputs from the code files
4. Exercises should be included where necessary, in the form of code stubs with comments telling you what you need to do. Whether to use `.py` or `.ipynb` files is up to my discretion.

# 8. Project Standards / Format / Style
We will use the project example of deploying a Large Language Model in a cloud-hosted VM (such as EC2) and serving it as an API via FastAPI.
1. The project's main priority is to be able to demonstrate a job skill. (e.g. The concept of having actually productionized/released/deployed something for public usage is a very big plus in any AI Engineer's portfolio.)
2. Optional good-to-haves for a project include the following (in order of importance):
    - Solve a real world problem (e.g. My organization does not trust sending their data via API to the LLM companies, therefore we want to deploy an open-source LLM locally)
    - Forces the user to encounter problems not easily solved by referencing a book (e.g. How to make the LLM inference at an acceptable speed / fit into a smaller device with less VRAM / handle concurrent queries)
    - Has real market value / something someone is willing to pay for (e.g. My client is in the National Security sector, hence data cannot leave the campus, therefore a locally hosted model is needed.)
3. The projects should NOT dictate the structure of the course. Do not force an advanced topic (like kv caching) early onto the roadmap because the project demands it. Instead, adjust the success criteria of the multi-module project at that point. (e.g. Remove token per second or "fits in X GB VRAM" as a criteria if the learning path has not reached Model Optimization yet.)

# 9. Resource Standards
1. There are 3 levels of resource: Free, ???, and Paid (I'll let you guess what ??? means).
2. No matter what the product is, I MUST have at least briefly went through it before. (This will set you aside from other courses that use AI to generate resources)
3. For Free, ??? and Paid resources, give a brief introduction to the resource which includes
    - Brief description of the contents of the resource
    - Why this is important
    - How I should use the resource (e.g. Read through and get the theory, Perform the exercises, Get a general idea of what is there)
4. For Paid resources, find out how much it costs and label accordingly

# 10. Disclosures
1. If AI is used to directly write content, it must be disclosed. In the case of the writing, the portion must be prefaced with (Written by AI). Adversarial Critics that I plan to use to give me feedback before the project gains traction must be labelled as AI. Sometimes I will use AI for idea generation, but I will end up rewriting it in my own words or coming up with an adjacent idea.
2. I may reference the resource material I list down in my lessons. To a certain extent it may even slightly adjust the structure of the lessons if I feel the narrative and sequencing of the lessons are appropriate.