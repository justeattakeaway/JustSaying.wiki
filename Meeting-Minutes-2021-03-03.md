# Meeting Minutes - 2021-03-03

## Meeting Information
**Meeting Date:** 2021-03-03

**Meeting Purpose:** Regular catch-up

**Note Taker:** brainmurphy

## Attendees
- Alberto
- brainmurphy
- gkinsman
- iancooper
- Joao
- maurofranchi
- Neil
- slang25

## Previous Action Items
| Item | Who | Notes |
| ---- | ---- | ---- |
| Add tests for the logging PR ([PR #853](https://github.com/justeat/JustSaying/pull/853)) | George | Going to create a "good first issue" ticket to encourage participation. |

## Agenda Items
| Item | Who | Notes |
| ---- | ---- | ---- |
| Review Project board | All | We have a new draft PR ([PR #866](https://github.com/justeat/JustSaying/pull/866)), which adds interfaces around some functionality which we've recently removed from public view. Reviews, thoughts solicited. |
| What else can we do before V7? Release notes? Wiki updates? Docs? Training? | Brian | Documentation is [here](https://justeat.gitbook.io/justsaying) (thanks, George). Training material is in-progress (thanks, Stu). Nice! |
| Backlog / future plans. | Brian | We've discussed several ideas for evolving the library over the years. We should add GitHub issues for these. Examples:<li>Extracting reusable pieces into separate NuGet packages - dispatcher, de/serialisation, message publishing conventions, etc.<li>Support for additional messaging patterns, such as outbox or request/response. |
| AOB | All | We talked about how other, similar libraries deal with "don't create the infrastructure for me" - NServiceBus, MassTransit, Brighter. Going to have a follow-up chat with 'The Guv' on [BrighterCommand](https://github.com/BrighterCommand) 😉 |

## Action Items
| Item | Who | Due Date |
| ---- | ---- | ---- |
| Create an issue requesting test contributions for [PR #853](https://github.com/justeat/JustSaying/pull/853) | George | - |
| Create issue/s to track future improvements | Brian | 2021-03-17 |
| Offer feedback on [PR #866](https://github.com/justeat/JustSaying/pull/866) | All | - |
| Find more (internal, Just Eat) candidates for the current JustSaying beta to increase coverage | Brian | 2021-03-10 |
