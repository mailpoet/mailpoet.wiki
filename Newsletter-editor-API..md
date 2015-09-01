There are 4 calls needed right now:

### 1. Search terms
`search_terms.php` returns Wordpress post terms using `get_terms()` Wordpress function. This is used for ALC/Posts tag/category filter.

#### Parameters:
- `search`: search term
- `limit`: amount of terms to return
- `page`: page number of term search, defaults to 1
- `post_type`: a Wordpress post type (e.g. `page`, `post`, `mailpoet_page`, etc.)

#### Returns:
A JSON object with keys:
- `taxonomies`: a result of `get_object_taxonomies()` function call
- `results`: resulting terms that match given search parameters


### 2. Posts

This is intended for "Posts" block, to get a list of posts that can be inserted.

#### Parameters:
- `amount`: amount of posts per page
- `contentType`: a Wordpress post type (e.g. `page`, `post`, `mailpoet_page`, etc.)
- `post_status`: status of a post (e.g. `published`, `draft`, etc.)
- `order`: order of posts by date. `newest` or `oldest`
- `search`: search term
- `terms`: an array of terms (from `search_terms.php`) to search by.

#### Returns:
A JSON object with a list of matching posts, returned from `get_posts()` Wordpress function.

### 3. Automated Latest Content

This is intended for both ALC and Posts blocks. This call fetches actual posts and transforms them into editor format for use as contents.

#### Parameters:
- `amount`: amount of posts per page
- `contentType`: a Wordpress post type (e.g. `page`, `post`, `mailpoet_page`, etc.)
- `order`: order of posts by date. `newest` or `oldest`
- `posts`: (optional) array of post IDs to be selected
- `terms`: an array of terms (from `search_terms.php`) to search by
- other display options (`showDivider`, `displayType`, `titleOnly`, `titleFormat`...)

### 4. Save
Saves newsletter information to the database.

#### Parameters:

- `data`: a JSON object with newsletter content information
- `styles`: a JSON object with newsletter styles information
- `newsletter_subject`: newsletter title
- `newsletter_preheader`: newsletter preheader
- `newsletter`: newsletter id

#### Returns:
A hash with keys:
- `success`: `true`|`false`
- `time`: a time string (in Wordpress time format) of when save happened