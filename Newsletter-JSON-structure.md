This page will describe the basic idea of how newsletters are structured and how containers work.

# Basic structure

Newsletter information is stored in a JSON object. The object has these keys:

- `subject`: title of a newsletter
- `preheader`: preheader, visible in email clients on the same line as the subject, except this is a part of contents.
- `id`: ID of a newsletter.
- `body`: JSON of newsletter contents

Contents of `body`:
- `content`: content blocks of the newsletter. Usually the value will be of a vertical root container.
- `globalStyles`: an object, describing global styles of a newsletter. Things like text sizes, colors, etc.

Sample JSON:
```
{
  body: {
    body: { type: 'container', ... },
    globalStyles: { text: { ... }, ... },
  }
  subject: 'My first newsletter',
  preheader: 'Thanks for buying xxxx!'
  id: 15,
}
```

## Global styles

Let's take a look at `globalStyles` field next, because it's pretty simple.

`globalStyles` is a JSON object, that contains global newsletter styles.
These styles are simply base styles and may be overridden at individual block level.
At this time this is the information contained within:

- `background` with `backgroundColor` of a newsletter (body background color)
- `h1` with `fontSize`, `fontFamily`, `fontColor`
- `h2` with `fontSize`, `fontFamily`, `fontColor`
- `h3` with `fontSize`, `fontFamily`, `fontColor`
- `text` with `fontSize`, `fontFamily`, `fontColor`
- `link` with `textDecoration` and `fontColor`
- `newsletter` with `backgroundColor` (content wrapper background color)

## Contents

Moving on to contents. Contents are just one big JSON object, which describes which blocks will be shown in which positions and what information they will display.

A content block is represented by a JSON object. A block will always have a `type` attribute. It may also have other data attributes if needed (e.g. a Text block will have a `text` attribute). E.g.:

```
{
  type: 'text',
  text: 'Display problems? View it in your browser!',
}
```

Currently the editor supports these content blocks: `automatedLatestContent`, `button`, `container`, `divider`, `footer`, `header`, `image`, `posts`, `social`, `spacer`, `text`.

Some of those blocks are really basic, thus may be used independently: `button`, `divider`, `footer`, `header`, `image`, `spacer`, `text`.

Other blocks are more complex and may depend on other blocks to display their contents: `automatedLatestContent`, `container`, `posts`, `social`.

### Containers

Let's take a look at containers. Containers are intended to group blocks into groups, which is useful when creating columns.

A container block always has an `orientation`. It may be `vertical` or `horizontal` (by default it's `vertical`).
A container will have a `blocks` attribute, which is always an array. This is where information of other blocks will be contained.

Let's take a look at a simple example. Suppose we want to describe a container with 3 text blocks in it.
It would look like this:

![Simple vertical container](http://tautvidas.com/mailpoet_wiki/editor_simple_vertical_container.png)

Here the black rectangle represents a container and red rectangles represent text blocks.

And the resulting JSON would look like this:
```
{
  type: 'container',
  orientation: 'vertical',
  blocks: [{
    type: 'text',
    text: 'Text block 1',
  }, {
    type: 'text',
    text: 'Text block 2',
  }, {
    type: 'text',
    text: 'Text block 3',
  }],
}
```

Now, if we want to do exactly the same, but have all three text blocks line up horizontally:

![Simple horizontal container](http://tautvidas.com/mailpoet_wiki/editor_simple_horizontal_container.png)

Here the black rectangle represents a container and red rectangles represent text blocks.

The resulting JSON would look like this:
```
{
  type: 'container',
  orientation: 'horizontal',
  blocks: [{
    type: 'text',
    text: 'Text block 1',
  }, {
    type: 'text',
    text: 'Text block 2',
  }, {
    type: 'text',
    text: 'Text block 3',
  }],
}
```

If you compare the horizontal version with the vertical version, you will notice that the only thing that has changed is the `orientation` attribute.
So it's important to note, that the children do not care about their parents, nor do parents make any exceptions as to how children are rendered in any orientation.
So essentially we're describing how child blocks will be displayed in one direction. (Do you see any resemblance to [Android's LinearLayout?](http://developer.android.com/guide/topics/ui/layout/linear.html))

### Nested containers
So far we've used simple text blocks in simple cases. However, instead of a text block we can add any type of a block into a container, including another container.
In principle, we could have as many nested containers and blocks as we want.
And that actually allows us to create complex newsletter structures with simple building blocks.

Nested containers are the basis for "Layout blocks", which are the basic structural blocks from the viewpoint of a user. They allow to create one, two and three column layouts.

Let's recreate all three layouts: one, two and three columns.
Let's start just with the column. A column could be represented by a vertical container, where each block is placed one under another. A good example of this is the first example with vertical container.
Now if we want to place two or three columns side by side, they would have to be children of a horizontal container:

```
{
  type: 'container',
  orientation: 'horizontal',
  blocks: [
    {
      type: 'container',
      orientation: 'vertical',
      blocks: [
        {
          type: 'text',
          text: 'Column 1 text 1',
        }, {
          type: 'text',
          text: 'Column 1 text 2',
        }, {
          type: 'text',
          text: 'Column 1 text 3',
        },
      ],
    }, {
      type: 'container',
      orientation: 'vertical',
      blocks: [
        {
          type: 'text',
          text: 'Column 2 text 1',
        }, {
          type: 'text',
          text: 'Column 2 text 2',
        }, {
          type: 'text',
          text: 'Column 2 text 3',
        },
      ],
    }, {
      type: 'container',
      orientation: 'vertical',
      blocks: [
        {
          type: 'text',
          text: 'Column 3 text 1',
        }, {
          type: 'text',
          text: 'Column 3 text 2',
        }, {
          type: 'text',
          text: 'Column 3 text 3',
        },
      ],
    },
  ],
}
```

Which would look like this:

![](http://tautvidas.com/mailpoet_wiki/editor_three_column_layout.png)

So essentially the number of vertical containers in this case controls the number of horizontal columns.

Or in a more general case, if you prefer a tree representation:

![](http://tautvidas.com/mailpoet_wiki/editor_column_tree.png)

And that's the general idea. Of course, some attributes were left out for the sake of clarity.

### Posts, ALC and social icons

These blocks leverage similar ideas to how container blocks behave.

ALC block actually relies on container block to display it's contents.

When inserting selected posts via Posts block, those contents will leverage behavior of container block to replace the Posts block itself with those contents.

Social icons block uses the same technique to display individual social icons.

### Regular newsletter

The wrapper is a vertical container. To it users may add layout blocks (which are horizontal containers with vertical containers for each column), to column containers users may add regular content blocks. And that is basically it.