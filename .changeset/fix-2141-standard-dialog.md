---
"@adobe/spectrum-design-data": patch
---

Bind `fontFamily`, `fontWeight`, and `lineHeight` on `standard-dialog` title (updating its
relationship `$ref`s directly to the resolved tokens, matching `illustrated-message`) and add
`justify: "end"` on `standard-dialog` footer. Fixes #2141.
