# MB_AdminReindex compatibility test report

[Srpski README](../../README.sr.md) · [English README](../../README.md)

## Previously recorded Magento checks

| Magento Open Source | PHP | Recorded coverage |
| --- | --- | --- |
| 2.4.7-p3 | 8.1, 8.2 and 8.3 | Previous staging documentation covers the Admin grid actions, ACL, selected reindexing, **Reindex ALL** without selection, dependencies and shared indexes. |
| 2.4.9 | 8.5.4 | The previous README lists this combination as tested. |

[Previous README and compatibility record](https://github.com/marvikonvic/MB_AdminReindex/blob/548a015f5e8b3059d31898d2a7114c2eed9054fa/README.md)

## Isolated checks for the PHP constraint update

Composer dry runs passed for PHP 8.4 and 8.5.4. Isolated reindex checks passed on PHP 8.5.4. These checks exercised dependency resolution and isolated reindex behavior. Use the [staging checklist](../technical-documentation.md#staging-checklist) for a full Magento Admin check. [PHP compatibility change](https://github.com/marvikonvic/MB_AdminReindex/pull/1)

## Checks during the documentation update

PHP 8.2.33 syntax checks passed on all 10 PHP files. All four XML files parsed, and both Admin JavaScript files passed Node.js syntax checks. These were local static checks. No Magento staging session was used during this update.

Composer also resolved `mb/module-admin-reindex:dev-main` from GitHub at commit `548a015` in a dry run. The temporary project represented the Magento requirements with package replacements.
