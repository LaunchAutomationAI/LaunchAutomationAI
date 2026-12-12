# Insurance Education Portal Test Card

Use this card to compare an insurance education portal with the agency's existing carrier links before commissioning a build. Test with a fictional household and staff accounts. Keep actual policy numbers, health details and client documents out of the test.

An education portal helps people learn and prepare for an agent conversation. Billing, claims and policy documents belong in the carrier account or another authorized servicing system. Mark which system owns each step before reviewing a vendor's demo.

| Test | What to try | What counts as a pass |
| --- | --- | --- |
| Learn in public | Open an educational answer in a fresh browser session. | The answer is readable without giving the agency any personal information. |
| Keep one note private | Add two fictional questions. Mark one for the agent and leave the other private. | The sharing preview contains just the approved question. Verify the agent's view separately. |
| Change the brief before sending | Remove the approved question from the preview and cancel the handoff. | Staff see no new request. The household can still find its private notes. |
| Handle an interrupted handoff | Agree on a simulated delivery failure with the vendor, then retry one request. | The household sees the correct delivery status. The agent gets one request, with the same approved contents. |
| Find an existing policy | Start from the education home page and look for a bill or claim. | The instructions lead to the correct servicing destination without asking for documents in an education form. |

For each test, record the result, the person who checked it, and any setup or integration still required. For the interrupted handoff, ask the vendor to demonstrate the failure and retry behavior in a test workspace, or write the expected behavior into the scope for later acceptance testing.

[Explore ProtectCircle](https://launchautomation.ai/custom/membership-platform/protectcircle) for a sample household preparation and agent brief flow. Use the [insurance education portal comparison](https://launchautomation.ai/guides/insurance-client-education-portal-vs-policy-portal) to decide which tasks belong in the education portal and which should stay with the carrier.
