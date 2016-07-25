# Routers methods & current response

### Router\AutomatedLatestContent.php
- `getPostTypes()`
--> array()

- `getTaxonomies($args)`
--> array()

- `getTerms($args)`
--> array()

- `getPosts($args)`
--> array()

- `getTransformedPosts($args)`
--> array()

- `getBulkTransformedPosts($args)`
--> array()


### Router\Cron.php
- `start()`
--> array(
    'result' => bool
    'errors' => array()
    'message' => string
  )

- `stop()`
--> array('result' => bool)

- `getStatus()`
--> mixed (array representation of $daemon->value or false)

### Router\CustomFields.php
- `getAll()`
--> array()

- `delete($id)`
--> array(
    'result' => bool
    'field' => array()
  )

- `save($data = array())`
--> array(
    'result' => bool
    'errors' => array()
    'field' => array()
  )

- `get($id)`
--> mixed (array representation of custom field or false)

### Router\Forms.php

- `get($id = false)`
--> mixed (array() or false)

- `listing($data = array())`
--> array() (listing_data)

- `create()`
--> array(
    'result' => bool,
    'errors' => array(),
    'form_id' => int
  )

- `save($data = array())`
--> array(
    'result' => bool,
    'errors' => array(),
    'form_id' => int
  )

- `previewEditor($data = array())`
--> array(
    'html' => string
    'css' => string
  )

- `exportsEditor($id)`
--> mixed (false or
    array(
      'html' => string
      'php' => string
      'iframe' => string
      'shortcode' => string
    )
  ))

- `saveEditor($data = array())`
--> mixed (false or
    'result' => bool
    'is_widget' => bool
    'errors' => array()
  )

- `restore($id)`
--> bool

- `trash($id)`
--> bool

- `delete($id)`
--> mixed (false or int)

- `duplicate($id)`
--> mixed (false or array)

- `bulkAction($data = array())`
--> mixed (determined by the called model's bulk action)

### Router\ImportExport.php
-- `getMailChimpLists($data)`
--> array(
      'result' => bool
      'data' => array()
    )

-- `getMailChimpSubscribers($data)`
--> array(
      'result' => bool
      'data' => array
    )

-- `addSegment($data)`
--> array(
      'result' => bool
      'segment' => $segment->asArray()
    )

-- `addCustomField($data)`
--> array(
      'result' => bool
      'customField' => $customField->asArray()
    )

-- `processImport($data)`
--> array(
      'result' => false
      'errors' => array()
      'data' => array()
      'profiler' => int
    )

-- `processExport($data)`
--> array(
      'result' => bool
      'errors' => array()
      'data' => array(
        'totalExported' => int
        'exportFileURL' => string
      )
    )

### Router\Mailer.php
-- `send($data)`
--> array(
    'result' => bool,
    'errors' => array()
  )

### Router\Newsletters.php
- `get($id = false)`
--> returns array() or false

- `save($data = array())`
--> array(
      'result' => bool
      'errors' => array()
    )

- `setStatus($data = array())`
--> array(
      'result' => bool,
      'status' => $newsletter->status
    )

- `restore($id)`
--> bool

- `trash($id)`
--> bool

- `delete($id)`
--> 1 (success) or false

- `duplicate($id = false)`
--> bool

- `showPreview($data = array())`
--> array(
      'result' => bool
      'data' => array('url' => $preview_url)
      'errors' => array()
    )

- `sendPreview($data = array())`
--> array(
      'result' => bool
      'errors' => array()
    )

- `listing($data = array())`
--> array() (listing_data)

- `bulkAction($data = array())`
--> mixed (determined by the called model's bulk action)

- `create($data = array())`
-> array(
    'result' => bool
    'newsletter' => $newsletter->asArray()
    'errors' => array()
  )

### Router\NewsletterTemplates.php
- `get($id = false)`
--> array() or false

- `getAll()`
--> array()

- `save($data = array())`
--> bool

- `delete($id)`
--> bool

### Router\Segments.php
- `get($id = false)`
--> array() or false

- `listing($data = array())`
--> array() (listing_data)

- `save($data = array())`
--> array(
      'result' => bool
      'errors' => array()
    )

- `restore($id)`
--> bool

- `trash($id)`
--> bool

- `delete($id)`
--> 1 (success) or false

- `duplicate($id)`
--> array() or false

- `synchronize()`
--> bool

- `bulkAction($data = array())`
--> mixed (determined by the called model's bulk action)

### Router\SendingQueue.php
- `add($data)`
--> array(
      'result' => bool
      'errors' => array()
      'data' => array(
        'message' => string
      )
    )

- `pause($newsletter_id)`
--> array(
      'result' => bool
    )

- `resume($newsletter_id)`
--> array(
      'result' => bool
    )

### Router\Settings.php
- `get()`
--> array()

- `set($settings = array())`
--> bool

### Router\Setup.php
- `reset()`
--> array(
      'result' => bool
    )

### Router\Subscribers.php
- `get($id = null)`
--> array() or false

- `listing($data = array())`
--> array() (listing_data)

- `save($data = array())`
--> array(
      'result' => bool
      'errors' => array()
    )

- `subscribe($data = array())`
--> array(
      'result' => bool
      'errors' => array()
      'page' => string (url)
    )

- `restore($id)`
--> bool

- `trash($id)`
--> bool

- `delete($id)`
--> 1 (success) or false

- `bulkAction($data = array())`
--> mixed (determined by the called model's bulk action)