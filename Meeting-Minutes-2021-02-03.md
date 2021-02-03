# Meeting Minutes - 2021-02-03

## Meeting Information
**Meeting Date:** 2021-02-03

**Meeting Purpose:** Regular catch-up

**Note Taker:** brainmurphy

## Attendees
- adammorr
- Alberto
- brainmurphy
- gareththackeray
- gkinsman
- james-fitzgerald-je
- martincostello
- maurofranchi
- slang25

## Previous Action Items
| Item | Who | Notes |
| ---- | ---- | ---- |
| Setup a meeting | Brian | Done. Hello 👋🏻 |

## Agenda Items
| Item | Who | Notes |
| ---- | ---- | ---- |
| How to organise ourselves | Brian | We'll keep meeting minutes like this public.<br>We'll use the GitHub Wiki to host them.|
| Review Project board | All | Tidied up several issues that were already done, moved some to backlog. In progress column looks better now. |
| Review open Pull Requests | All | [PR #845](https://github.com/justeat/JustSaying/pull/845) (benchmarking tool) - OK to merge, reduction in code coverage is acceptable.<br>[PR #853](https://github.com/justeat/JustSaying/pull/853) (logging namespace) - if we care enough to write this code, should we test it? Can [MELT](https://github.com/alefranz/MELT) help? Comments on the PR, please. |
| [PR #849](https://github.com/justeat/JustSaying/pull/849) - TimeStampWithOffset | Gareth | Adding properties to the `Message` class is, generally, to be avoided. That said, recommendation (from MS, etc.) is to use `DateTimeOffset` to unambiguously identify a point in time. How could we safely migrate? Further comments on the PR, please. |


## Action Items
| Item | Who | Due Date |
| ---- | ---- | ---- |
| Merge George's benchmarking tool PR | Brian |  |
| Further comments welcome on [PR #849](https://github.com/justeat/JustSaying/pull/849) | All |  |
