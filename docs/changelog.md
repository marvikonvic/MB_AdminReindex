# MB_AdminReindex version history

[Srpski README](../README.sr.md) · [English README](../README.md)

## PHP 8.4 and 8.5 support on main

- Extended the Composer PHP constraint to include PHP 8.4 and 8.5. The package metadata version remains `1.0.2`. [PHP compatibility change](https://github.com/marvikonvic/MB_AdminReindex/pull/1)

## 1.0.2

- Added **Reindex** for selected indexers and **Reindex ALL** without a selection in Magento Admin.
- Included Magento dependency and shared-index handling, the existing Index Management ACL and per-outcome Admin messages. [Initial 1.0.2 commit](https://github.com/marvikonvic/MB_AdminReindex/commit/c1ba72e)
