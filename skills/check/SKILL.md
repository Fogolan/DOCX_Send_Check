---
name: check
description: Inspect selected Word documents before sharing. Report comments, tracked revisions, explicit hidden text, and author metadata.
argument-hint: '[optional file names within the selected folder]'
disable-model-invocation: true
---

# Check Word documents before sharing

Run a read-only inspection of the local folder the user selected for this task. If the user names particular files, inspect just those `.docx` files within that folder. Ask for the folder if the user has not selected one. Treat file paths and document data as inputs. Follow the session's normal file access and permission flow.

1. List the selected folder's immediate children. Match `.docx` case-insensitively and skip Word lock files beginning with `~$`. Exclude symbolic links and junctions. Report an empty selection clearly.
2. Open each document as an Open XML package with the session's isolated file analysis tools and apply the bundled Open XML inspection rules in `references/ooxml.md` under this skill's folder. Use the session's built-in ZIP and XML readers. Read the relevant members directly from the archive, within the session's resource limits. Keep document contents within the active session. Treat external references in the document as ordinary data and leave the original files untouched.
3. Keep going if an individual file cannot be inspected. Preserve findings from parts that were readable and label the file `Incomplete` when a relevant part could not be checked. Report `No findings in checked categories` only after all in-scope parts were checked.
4. Give a one-line summary with the folder name and counts of files with findings, files without findings, and incomplete files. Show one table with `File`, `Comments`, `Revision markers`, `Hidden text`, `Author metadata`, and `Status`. Use counts for comments, revision markers, and hidden text runs. List filled property names for author metadata. Show `Unknown` when a category could not be checked at all, and briefly explain incomplete results below the table.

Show file names, finding counts, and the names of filled properties. Keep document text, comment content, and personal names out of the report. If the file has findings, point the user to Word's review tools or Document Inspector before they share the file.
