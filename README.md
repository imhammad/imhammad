# Hammad Hassan

Final-year CS student who'd rather ship something that catches real errors than build another to-do app. Currently splitting time between EEG signal research, a Windows AI-overlay FYP, and running a CS club that treats "will this get someone hired" as the only metric that matters.

 Alor Setar, Malaysia - Albukhary International University
🔗 [Portfolio](https://imhammad.github.io/Portfolio-Website/) · [LinkedIn](https://www.linkedin.com/in/hammad-has/) ·(#)

---

### What I'm actually building

**🧠 Cross-Dataset EEG Seizure Detection** - Independent research
Most seizure-detection models fall apart the moment you test them on a hospital's data they weren't trained on. I'm working under the SzCORE framework to fix that, using domain alignment (Euclidean Alignment, CORAL) with EEGNet across CHB-MIT and Siena datasets, which meant first finding and fixing the data problems nobody warns you about: an anomalous montage in one recording, inconsistent channel ordering between datasets, a byte-identical duplicate channel that would've silently poisoned results.

**🔍 Research Integrity Agent** - [github.com/imhammad/research-integrity-agent](https://github.com/imhammad/research-integrity-agent)
A tool that checks whether the citations in a paper actually say what the paper claims they say. Built after watching multiple "AI research assistants" confidently fabricate citations, this one extracts references (spaCy), fuzzy-matches them, and cross-checks against CrossRef and Semantic Scholar. 68+ passing tests, built with proper commit discipline instead of one giant push.

**⚡ PromptLean** - Final Year Project
A system-wide Windows overlay that optimizes AI prompts in real time, wherever you're typing — not another ChatGPT wrapper. Built on `pywinauto`/`uiautomation` for OS-level hooks, PySide6 for the UI, `tiktoken` for token accounting, packaged with PyInstaller.

**🎓 Aletheia** - Founder, [aletheia CS club]
Founded on a "Zero Unemployment" mission: practical, portfolio-first CS education instead of theory nobody can point to in an interview. Shipped our first workshop (PROMPTED, on prompt engineering), got formal proposal paperwork approved for a five-session Arduino-for-Girls series, and I now run the club end to end, advisor relations, instructor coordination, LinkedIn presence, the works.

---

### Stack, for what it's worth

`Python` `PySide6` `scikit-learn` · `Next.js` `React` `TypeScript` · `SQLite` `FastAPI` · Git discipline over vibes

