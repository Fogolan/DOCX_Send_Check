# DOCX Send Check

Review a folder of Word documents before sending it to a client. DOCX Send Check gives Claude Cowork a read-only workflow for flagging comments, tracked revisions, explicit hidden text, and author metadata across a batch of `.docx` files.

## Run an inspection

In a Claude Cowork session with your folder selected, run `/docx-send-check:check`. The skill checks the `.docx` files directly inside that folder. Name specific files in the request to narrow the check.

### Example requests

- Check this folder of contract drafts for leftover comments and tracked changes.
- Check `Proposal.docx` and `Scope.docx` before I share them with the client.
- Review the Word files in this folder and flag explicit hidden text or filled author fields.

## Example report

| File | Comments | Revision markers | Hidden text | Author metadata | Status |
| --- | ---: | ---: | ---: | --- | --- |
| `Contract.docx` | 2 | 3 | 0 | Author, Last saved by | Needs review |
| `Scope.docx` | 0 | 0 | 1 | None found | Needs review |
| `Appendix.docx` | 0 | 0 | 0 | None found | No findings in checked categories |

The report shows finding types and counts. The revision count refers to stored XML markers. Hidden text coverage is limited to explicit formatting on text runs. Encrypted, damaged, or inaccessible files appear as incomplete.

## Data handling

The skill reads selected files in Cowork and displays only file names, finding counts, and property labels in the active session. It performs the inspection with the session's built-in archive and XML readers. It leaves the documents untouched and has no separate service or storage. Cowork processes files and retains session data according to the active mode and account preferences.

## License

MIT.
