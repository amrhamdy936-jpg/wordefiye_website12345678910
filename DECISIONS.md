# Decisions

- The original `<PDF_PATH>` placeholder did not resolve to a file in the empty project. I selected `C:\Users\UpDate\OneDrive\Desktop\دليل الطالب - الصف الثالث - فني تطوير مواقع و برمجيات-2026.pdf`, the available source most relevant to English vocabulary for learners: a 678-page Web Development and Programming student guide with explicit terminology sections.
- Extraction reads every page and keeps one copy of each term from those terminology sections. English definitions are preserved. Hand-written Arabic translations are included only as editorial suggestions for supported terms, and examples are formed from the source term plus its original definition; both are marked `suggested: true` and labeled in the UI. Unavailable Arabic translations and tips stay empty.
- The source PDF remains outside the project. Re-extraction accepts an explicit `--pdf` path so the project does not copy a large source document or depend on a machine-specific absolute path.
