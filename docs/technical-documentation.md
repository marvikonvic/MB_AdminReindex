# MB_AdminReindex technical documentation

[Srpski README](../README.md) · [English README](../README.en.md)

## How reindexing works

- The [Index Management layout](../view/adminhtml/layout/indexer_indexer_list_grid.xml) adds **Reindex** and **Reindex ALL** to the existing Magento grid. A [RequireJS mixin](../view/adminhtml/web/js/grid-massaction-mixin.js) lets **Reindex ALL** submit without a selection.
- Both Admin controllers accept POST requests and share the native `Magento_Indexer::index` ACL resource. The grid uses the same permission to determine whether the actions are visible.
- [Reindex](../Controller/Adminhtml/Indexer/Reindex.php) passes the selected IDs to the reindexer. [Reindex ALL](../Controller/Adminhtml/Indexer/ReindexAll.php) passes all configured IDs.
- The [reindexer](../Model/Reindexer.php) resolves invalid prerequisites and dependent indexers for a partial selection, then follows Magento configuration order. It skips indexers that are already working. Once Magento marks a shared index valid, subsequent indexers sharing it can reuse that result within the request.
- When an individual indexer throws an exception, the reindexer logs the indexer ID and exception, records the failure and continues. The [Admin controller](../Controller/Adminhtml/Indexer/AbstractReindex.php) redirects to the grid and displays messages for the outcomes.

Reindexing is synchronous. Use `bin/magento indexer:reindex` when the catalog is too large to complete within the Admin request timeout.

## Staging checklist

- [ ] Run `bin/magento module:status MB_AdminReindex` after installation and confirm that the module is enabled.
- [ ] Open **System → Tools → Index Management** with a role that has the ACL permission. Check that both actions appear and can be submitted.
- [ ] Check that a restricted role without **Index Management** cannot use the actions.
- [ ] Select one or more indexers, run **Reindex**, and verify the resulting statuses and Admin messages.
- [ ] Clear the selection, run **Reindex ALL**, and verify that the confirmation dialog and reindexing both work.
- [ ] Confirm that invalid prerequisites, dependent indexers and shared indexes are handled as expected for the staging catalog.
- [ ] If an indexer is already running or one fails, check that Admin reports the outcome and processing continues for the remaining indexers. Check Magento logs for failed indexer details.

[Previous compatibility checks](test-reports/compatibility.md)
