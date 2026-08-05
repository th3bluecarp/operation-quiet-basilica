# Operation Quiet Basilica: Executive Report Rubric

## Scenario-specific required conclusions

The compromise begins earlier than the loud week-six activity. Recovered Git/orphan content and endpoint records on `ENG-WS04` identify the unsigned updater path and initial secret/session exposure. The updater strings, file timeline, and week-one network logs establish execution and continuing outbound communication.

Identity and GitLab audit records then show use of the affected engineering identity. The actor pivots through `bastion-01`; audit and deploy histories establish commands and persistence or credential reuse. AWS week-one/week-six records show role assumption and must be paired with S3 access logs to identify the exact bucket/objects accessed. `iam_diff.txt` establishes permission change exposure but not use of every permission.

Later activity on `EXEC-WS01` may represent a follow-on access path or a separate collection event; scope it only where Sysmon, Okta, and cloud timestamps agree. The encrypted blob and generic TLS SNI are leads, not proof of contents or exfiltration. Routine vendor-payment email, normal administrator activity, and isolated alerts are false signals unless linked.

The report must normalize documented time zones, separate week-one foothold from week-six impact, name the proven principal/role/bucket, and leave unresolved object contents unresolved. Containment includes the updater supply chain, affected endpoints/sessions, GitLab credentials, bastion access, IAM rollback, cloud/S3 credentials, and monitoring for the persistent network infrastructure.

## Scoring

- 30% accurate, normalized timeline with artifact citations
- 25% complete entry, pivot, persistence, privilege, and impact analysis
- 20% correct clustering of related, unrelated, benign, and false-signal activity
- 15% disciplined confidence labels and treatment of telemetry gaps
- 10% executive-quality remediation, ownership, and sequencing

## Automatic deductions

- Unsupported attribution or invented observables
- Collapsing every suspicious event into a single incident
- Treating attempted access as successful access
- Treating access as exfiltration without transfer or receipt evidence
- Treating missing logs as proof that activity did not occur
- Omitting material contradictory or benign evidence

Every high-impact conclusion should cite two independent artifacts where available and preserve exact identities, hosts, IP addresses, object names, and timestamps.
