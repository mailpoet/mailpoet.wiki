Left: editor, right: browser preview
![expectation-vs-reality](https://cloud.githubusercontent.com/assets/996334/10365283/348f4196-6dba-11e5-9a62-82b32a0b0cb5.jpg)

- [ ] 1. Body Background color. In editor, was set as #ccc6c6. As you can see this is different in editor vs browser. The background in browser is correct, the preview color is #cfcaca. Also noted on viewing source in browser, that css background-color is set to #ccc6c6 but bgcolor is #333333.

- [ ] 1. Header: In browser, the font size and alignment are disregarded. On view source for browser, css for text-align and font-size are not present.

- [ ] 2. Heading fonts - defaults for heading tag styling must be added. I have not set bold on the headings but in browser preview bold is applied by browser css. So font-style:none and font-weight:normal should be set and changed if bold or italics are set. Advise that margins and padding should be reset too.

- [ ] 3. Right column has a background color set, this is not present in the browser preview. On the right column table, the same issue exists with background color as the body (bgcolor different). The background-color is set as #fff.

- [ ] 4. Link color set in styles section is being applied to buttons, which shouldn't happen (button text now invisible as set to the same color).

- [ ] 5. Social icons need to be set to display:inline-block instead of inline to prevent the underlining issue.

- [ ] 6. Line height difference between editor & preview should be. Ideally, it should be 140% of x-height. In preview it's very hard to read at the moment.