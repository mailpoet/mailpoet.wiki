## This page is now updated [here in Confluence](https://mailpoet.atlassian.net/wiki/display/MAILPOET/List+of+Known+Issues+in+Email+Rendering).

Below are known issues with the rendering of templates.

**1. [NO FIX] Buttons with the label on 2 lines or more are vertically collapsed to 1 line in Outlook 2013 and 2016 on Win 7**

![s](http://d.pr/i/LwF3+)

[Link to Litmus.](https://litmus.com/checklist/tests/2442568#ol2013)

**Solution:** make labels on a single line.


**2. [NO FIX] Gmail App doesn't remove the horizontal padding for 2 and 3 columns resulting in extra padding because the client doesn't support media queries**

UPDATE: as of September 2016, media queries are supported in Gmail!

![s](http://d.pr/i/17RnG+)

[Link to Litmus](https://litmus.com/checklist/tests/2461250#androidgmailapp)

**Solution:** don't use multiple columns if Gmail App is really important you!

**3. Vertical space between multiple columns in mobile is not existent**

![s](http://d.pr/i/HW9u+)

[Another example.](http://d.pr/i/11Q6F+). [And another.](http://d.pr/i/1b5Rk+) 

**Possible solution:** Add top or bottom margin of 20px between multiple columns for mobile only?


**4. Social icons: no padding or margins between icons in several email clients**

![s](http://d.pr/i/14SBj+)

List of email clients with this issue:

https://litmus.com/checklist/tests/2444990#ffgmailnew
https://litmus.com/checklist/tests/2444990#ol2013dpi120
https://litmus.com/checklist/tests/2444990#ol2016
https://litmus.com/checklist/tests/2444990#androidgmailapp
https://litmus.com/checklist/tests/2444990#gmailnew
https://litmus.com/checklist/tests/2444990#outlookcom

**Solution:** no easy fix for this one apparently. Possibly modify the PNGs to add invisible pixel left and right of each icon.

**5. footer widget > "Add your postal address here!" is rendered in bold in both browser and email clients with the tags `<b>...</b>`.**

The editor doesn't show it in bold. [See screenshot.](http://d.pr/i/M5Nk+)

**Solution:** it's a bug, it can wait.

**6. Nested lists: our editor doesn't display them, but all email clients do** 

![s](http://d.pr/i/1bHUn+)

**Solution**: display nested list in our Editor.

**7. Line-height for H2 and H3: margin at the top of these headers are currently too tight**

![s](http://d.pr/i/10vzq+) 

**Solution:** tell the user to simply add a new line. Otherwise, make the top-margin for H2 and H3 the same as the current bottom-margin.

**8. Yahoo: it has 2 issues with width of newsletter:**

Update 2016-07-08: these issues have been resolved by Yahoo.

A. It displays the newsletter as 100% full width of the viewport, and not 660px
B. The images are also stretched. Might be a after effect of A.

Link: https://litmus.com/checklist/tests/2462606#chromeyahoo
Link to 3 columns: https://litmus.com/checklist/tests/2461250#chromeyahoo

**Solution:** this is a new issue! Possible solution in the [Litmus forums.](https://litmus.com/community/discussions/5336-yahoo-mail-update-potentially-breaks-hybrid-emails). Standby...

**9. Custom color for links doesn't render**

Using tinyMCE to change the color of links works in the editor but doesn't render in browser or email clients.

In browser, the colors of the links are always the one set in the Styles tab:

![s](http://d.pr/i/1kwf6+)

**Solution**: if users need links in more than 1 color, ask them to use header, footers or buttons instead.

**10. [NO FIX] Outlook: some of its varieties (2013, 2016 on win 7) don't like short buttons**

![a](http://d.pr/i/1eLS9+)

**11. Outlook 2016 displays horizontal lines in some blocks**

![a](http://i.imgur.com/uA0e8AE.jpg)

Relevant discussion on Litmus: https://litmus.com/community/discussions/4990-outlook-2016-1px-horizontal-lines-showing-up-in-the-body

Moving block text style outside of `td` into a separate `span` seems to help according to my tests, but I have not pursued this further.

Before:

```
<td width="225" align="center" valign="middle" style="color:#000000; font-family:Helvetica, Arial, sans-serif; font-size:11px; line-height:13px; padding-top:17px; padding-bottom:14px;">
<a href="#" target="_blank" style="color:#000000 !important; display:inline-block; text-decoration:none;"><span style="color:#000000"><strong>FIND OUT MORE</strong><img src="images/cta-arrow.gif" width="14" height="11" border="0" alt="" style="margin-bottom:-1px;" /></span></a>
</td>
```

After:

```
<td width="225" align="center" valign="middle" style="color:#000000;font-size:11px; line-height:13px; padding-top:17px; padding-bottom:14px;">
<a href="#" target="_blank" style="color:#000000 !important; display:inline-block; text-decoration:none;"><span style="color:#000000;font-family:Helvetica, Arial, sans-serif; "><strong>FIND OUT MORE</strong><img src="images/cta-arrow.gif" width="14" height="11" border="0" alt="" style="margin-bottom:-1px;" /></span></a>
</td>
```

**12. Buttons displayed beneath a text box in the editor will not display immediately below them, if multiple columns are used**
https://files.slack.com/files-tmb/T02AL75TW-F564MG2CQ-b15748642e/image_960.png