# Demo video script (target 2:40, limit 3:00)

Scenario: the shipment case in `sample-data/shipment-case/`. All documents are **SYNTHETIC DEMONSTRATION DATA**.

Before recording: start the stack (`docker compose up -d --build`), open http://localhost:8080, register an organization and sign in. Record the browser at 1080p. Use no music. Speak the narration, or show it as captions.

The investigation step needs a model provider (`VERITAS_LLM_*`, see `docs/deployment.md`). Without one, skip scene 6 and say so. Do not fake it.

| Time | Screen | Action | Narration |
|---|---|---|---|
| 0:00 to 0:15 | Login, then Overview | Show the Overview page. | "VERITAS AI investigates a set of business documents together. It reports observations and evidence for a human reviewer. It never says a document is forged." |
| 0:15 to 0:40 | Investigations > Create | Create an investigation titled "International shipment SHIP-2049". Drop the 7 PDFs from `sample-data/shipment-case/` into the upload area and create the case. | "A shipment with seven documents: purchase order, invoice, customs declaration, insurance certificate, payment receipt, packing list and bill of lading. These are synthetic." |
| 0:40 to 1:00 | Case page | Wait for the documents to finish processing. Open one document to show extracted fields with page provenance. | "Each document is parsed, classified and its fields extracted with the page they came from. The original file is never changed." |
| 1:00 to 1:25 | Findings | Open the finding. Show the difference of USD 20,000.00 and the three separate values: anomaly score, evidence confidence, investigation priority. | "The purchase order, invoice and receipt declare USD 48,000. The customs declaration and insurance certificate declare USD 68,000. A deterministic rule found the 20,000 difference, with five cited evidence items." |
| 1:25 to 1:45 | Evidence Explorer | Select the finding. Show the documents side by side with the highlighted values on the cited pages. | "Every citation opens the exact page and value." |
| 1:45 to 2:00 | Intelligence Graph | Show the entities and relationships. Click a relationship to show its evidence. | "The evidence graph links the entities. Every edge carries the evidence that supports it." |
| 2:00 to 2:10 | Forensics Lab | Open a shipment document. Show the page and the limitations list. | "Forensics reports measured observations and states their limits. On these seven PDFs it reports no anomalies." |
| 2:10 to 2:30 | AI Agents | Enter an objective and select Start investigation. Show the agent steps and event log until the run pauses for review. Select Approve and write report. | "Eight agents run with read-only, allow-listed tools and a fixed budget. The run stops for a human reviewer before any report is written." |
| 2:30 to 2:50 | Reports | Choose PDF, select Generate report, and open the downloaded file. Show a citation with its page. | "The report is built from stored records. Every citation is re-checked before export. It can also be exported as Word, Excel or JSON." |
| 2:50 to 3:00 | README or title card | Show the repository page. | "Built with Kiro specs, steering, agents and hooks. MIT licensed." |

## Checks before upload
- Total length is under 3:00.
- The result on screen is the real output of the running app. Do not edit values.
- The video has no third-party music or logos.
- Upload it to YouTube as public. Paste the link in the Devpost form.
