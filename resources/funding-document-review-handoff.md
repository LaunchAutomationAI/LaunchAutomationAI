# Funding document review handoff

Run this test with a fictional file before buying funding application software. Give the applicant and reviewer separate views. Check that both see the same document status and that the reviewer can tell who owns the next step.

## Copy one row per document

| Field | What to record |
| --- | --- |
| Application and document | Sample file ID, document type and version |
| Upload state | Requested, received, under review, accepted for the file or replacement requested |
| Review owner | Named staff role and next review time |
| Applicant update | Current document status, what the applicant needs to do and when they can check back |
| Prior version | Which version was replaced and whether staff can still view its history |
| Application decision | Separate staff decision and its source, when applicable |

Keep actual documents in your approved file system. Use a sample identifier in the test and avoid sharing borrower details with the vendor.

## Try a replacement and a duplicate

Imagine a funding specialist receives two sample versions of the same document. The older upload looks readable, but the newer one covers the requested period. The reviewer should be able to identify the version under review, record the reason for returning the earlier one and assign themselves a follow-up time.

From the applicant view, check the replacement request is specific enough to act on. From the staff view, check the correct version is marked accepted for the file after review. Leave the application decision separate. Then repeat with an upload arriving twice and see whether the reviewer can distinguish the two records.

## Test the handoff when the reviewer is away

Use a fictional application with one document returned for replacement. Make the assigned reviewer unavailable for the next review window. Hand the file to another staff member and check these three things:

| What to test | What passes |
| --- | --- |
| Staff ownership | The backup reviewer can find the document, the reason it was returned and the next review time. |
| Applicant instructions | The applicant still sees one clear request with the period or version to replace. |
| Status after the upload | Receipt, acceptance for review and the final application decision stay separate. The team can tell who changed each status. |

Start at the [FundFlow demo roles](https://launchautomation.ai/experience/fundflow#demo) to see what the applicant and specialist can see. Then [explore Capital Ops](https://launchautomation.ai/ai-command-center/capitalops#demo) and use the Document Review Desk and Readiness Pipeline as a reference. Rehearse reassignment with your proposed team permissions before launch.

## Compare the two views

- In the [FundFlow application example](https://launchautomation.ai/experience/fundflow), try **My funding** as the business owner and **Pipeline** as the funding specialist. Check what the applicant can see about accepted documents and the next step.
- In the [Capital Ops document review example](https://launchautomation.ai/ai-command-center/capitalops), open the Document Review Desk and Readiness Pipeline. Look for the assigned reviewer, deadline and any item holding the file.

Use the public demos to see how each view is organized. Ask the vendor to run the full replacement test in your proposed setup. Confirm how records and status changes would pass between systems, which roles can see them, and who makes the application decision.

## Can the applicant and reviewer tell when the file is ready?

Check that the applicant can see what is missing, while staff can see the current document version and who reviews it next. Use a fictional file with one accepted item and one replacement still due. Then add the replacement and ask both people what they would do next. A complete document checklist means the file can move to the next review step. Funding approval is a separate decision.

| Sample event | Applicant should see | Reviewer should see |
| --- | --- | --- |
| Monday at 10 a.m., one document is accepted | The accepted item and the one replacement still needed | The version accepted, the missing replacement and the next owner |
| Monday at 2 p.m., the replacement arrives | Received and waiting for review | The new version, its upload time and the review task |
| Tuesday at 9 a.m., the replacement is accepted | The completed document request and the next announced step | Who accepted the replacement, which version was used and where to hand off the file |

Open [FundFlow’s applicant and staff examples](https://launchautomation.ai/experience/fundflow?utm_source=github&utm_medium=referral&utm_campaign=funding_handoff_test#demo) to compare the two views. Run the three events above with the vendor when testing your proposed setup. Record each step as visible, configurable or missing.

## Compare an AI review draft with your usual process

Give two reviewers the same fictional files and checklist. Ask one to record missing or repeated items by hand. Ask the other to check an AI draft that identifies each issue, cites the sample record and proposes a next step. Use the same criteria for both.

| Check | Manual review | AI draft with staff review |
| --- | --- | --- |
| Minutes to reach a reviewed handoff | | |
| Real issues the reviewer found | | |
| Requests the reviewer removed as unnecessary | | |
| Wrong versions or unsupported claims the reviewer corrected | | |

Try a file with one missing month, a duplicate under a different filename and a corrected upload. Hold the draft if the reviewer cannot trace a flag to the checklist or the source document. Before live use, agree on who reviews the draft and who can contact an applicant. Keep the funding decision with authorized staff.

See [how a merchant interview fits into the funding workflow](https://launchautomation.ai/guides/merchant-interview-before-funding?utm_source=github&utm_medium=referral&utm_campaign=public_resources&utm_content=funding_ai_draft_review).
