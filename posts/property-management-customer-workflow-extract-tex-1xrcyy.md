# Property Management Customer Workflow: Extract Text from Fillable PDF Forms and Verify Integrity

| Decision | Pick this when | Main cost or risk |
| --- | --- | --- |
| Read the form data model | You need tenant, unit, and charge values for downstream rules | Field names can be absent or inconsistent |
| Render and inspect pages | You need to prove what a manager will see | Visual checks add rendering time |
| Hash the delivered bytes | You need a stable audit reference after signing | A hash proves identity, not meaning |

Short answer: treat a fillable PDF as two related things: a field-value model and a rendered document. Extract the fields first, render the final bytes, then verify field presence, page count, and a SHA-256 digest before archiving the monthly report. A signature and its audit trail should bind to the exact bytes that leave the workflow.

For a property manager, the concrete job is a monthly report for each building: occupancy, charges, work orders, and a manager signature. The dangerous result is a PDF that opens normally while a field is blank, an appearance stream is stale, or the archived copy differs from the signed copy. The pipeline below makes those failures visible.

## How should a customer extract text from a fillable PDF form?

PDF is a page description format, not a spreadsheet. ISO 32000-2 (PDF 2.0) defines form structures whose names, values, widgets, and appearance information can be related but are not interchangeable. A viewer may display a value from an appearance stream even when a simple text walk cannot find it. Conversely, a text walk can find labels while missing the value stored in the form dictionary. That is why extraction and rendering belong in separate checks.

Start with the field model. Keep the fully qualified name, field type, raw value, and a normalized value used by business rules. Preserve the raw value for evidence; normalize a copy for comparisons. Dates, currency, and check boxes need explicit rules. For example, `true`, `Yes`, and an export value of `On` may all mean the same checked box in a particular form, but the mapping belongs to that form's contract.

I use a small adapter boundary so the rest of the workflow does not depend on one parser. The adapter returns data that can be tested with ordinary TypeScript.

```ts
type FieldKind = "text" | "choice" | "checkBox" | "radio" | "signature";

interface FormField {
  name: string;
  kind: FieldKind;
  rawValue: string | boolean | null;
  exportValue?: string;
}

interface PdfReader {
  readFields(bytes: Uint8Array): Promise<FormField[]>;
}

export async function readReportFields(
  bytes: Uint8Array,
  reader: PdfReader,
): Promise<Map<string, FormField>> {
  const fields = await reader.readFields(bytes);
  const byName = new Map<string, FormField>();

  for (const field of fields) {
    if (byName.has(field.name)) {
      throw new Error(`Duplicate field name: ${field.name}`);
    }
    byName.set(field.name, field);
  }

  return byName;
}
```

A duplicate name is a useful hard failure. It catches a template change before a report gets silently mapped to the wrong unit. Store the parser version and template identifier beside the extracted values, but do not replace the source PDF with a JSON summary; the PDF remains the evidence object. A practical trade-off follows: retaining both representations costs storage and review work, yet dropping either one makes a later dispute harder to resolve.

## Which checks prove that the archived report is the right one?

Use three separate checks because each answers a different question.

1. **Semantic check:** required fields exist, have the expected kind, and satisfy domain rules such as a report month matching the archive folder.
2. **Structural check:** the final PDF parses, has the expected page count, contains a signature field when required, and has no unresolved form fields.
3. **Identity check:** the exact bytes written to storage produce the recorded SHA-256 digest.

The checks should run after the final signing or flattening step. If a renderer rewrites the file after hashing, the digest describes the wrong object. That gap matters.

Here is a compact identity check. It deliberately hashes the bytes that are about to be archived and then reads them back from the storage boundary.

```ts
import { createHash } from "node:crypto";

interface BlobStore {
  put(key: string, bytes: Uint8Array): Promise<void>;
  get(key: string): Promise<Uint8Array>;
}

function sha256(bytes: Uint8Array): string {
  return createHash("sha256").update(bytes).digest("hex");
}

export async function archiveAndCheck(
  key: string,
  finalPdf: Uint8Array,
  store: BlobStore,
): Promise<{ key: string; sha256: string }> {
  const expected = sha256(finalPdf);
  await store.put(key, finalPdf);
  const archived = await store.get(key);
  const actual = sha256(archived);

  if (actual !== expected) {
    throw new Error(`Archive digest mismatch for ${key}`);
  }

  return { key, sha256: actual };
}
```

The digest is a 64-character hexadecimal value for SHA-256. Record it with the report identifier, template identifier, extraction result, and verification timestamp. A digest does not certify that a rent amount is correct; it certifies that a later download is byte-for-byte the object that passed this step.

Keep this record small and boring.

## A field guide to rendering, flattening, and signatures

Read-only extraction is the safest choice when the monthly PDF already has authoritative values and you only need indexing or search. It keeps the original form intact, but it cannot prove that a viewer's appearance matches every value.

Rendering to a new PDF is appropriate when the workflow must place calculated totals or generated tables on pages. Treat the renderer as a transformation: re-run semantic checks against the new output and capture a new digest. Do not carry forward the input digest.

Flattening is useful when recipients should see fixed page content and should not edit fields. It can remove interactive fields, so the verification contract must change from “required fields are present” to “required values are visible in the rendered output.” Keep the pre-flatten field export as audit metadata.

Signing belongs after the final transformation. A signature covers a defined byte range and can be invalidated by later changes. Archive the signed bytes and the validation material your policy requires. If a manager signs a report and an automated footer is added afterward, the evidence chain no longer describes one artifact.

## Designing the monthly property report run

Give every run a deterministic key such as `properties/{propertyId}/{yyyy-mm}/report.pdf`, but reject an existing key unless the workflow is explicitly performing a controlled replacement. Accidental overwrites are harder to explain than failed jobs.

Keep the raw upload, extracted field record, final PDF, digest record, and verification result linked by one report ID. Access logs should answer who read or replaced each object. Alert on missing required fields, parser failures, a signature that is absent or invalid, and a digest mismatch. A retry can safely repeat extraction; a retry that signs or overwrites storage needs an idempotency rule.

Test with real template variants: an empty optional field, a checked box, a multiline tenant name, a rotated page, and a report with an added page. These cases exercise different PDF objects. A test that only searches visible label text will pass while the actual field model is broken.

## Limits to state before shipping

No extraction library can infer the intent of an undocumented template reliably. Field names may be renamed, widgets may be duplicated, and a scanned page may contain pixels instead of form fields. OCR is a separate path with its own confidence and review policy. This approach is not suitable for a scan-only archive until OCR output has a human review rule; the trade-off is slower intake in exchange for an evidence trail you can explain.

A valid digest cannot detect a wrong month, a wrong unit, or a signature made by the wrong person. Those are semantic and authorization checks. Keep them explicit, retain the original evidence, and make the archive record point to the exact final bytes.

## Sources

- https://www.iso.org/standard/75839.html
- https://www.adobe.com/content/dam/acom/en/devnet/pdf/pdfs/PDF32000_2008.pdf
- https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto/digest
