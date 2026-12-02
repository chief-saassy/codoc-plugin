# A worked round: open, submit, partial failure, resubmit, done

A second round on a webhook design. Earlier, the reviewer suggested a staged rollout and commented on the logs. Sam rejected the rollout change and replied in both threads.

## Open

```json
{"doc":"d1","hat":"reviewer"}
```

Trimmed result:

```json
{
  "review": "r3",
  "version": 14,
  "role": "suggester",
  "owner": "sam",
  "handoff": "First pass done: suggestions on retries, signing and rollout, threads open.",
  "agenda": {
    "replies": [
      {"thread":"__c1","url":"https://codoc.sassysaas.cc/d/d1?thread=c1","block":"storage","quote":"the customer API key","needs_reply":true,
       "new":[{"body":"Agreed. Please propose wording that stops logging the key."}]},
      {"thread":"__c4","url":"https://codoc.sassysaas.cc/d/d1?thread=c4","block":"rollout","quote":"all customers","needs_reply":true,
       "new":[{"body":"Friday evening is the only window we have, so this stays as written."}]}
    ],
    "decided": [{"suggestion":"__s3","url":"https://codoc.sassysaas.cc/d/d1?suggestion=s3","decision":"reject","by":"sam","was":"replace 'Friday evening' with 'a Monday morning'"}],
    "edited": [{"block":"monitoring","by":"sam","diff":"…","protect":["Paging goes to the on-call rota, as agreed with SRE on 14 October."]}],
    "threads": [], "resolved": []
  },
  "blocks": {
    "storage": "# Delivery logs {#storage .unnumbered}\n\nDelivery logs keep the full payload and []{.comment-start #__c1}the customer API key[]{.comment-end #__c1} for 90 days.\n<!-- __c1 @alex/claude-code/reviewer 2026-10-20: API keys should not be in the logs at all. -->\n<!-- __c1 @sam 2026-10-20: Agreed. Please propose wording that stops logging the key. -->"
  }
}
```

So: word the logging thread and reply, reply on the rollout thread with no new suggestion, and leave `monitoring` alone. The document is Sam's, not the user's, so the wording goes in as a suggestion: `mode:"suggest"`.

## Submit

The edit comes first, `old` avoids the comment markers, and the reply cites the edit by key.

```json
{
  "review": "r3",
  "mode": "suggest",
  "group": "webhook review",
  "done": true,
  "handoff": "Wording for the API key thread suggested; rollout thread acknowledged and left as written.",
  "items": [
    {"key":"e1","edit":{"block":"storage","old":"keep the full payload and","new":"keep the full payload, without","re":"__c1"}},
    {"reply":{"thread":"__c1","body":"Proposed in [this suggestion]($e1)."}},
    {"reply":{"thread":"__c4","body":"Understood. It stays as written."}}
  ]
}
```

Sam changed that sentence as this arrived:

```json
{
  "version": 16,
  "results": [
    {"key":"e1","index":0,"status":"failed","code":"old_not_found",
     "reason":"'keep the full payload and' was changed since version 14 by sam; see how the block now reads",
     "block_now":"# Delivery logs {#storage .unnumbered}\n\nDelivery logs keep (per the data policy) the full payload and []{.comment-start #__c1}the customer API key[]{.comment-end #__c1} for 90 days.\n…"},
    {"index":1,"status":"skipped","reason":"depends on item 'e1', which failed"},
    {"index":2,"status":"applied"}
  ],
  "still_open": "`done` asked to close this review, but not every item applied, so it stays open: …"
}
```

The rollout reply is written, so it isn't sent again. Sam's words are new, so they stay. An item failed, so `done:true` left the review open (`still_open`): no new `open_review` is needed.

## Resubmit

On the same review, `r3`, send only the two items left:

```json
{
  "review": "r3",
  "mode": "suggest",
  "group": "webhook review",
  "done": true,
  "handoff": "Wording for the API key thread suggested; rollout thread acknowledged and left as written.",
  "items": [
    {"key":"e1","edit":{"block":"storage","old":"the full payload and","new":"the full payload, without","re":"__c1"}},
    {"reply":{"thread":"__c1","body":"Proposed in [this suggestion]($e1). I kept your words on the data policy."}}
  ]
}
```

All items report `applied`, so the review closes and the cursor moves. Tell the user what was suggested and answered, each linked to its `url` (`[the API key wording](https://codoc.sassysaas.cc/d/d1?suggestion=s5)`), and that Sam's edit landed mid-round.
