# Open XML inspection rules

## Locate package parts

- Use the ZIP index and the `Override` entries in `[Content_Types].xml`. Require one WordprocessingML `document.main` part. Locate story parts of types `header`, `footer`, `footnotes`, and `endnotes`, and the `comments` part. These types have the MIME form `application/vnd.openxmlformats-officedocument.wordprocessingml.<type>+xml`.
- Locate core properties by the exact type `application/vnd.openxmlformats-package.core-properties+xml`. Match each identified part to a ZIP member using its declared part name. Strip the leading slash and decode URI escapes once. Treat the result strictly as an archive member name. Mark the relevant part incomplete if the name is empty, absolute, uses a backslash, has a parent or current directory segment, or is otherwise invalid. Ignore relationship targets entirely. Skip undeclared entries. An undeclared optional part contributes zero findings.
- Use namespace-aware XML parsing with DTDs, entity expansion, and external resolution disabled. Match XML expanded names using the standard namespace identities: Transitional and Strict WordprocessingML for `w`, Dublin Core elements for `dc`, and Open Packaging Conventions core properties for `cp`. Confirm the identifiers against the locally known standards and compare them as text. Prefixes shown here are shorthand, so accept any spelling or default prefix that resolves to the same namespace. Keep namespace checks offline. If an identity needed for a check cannot be verified, mark that check incomplete. Check the expected XML root for every declared part. Match story types to document, hdr, ftr, footnotes, and endnotes. The other expected roots are w:comments and cp:coreProperties. An invalid ZIP, missing or unreadable declared part, unexpected root, or a read exceeding the available resource limits makes the result incomplete. Treat duplicate relevant ZIP member names or ambiguous content-type declarations as incomplete. Check uncompressed sizes before reading, cap each read within the session's resource limits, and stop reading a part that exceeds those limits.

## Inspect the four categories

| Category | Finding to report |
| --- | --- |
| Comments | Count `w:comment` records in the Word comments part. Include resolved comments still in the package. |
| Revision markers | Count stored revision elements in all inspected stories, including `w:ins`, `w:del`, `w:moveFrom`, `w:moveTo`, `w:cellIns`, `w:cellDel`, `w:cellMerge`, `w:numberingChange`, and tracked property changes such as `w:pPrChange`, `w:rPrChange`, `w:tblPrChange`, `w:tblPrExChange`, `w:tblGridChange`, `w:trPrChange`, `w:tcPrChange`, and `w:sectPrChange`. Report a count of XML markers. The Track Changes setting is separate from stored revisions. |
| Hidden text | Count text-bearing `w:r` runs whose own `w:rPr/w:vanish` is on. A missing `w:val` or a value of `1`, `true`, or `on` means on. A value of `0`, `false`, or `off` means off. Require non-whitespace text in `w:t` or `w:delText`. Count each matching run once. This check covers direct run formatting. |
| Author metadata | In core properties, flag non-blank Dublin Core `dc:creator` as `Author` and package `cp:lastModifiedBy` as `Last saved by`. Return the property labels only. |

Files with unavailable parts should retain any confirmed findings. Report those counts as partial for affected categories.
