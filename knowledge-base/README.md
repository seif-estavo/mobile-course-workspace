# Mobile course knowledge base

This knowledge base indexes the supplied CSE431 lectures, lab sheets and lab explanation slides. You write the project code. The assistant finds the relevant course pages, explains the technique and gives you a manageable next step. Your later instruction permits necessary extensions if the assistant first identifies them as "Beyond the slides" and explains why they are needed. The Quiz Arena task plan is in [plan/README.md](../plan/README.md).

The source set contains **23 PDFs and 800 physical PDF pages**: 10 files in `lecs` (including the lifecycle supplement), 6 sheets in `labs`, and 7 explanation decks in `labs-explain`. There are 65 mapped technique entries. Lab 7 has an explanation deck but no accompanying sheet in the supplied folders.

## Where to look

| Reference | Purpose |
| --- | --- |
| [Techniques and directions](TECHNIQUES.md) | Find the course technique, reading pages, implementation direction and pitfalls for a project requirement. |
| [Lab progression](LAB_PROGRESSION.md) | See what each cumulative lab adds, its task pages, and which activities are optional or inconsistent across sources. |
| [Complete page index](PAGE_INDEX.md) | Look up any lecture/lab and its individual pages. |
| [Source issues and limits](SOURCE_NOTES.md) | Resolve pagination differences, outdated references, diagram-only pages and gaps in the supplied PDFs. |
| [Source manifest](manifest.json) | Exact file paths, page counts and source hashes for detecting changed PDFs. |
| [Topic data](topics.json) | Machine-readable topic mapping. |
| [Extracted source text](sources/) | Text from every PDF page, with a link to the original page. |

## How guidance will work

For each part you send:

1. **Read:** name the exact lecture/lab file and PDF page(s), starting with the smallest useful reading.
2. **Technique:** explain what the course method does and why it fits this requirement.
3. **Direction:** identify the widget/data owner and give the next small steps for you to implement.
4. **Check:** state what you should see or try after writing it.
5. **Review:** when you share code or errors, explain the problem using the same course material.

Example: “Read `labs-explain/Lab 3.pdf`, PDF pp. 7–10, and `labs/Lab_3.pdf`, PDF p. 3. We use controllers stored in State and a Form key because the entered text and validation state must survive rebuilds. Your next step is to create the Sign Up StatefulWidget, declare those objects and add dispose. Check that the screen opens without errors before adding the field validators.”

No project implementation is generated or edited unless you explicitly change the learning arrangement. Small conceptual explanations and diagrams are fine; the default is guidance, not completed solutions.

## Course boundaries

- Use the techniques actually demonstrated in these PDFs. A package named in a comparison or external link is not a complete taught recipe.
- Preserve a lab's explicitly required widget/pattern even when the app name, topic, colors and wording change.
- Distinguish required tasks, optional experiments, bonuses and lecture-only topics. Do not add unrelated features or architecture.
- If a requested feature has no demonstrated course method, say so and identify the closest supported material. Necessary extensions are allowed with advance explanation under your latest instruction; do not invent page references or silently bring in an outside tutorial.
- Treat differences between documents as source issues. Explain the exact conflict; seek clarification only if it affects the user's current task.
- Course examples are evidence of what was taught, not verification of today's package versions, external API availability, service quotas or pricing.

## Page numbering and source checks

“Page” always means the **1-based PDF viewer page**, including cover pages. Printed footer numbers sometimes differ. Extracts preserve the printed footer when it is text. Example: Lecture 5 PDF pp. 39–40 have printed slide numbers 42–43.

Use a technique entry to locate a topic, then read its source passage before giving precise advice. Look at the original PDF when a diagram, screenshot or spatial code layout matters. The extracts are searchable reference material, not compilable example files. Two image-only lifecycle pages have separately labeled visual transcriptions.

Search locally with `rg -n -i 'keyword' knowledge-base/TECHNIQUES.md knowledge-base/sources`. Each source section starts with its PDF page number. If the PDFs change, compare the manifest hashes and refresh the affected index, extracts and topic notes.
