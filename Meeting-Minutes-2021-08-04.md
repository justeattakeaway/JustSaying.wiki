## Meeting Information

**Meeting Date:** 2021-07-07

**Meeting Purpose:** Regular catch-up

**Note Taker:** gkinsman

## Attendees
- Brian Murphy
- Adam Morrison
- Stuart Lang
- Tim van Wijk
- George Kinsman

## Previous action items

| Item                                                                            | Who    | Due Date      |
| ------------------------------------------------------------------------------- | ------ | ------------- |
| Tackle onboarding issues to make it easier for first time contributors          | George |               |
| Investigate upgrade path for JustSayingStack                                    |        |               |

## Agenda Items

| Item                                                                                | Who       | Notes        |
| ----------------------------------------------------------------------------------- | --------- | ------------ |
| AOB                                                                                 | All       | Notes below. |
| Discuss status of RefArch migration path                                            | All       |              |

####
- More work needs to be done on migration path in old JS6 apps
  - Currently can still use JS6 in old accounts
  - Possibility of copying over old subscriptions into new ref-arch account
  - Do we just allow users to keep using old JS6 in ref arch?

- Can we specify a specific AwsClientProxy per queue instead of a single global one?
  - Would enable scenarios where different credentials are required for different queues.

- Discussed changes to MessageDispatcher to move out into middlewares. George to PR.



## Action Items

| Item | Who | Due Date |
| ---- | --- | -------- |
| PR MessageDispatcher middleware changes | George |
