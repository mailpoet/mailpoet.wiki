### Router\AutomatedLatestContent.php
- `getPostTypes()`
-> array()

- `getTaxonomies($args)`
-> array()

- `getTerms($args)`
-> array()

- `getPosts($args)`
-> array()

- `getTransformedPosts($args)`
-> array()

- `getBulkTransformedPosts($args)`
-> array()


### Router\Cron.php
- `start()`
-> array(
    'result' => bool
    'errors' => array()
    'message' => string
  )

- `stop()`
-> array('result' => bool)

- `getStatus()`
-> mixed (array representation of $daemon->value or false)

### Router\CustomFields.php
- `getAll()`
-> array()

- `delete($id)`
-> array(
    'result' => bool
    'field' => array()
  )

- `save($data = array())`
-> array(
    'result' => bool
    'errors' => array()
    'field' => array()
  )

- `get($id)`
-> mixed (array representation of custom field or false)

### Router\Forms.php

- `get($id = false)`
-> mixed (array() or false)

- `listing($data = array())`
-> array() (listing_data)

- `create()`
-> array(
    'result' => bool,
    'errors' => array(),
    'form_id' => int
  )

- `save($data = array())`
-> array(
    'result' => bool,
    'errors' => array(),
    'form_id' => int
  )

- `previewEditor($data = array())`
-> array(
    'html' => string
    'css' => string
  )

- `exportsEditor($id)`
-> mixed (false or
    array(
      'html' => string
      'php' => string
      'iframe' => string
      'shortcode' => string
    )
  ))

- `saveEditor($data = array())`
-> mixed (false or
    'result' => bool
    'is_widget' => bool
    'errors' => array()
  )

- `restore($id)`
-> bool

- `trash($id)`
-> bool

- `delete($id)`
-> mixed (false or int)

- `duplicate($id)`
-> mixed (false or array)

- `bulkAction($data = array())`
-> mixed (determined by the called model's bulk action)