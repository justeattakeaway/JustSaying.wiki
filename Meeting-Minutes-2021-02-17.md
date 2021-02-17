# Meeting Minutes - 2021-02-17

## Meeting Information
**Meeting Date:** 2021-02-17

**Meeting Purpose:** Regular catch-up

**Note Taker:** brainmurphy

## Attendees
- adammorr
- Alberto
- brainmurphy
- gkinsman
- Joao
- jonathanstowell
- maurofranchi
- slang25


## Previous Action Items
| Item | Who | Notes |
| ---- | ---- | ---- |
| Merge George's benchmarking tool PR | Brian | Done. |
| Further comments welcome on [PR #849](https://github.com/justeat/JustSaying/pull/849) | All | PR has been closed as unnecessary, see commentary for details. |


## Agenda Items
| Item | Who | Notes |
| ---- | ---- | ---- |
| Review Project board | All | Done. No new PRs / Issues.<br>Internal testing of current V7 Beta still in-progress. Investigating potential deadlock under publishing load. |
| Discuss optional infrastructure and potential impact on JustSaying 7 APIs (if any) | [Stuart ](https://github.com/slang25)| Great discussion about how we implement "optional infrastructure". If we don't want JustSaying to automatically create the infrastructure for us (the Topics, the Queues, etc.), is there anything we're doing in V7 that would back us into a corner? Discussed a few options for changes to the Fluent API and the implications of no longer "owning" the infrastructure. |


## Action Items
| Item | Who | Due Date |
| ---- | ---- | ---- |
| Add tests for the logging PR ([PR #849](https://github.com/justeat/JustSaying/pull/853)) | George | - |
