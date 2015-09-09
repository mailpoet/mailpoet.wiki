Implemented calls:

- [Fetch post types](#fetch-post-types)
- [Fetch taxonomies of a post type](#fetch-taxonomies)
- [Fetch terms of a list of taxonomies](#fetch-terms)

Calls yet to be implemented:

- [Fetch posts](#posts)
- [Fetch a list of posts in editor format](#automated-latest-content)
- [Save newsletter](#save)
- [Preview newsletter](#preview)


### Fetch post types

#### Results:
Direct results from Wordpress call `get_post_types(array(), 'objects')`

### Fetch taxonomies

#### Parameters:
- `postType` - type of post. E.g. `post`, `page`, `mailpoet_page`

#### Results:
A hash from Wordpress call `get_object_taxonomies(postType, 'objects')`

### Fetch terms

#### Parameters:
- `taxonomies` - array of taxonomy names, e.g. `['category', 'post_tag']`
- `search` - search term, used to search in term labels. Defaults to empty string.
- `limit` - limits amount of terms returned, defaults to `10`
- `page` - which page of term list to return. Defaults to `1`

#### Results:
A hash from Wordpress call `get_terms(...)`

### Posts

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

### Automated Latest Content

This is intended for both ALC and Posts blocks. This call fetches actual posts and transforms them into editor format for use as contents.

#### Parameters:
- `amount`: amount of posts per page
- `contentType`: a Wordpress post type (e.g. `page`, `post`, `mailpoet_page`, etc.)
- `order`: order of posts by date. `newest` or `oldest`
- `posts`: (optional) array of post IDs to be selected
- `terms`: an array of terms (from `search_terms.php`) to search by
- other display options (`showDivider`, `displayType`, `titleOnly`, `titleFormat`...)

### Save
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


### Preview
Sends a preview of the newsletter to a specific email.

#### Parameters:
- `newsletter` - newsletter id
- `from_name`
- `from_email`
- `to_email` - where to send preview

#### Returns:
`success: true` or `error: 'error message'`