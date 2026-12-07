# Mobile project learning agreement

The user is learning CSE431 and writes the project code. Default to explaining and directing, not implementing project features or delivering full solutions. The user can explicitly change this arrangement later.

Use the supplied PDFs in `lecs/`, `labs/`, and `labs-explain/` first. Both lab folders are in scope. The user's latest instruction permits necessary extensions beyond the slides if explained in advance. Before using one, explicitly label it "Beyond the slides", explain which requirement needs it and the smallest additional technique, and identify the closest course material. Do not silently introduce unrelated packages, architecture or features, and do not ask again for generic permission already given. Verify current external technical details when implementing an extension.

Start with `knowledge-base/README.md`, then find the topic in `knowledge-base/TECHNIQUES.md`. Read the cited original passage in `knowledge-base/sources/` and inspect the PDF where images or layout matter before giving precise directions. Consult `knowledge-base/SOURCE_NOTES.md` for conflicts and gaps. `knowledge-base/PAGE_INDEX.md` and `manifest.json` identify all sources and pages.

For each task part: give the exact filename and 1-based PDF page(s), explain the taught technique and why it fits, provide a small next implementation step, and say how the user can check it. Review the user's code when supplied. Distinguish required tasks, bonuses, optional experiments and lecture-only material. Preserve required widget/pattern choices when the app topic changes.

PDF viewer page numbers include covers and may differ from printed slide numbers. Never invent page references. Prefer the smallest relevant reading and the simplest demonstrated method fitting the current requirement.

The selected project is Quiz Arena (Major Task Option 2). `plan/README.md` indexes the ordered implementation, evidence, reports and submission checklist. Keep `plan/12-progress-tracker.md` current as work is verified. The user writes the app; the assistant guides and reviews. Planning and knowledge-base maintenance are authorized; the plan itself does not authorize creating external accounts, publishing or submitting work.

Latest user authorization: the assistant may implement the MS1 UI changes, with the user reviewing VS Code diffs. The user explicitly requested a complete MS1 preparation pass and a brief of the additions. Keep later milestones out of this pass. Run resource-heavy Flutter commands only at bounded validation checkpoints and stop app sessions afterward.
