# Changing the Front Page to Display Categories

Mukurtu 2.0.7 and later comes with an optional "Browse by Category" view. Follow this procedure if you would like the front page to display categories rather than communities.

As a site administrator:

* Visit '/admin/structure/features' and enable "Mukurtu Views & Pages" if not already enabled
* Edit the front page context by visiting '/admin/structure/context/list/front_page/edit'
* Click "Blocks" in the "Reactions" section
* In the "Content" section, remove "View: communities_content"
* In the "Views" section, find and select "View: Browse Digital Heritage by Category". Click "+ Add" in the "Content" section
* Click "Save"
* Visit the front page, you should now see "Browse by Category"
* Optional: Edit each category taxonomy term and add a thumbnail image

