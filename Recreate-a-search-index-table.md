Occasionally on update, some items may not be properly indexed for search and browse. 

* Go to ‘admin/config/search/search_api/index/default_node_index/fields’
    * Uncheck timestamp (should only be one), click ‘Save Changes’
* Go to ‘admin/config/search/search_api’
    * Click the operations dropdown next to ‘Default Node Index’ and disable it
* Go to 'admin/structure/features/ma_search_api'
    * Revert any non-default components to default
* Go to ‘admin/config/search/search_api/index/default_node_index’
    * Queue all for re-indexing
    * Index now