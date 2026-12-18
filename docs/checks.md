# Checks

## Log retention shorter than dwell time

Key `retention_covers_dwell_time`, severity critical, weight 20. Attackers dwell longer than default log retention. Fix: Retain security logs at least 12 months.

## Logs not immutable

Key `logs_immutable`, severity critical, weight 18. An attacker with admin rights deletes their trail. Fix: Store logs in immutable, separate-account storage.

## Logs not centralised

Key `centralised_collection`, severity high, weight 14. Per-account logs fragment the investigation timeline. Fix: Centralise logs across accounts and regions.

## Clock basis not verified

Key `clock_sync_verified`, severity high, weight 12. Skewed timestamps break cross-cloud timelines. Fix: Document UTC basis and verify NTP discipline.

## No legal-hold process

Key `legal_hold_process`, severity high, weight 12. Auto-deletion destroys evidence under dispute. Fix: Define legal-hold triggers and owners.

## Original log format not preserved

Key `export_format_preserved`, severity medium, weight 10. Converted logs lose fields investigators need. Fix: Preserve original JSON alongside parsed views.

## Log access not audited

Key `access_to_logs_audited`, severity medium, weight 8. Unwatched evidence stores invite tampering. Fix: Audit and alert on log-store access.

## Preservation never tested

Key `preservation_tested`, severity low, weight 6. Untested restores fail during real incidents. Fix: Test log retrieval and hold quarterly.
