# Boutique fitting request handoff card

Use this card when a shopper saves a look and asks a stylist for help with a fitting. It keeps the requested item, the shopper's stated preferences and the next staff action together. It is a planning template, not a promise that an item or appointment is available.

## Copyable request card

| Field | Record for this request |
| --- | --- |
| Request ID and time | Internal reference, date and time received |
| Item or look | Exact item or saved look, including size and color if provided |
| Fit preference | Only the preference the shopper chose to share, in their own words |
| Stock check | Source, location and time checked; mark unverified if stock has not been checked |
| Stylist owner | Name or role responsible for the next response |
| Next action | Check stock, suggest an alternative, ask a question or propose a fitting time |
| Shopper contact | Channel the shopper requested and permission for that reply |
| Final response | What was actually confirmed, by whom and when |

Keep measurements and private notes in the store's approved customer system. Give staff access only to the details they need for the request. A saved look does not establish stock, a stylist's suggested time is not a booked appointment, and a draft response is not a sent message.

## Fictional fitting example

A shopper saves a navy jacket and says they prefer a relaxed fit. The online catalog shows the requested size, but the store has not checked the rack. The stylist records the catalog source and marks stock **unverified**. A team member checks the exact size in store, then the stylist replies through the shopper's chosen channel. If that size is unavailable, the team asks before proposing another color or fit. The card stays open until the response is recorded.

## Test the fitting handoff in the live demo

Watch the [boutique fitting walkthrough](https://launchautomation.ai/guides/boutique-clienteling-fit-preferences?utm_source=github&utm_medium=referral&utm_campaign=live_demo_tasks&utm_content=boutique_fitting_lesson#guide-video-boutique-clienteling-fit-preferences). Then use the fictional records in [TryOnThread](https://launchautomation.ai/experience/tryonthread?utm_source=github&utm_medium=referral&utm_campaign=live_demo_tasks&utm_content=boutique_fitting_walkthrough#demo) to compare what the shopper shares with what a second stylist can use.

| Demo view | What to look for | What to put on the card |
| --- | --- | --- |
| [Your fit](https://launch-experience-tryonthread.launchautomation.workers.dev/demo?to=%2Ffit-profile), choose Customer | Review the saved measurements under Alex Rivera's sample profile. | Note which fit detail the customer already provided and which preference staff would still need to ask about. |
| [Fit requests](https://launch-experience-tryonthread.launchautomation.workers.dev/demo?to=%2Fstaff%2Ffit-requests), choose Stylist | Review an existing request as Theo Alvarez. Check where the stylist sees the measurements and can add a sizing note. | Record the next question the stylist would ask and who should check the exact item's availability. |

Use the demo to decide whether a second stylist could pick up the fitting without asking the shopper to repeat details. Keep stock unverified until someone checks the item and size at the right location.

## Three checks before closing

1. Can the next stylist identify the exact look and the last verified stock source?
2. Does the response distinguish a suggestion from a confirmed fitting time or reserved item?
3. Were the shopper's preferences shared only with staff handling this request, and was the reply sent through an allowed channel?

The [boutique clienteling guide](https://launchautomation.ai/guides/boutique-clienteling-fit-preferences) explains how to collect looks and preferences across visits. The [TryOnThread boutique app example](https://launchautomation.ai/experience/tryonthread) shows shoppers saving looks and fit preferences for a stylist to review. Its public demo uses sample records; stock, messaging and booking connections for a real store are defined and tested in a custom implementation.
