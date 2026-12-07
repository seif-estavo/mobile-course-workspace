# Source issues and limits

These notes prevent ambiguous or incomplete source material from turning into unsupported project directions. References use the IDs in [PAGE_INDEX.md](PAGE_INDEX.md).

| Issue | Evidence | How to use it |
| --- | --- | --- |
| Printed slide numbers differ from PDF pages | L3 PDF p.54 prints 64; L5 PDF pp.39–40 print 42–43; L9 PDF p.43 prints 65 | Give the PDF page first. Add a printed number only when checked on that page. Never apply a single offset to an entire deck. |
| Lecture labels and filenames differ | L9 title page says Module 8; later footers identify Lecture 9 | Identify it by its actual filename, Lec9-State_Management.pdf. |
| The roadmap is broader than the supplied slides | L4 ends at minimal WebView p.53 despite lifecycle/Wi-Fi Direct promises; LC is the separate lifecycle supplement | Teach the content actually included. No Wi-Fi Direct implementation pages were supplied. |
| Some sections have been removed | L4 jumps from HTTP client overview to organization/FutureBuilder; printed numbers also jump | Do not cite imagined intervening client implementation pages. Use the detailed E3 worked Dio example. |
| Firebase coverage is shorter than its roadmap | L6 has 43 PDF pages; FCM appears at pp.37–39 and rules at pp.40–42 | Do not claim the file supplies full examples of every notification state or emulator setup advertised on roadmap pages. |
| Testing is in the L9 title but has no tutorial section | L9 ends at PDF p.63 with state-management comparisons | E7 offers solved review exercises; it is not an automated Flutter testing tutorial. |
| Mentioned tools versus demonstrated implementations | L9 pp.23,62–63 compare Riverpod/GetX/Redux; L5 pp.47–48 compare MVI | Provider and Bloc/Cubit have detailed L9 walkthroughs. A comparison mention alone does not support importing a complete implementation from memory. |
| Lab 1 key mismatch | S1 p.7 defines node_weights, then reads nodeWeights | Point out the mismatch. Use one consistent key spelling when the user implements it. |
| Lab 2 theme task status differs | S2 pp.3–4 lists Task 2 normally; E2 pp.39–49 calls it bonus and teaches it after Task 3 | Explain both; ask about grading only when that choice matters to the requested work. |
| Lab 4 ViewModel status differs | S4 p.1 calls ViewModel bonus; S4 p.5 lists Task 5; E4 pp.34–40 presents the refactor | Do not omit it or assert mandatory status from conflicting labels alone. |
| Lab 4 cross-references are stale | S4 p.4 attributes safe flag images/live data to Lab 4 although they were introduced in S3; S4 p.5 cites printed slides 42–43 | Use S3 p.6 for safe images and L5 PDF pp.39–40 for ViewModel/View. |
| Lab 5 retains an older identity helper | S5 p.5 says UserIdentity.isSignedUp(); S5 pp.3–4 establishes Firebase Authentication; E5 p.45 starts with FirebaseAuth.currentUser | Flag the mismatch; use the auth-based explanation when following the new Firebase task flow. |
| Lab 6's title/introduction overstates its tasks | S6 mentions Google Map and photos/camera; its four task bodies cover sensors, calibration, shake and a nearby list | Do not add map/camera features as implied requirements. Map material exists separately at L7 pp.51–58. |
| Lab 6 permission reference is incomplete | S6 p.4 refers to Android location permissions “shown above”, but no location manifest block appears earlier in that sheet | Use E6 p.30 and L7 p.47 for the actual declarations. |
| Initial fetch example has limited state distinction | S3 p.6 uses empty list → spinner and prints fetch errors; L9 p.22/E4 p.29 distinguish more states | Explain the exact stage the user is doing; do not describe the initial example as complete failure/empty-state handling. |
| Image-only lifecycle material | LC pp.10–11 contain almost no extractable text but have lifecycle diagrams | Both pages were visually inspected; labeled visual transcriptions are stored in sources/LC.md. Use the PDF for the diagrams. |
| Extracted code preserves PDF layout | Two-column examples and screenshots can interleave or lose text | Use extracts to locate evidence. Inspect the original page before interpreting ambiguous code; do not copy the extraction as a compilable file. |
| External references have not been fetched | Course URLs, service claims and dependency versions are preserved as supplied course content | No web tutorials or live API checks were used to extend this knowledge base. If a real compatibility issue arises later, distinguish course evidence from any separately authorized investigation. |

## Visually checked lifecycle pages

LC p.10 compares app lifecycle with widget lifecycle. It shows StatelessWidget constructor → build, and StatefulWidget createState → initState → didChangeDependencies → build, with didUpdateWidget for parent updates and dispose on removal. These are the diagram's teaching labels, not a guarantee that every rebuild runs the entire chain.

LC p.11 illustrates resumed → inactive → hidden → paused and the visibility/input meaning of those labels. Read it alongside LC pp.4–9, which include detached and the real-device scenarios. The images use simplified descriptions; do not turn them into a promise of a particular callback sequence for every shutdown.

## Refreshing the knowledge base

manifest.json records each PDF's SHA-256 and physical page count. If a source is replaced, re-extract its text with a page-preserving PDF tool, verify its physical page count, review any diagrams with little text, and update that source's index plus affected technique/progression entries. Preserve source identity and never reuse stale page numbers merely because the filename stayed the same.
