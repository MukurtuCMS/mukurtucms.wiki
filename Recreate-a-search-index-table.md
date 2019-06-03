Occasionally on update, some items may not be properly indexed for search and browse. 

* Go to ‘admin/config/search/search_api/index/default_node_index/fields’
    * Uncheck timestamp (should only be one), click ‘Save Changes’
    * ![Re-index_1](http://mukurtu.org/wp-content/uploads/2019/04/Re-index_1-copy.png)
* Go to ‘admin/config/search/search_api’
    * Click the operations dropdown next to ‘Default Node Index’ and disable it
    * ![Re-index_2](http://mukurtu.org/wp-content/uploads/2019/04/Re-index_2-copy.png)
* Go to 'admin/structure/features/ma_search_api'
    * Revert any non-default components to default
    * ![Re-index_3](http://mukurtu.org/wp-content/uploads/2019/04/Re-index_3-copy.png)
* Go to ‘admin/config/search/search_api/index/default_node_index’
    * Queue all for re-indexing
    * Index now
    * ![Re-index_4](http://mukurtu.org/wp-content/uploads/2019/04/Re-index_4-copy.png)