---
title: "Reading a synthetic audit log"
summary: "A sample write-up on checking which events an audit log captures during a role change."
topic: "Sample post"
---

This example shows how a short defensive research note can record a question, its evidence, and the limits of the result. The log lines are synthetic.

## Research question

Can the audit trail show who changed a user's role and whether the corresponding access check succeeded?

## Evidence

~~~text
09:14:00 event=role_changed actor=admin-01 subject=test-user role=reader
09:14:02 event=access_checked actor=test-user resource=report decision=allowed
~~~

The role-change event identifies the actor, the subject, and the new role. The access event records a later decision for the same subject. A shared request or trace ID would make the relationship easier to verify if the events belonged to the same operation.

## Limitations

These lines illustrate the fields to look for. A real collection test would also check whether timestamps survive ingestion and whether unsuccessful role changes are recorded.
