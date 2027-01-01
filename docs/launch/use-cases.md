# MCPCN · Five practical workflows

Read a proposed change, inspect its scope and see what the host would need to confirm. These recipes use example data. A small HTML model of review states. No React runtime, MCP session, data access or external action is involved.

[Installation](../../README.md#get-started) · [Offline exercise](index.html) · [Captioned walkthrough](demo.mp4)

## 1. Correct a document

Present the supplied text beside a proposed correction in FileReview. Change one value and inspect the save request before letting the application store it. Try replacing the document mid-review.

**Try it offline.** Choose **Correct a document** in the exercise and compare **Proposal** with **Inspect scope**. Scope the request to one draft and one field.

## 2. Review context

Show selected fields before a handoff. Require fresh acknowledgement for a replacement payload. Check that the host sees the current selection only.

**Try it offline.** Choose **Review context** in the exercise and compare **Proposal** with **Inspect scope**. Check which fields leave the view.

## 3. Choose a record

Present two competing values with separate source timestamps. Change selection and verify that prior confirmation no longer applies. Ask for explicit confirmation of the new choice.

**Try it offline.** Choose **Choose a record** in the exercise and compare **Proposal** with **Inspect scope**. A selection alone leaves the change pending.

## 4. Inspect a source

Show the supporting excerpt and its identifier. Dismiss the drawer with the keyboard. Return focus to the control that opened it.

**Try it offline.** Choose **Inspect a source** in the exercise and compare **Proposal** with **Inspect scope**. The source remains visible before the next decision.

## 5. Cancel a request

Render the action summary and scope. Exercise cancellation, then replace the proposal. Verify the new request starts undecided.

**Try it offline.** Choose **Cancel a request** in the exercise and compare **Proposal** with **Inspect scope**. Declining leaves the sample unchanged.

The downloaded JSON records the selected exercise, its inputs and its result. It is an illustration, not an import file for the application.
