We have identified what we consider to be our most major user flows within MailPoet plugin. These flows will help us focus and prioritize our testing efforts. They will also help us consider the impact of changes and the priority of issues.

These flows will continually evolve as the plugin develops with flows updated, added or re-prioritised.

| Section     | Flow Area           | Flow Description                                                                |
|-------------|---------------------|---------------------------------------------------------------------------------|
| Intro       | Wizard              | Complete 4/5 steps in the wizard process                                        |
| Emails      | Newsletters         | Send a regular newsletter now                                                   |
| Emails      | Newsletters         | Schedule for sending a regular newsletter                                       |
| Emails      | Newsletters         | Draft a regular newsletter for sending later                                    |
| Emails      | Newsletters	    | Ensure product links inside newsletter sends user to the right place            |
| Emails      | Newsletters	    | Proper calculation of the statistics about clicked, opened, unsubscribed…       |
| Emails      | Newsletters         | Save the template                                                               |
| Emails      | Newsletters         | Export the template                                                             |
| Emails      | Newsletters         | Import the template                                                             |
| Emails      | Newsletters         | Duplicate newsletter                                                            |
| Emails      | Newsletters         | Move newsletter(s) to the trash                                                 |
| Emails      | Newsletters         | Empty newsletter(s) from the trash                                              |
| Emails      | Newsletters         | Search newsletter(s)                                                            |
| Emails      | Newsletters         | Filter newsletter(s) by list                                                    |
| Emails      | Welcome Emails	    | Sent when someone subscribes to the list                                        |
| Emails      | Welcome Emails	    | Not sent when it is inactive                                                    |
| Emails      | Welcome Emails      | Proper calculation of the statistics about clicked, opened, unsubscribed…       |
| Emails      | Welcome Emails      | Received newsletter only once per setup                                         |
| Emails      | Post Notifications  | Sent when there are new posts, medias, pages…                                   |
| Emails      | Post Notifications  | Not sent when it is inactive                                                    |
| Emails      | Post Notifications  | Proper calculation of the statistics about clicked, opened, unsubscribed…       |
| Emails      | Post Notifications  | Can access history of sent newsletters                                          |
| Emails      | Post Notifications  | Can access sending status of the newsletter                                     |
| Emails      | Post Notifications  | Can access statistics of the newsletter                                         |
| Emails      | Re-Engagements      | Sent after a number of weeks/months of inactivity                               |
| Emails      | Re-Engagements      | Ensure the confirmation link tracks the last known engagement                   |
| Emails      | Re-Engagements      | Not sent when it is inactive                                                    |
| Emails      | Re-Engagements      | Proper calculation of the statistics about clicked, opened, unsubscribed…       |
| Emails      | WC Emails           | Email sent when a customer abandons his cart                                    |
| Emails      | WC Emails           | Not sent email of Abandoned Cart if it is inactive                              |
| Emails      | WC Emails           | Email sent when a customer makes their first purchase                           |
| Emails      | WC Emails           | Not sent email of First Purchase if it is inactive                              |
| Emails      | WC Emails           | Email sent when a customer buys specific product                                |
| Emails      | WC Emails           | Not sent email of Specific Product if it is inactive                            |
| Emails      | WC Emails           | Email sent when buying a product in specific category                           |
| Emails      | WC Emails           | Not sent email of Specific Category if it is inactive                           |
| Emails      | WC Emails           | Proper calculation of clicked/opened/$ in the statistics                        |
| Emails      | WC Emails           | All emails should be sent only once                                             |
| Emails      | WC Emails           | Not received duplicates if purchased multiple products                          |
| Forms	      | Form Listing	    | Add a new form by choosing a template                                           |
| Forms	      | Form Listing	    | Add a new blank form                                                            |
| Forms	      | Form Listing	    | Move a form to the trash                                                        |
| Forms	      | Form Listing	    | Duplicate a form                                                                |
| Forms	      | Form Listing	    | Delete all forms from the trash                                                 |
| Forms	      | Form Listing	    | Inactive form does not display on the front-end                                 |
| Forms	      | Form Editor	    | Create a popup form with multiple radio buttons field                           |
| Forms	      | Form Editor	    | Create a slide-in form with Columns block                                       |
| Forms	      | Form Editor	    | Create a below-page form with List Selection block                              |
| Forms	      | Form Editor	    | Create a fixed-bar form with mandatory checkbox field                           |
| Forms	      | Form Editor	    | Form preview is working with all options on the left                            |
| Forms	      | Front-End	    | Seeing confirmation after subscribing on same page                              |
| Forms	      | Front-End	    | Redirecting to another page after subscribing                                   |
| Forms	      | Front-End	    | Passing built-in captcha after subscribing                                      |
| Forms	      | Front-End	    | Seeing popup at the bottom screen for mobiles                                   |
| Subscribers | Listing	            | Add a new subscriber                                                            |
| Subscribers | Listing	            | Subscribe to a form and ensure that subscriber is subscribed                    |
| Subscribers | Listing	            | Subscribe through WC Checkout and ensure that subscriber is subscribed          |
| Subscribers | Listing	            | Ensure the Manage Subscription page is in sync with the data in Edit Subscriber |
| Subscribers | Listing	            | Ensure the Unsubscribe page unsubscribes a user from the subscribers page       |
| Subscribers | Listing	            | Move to a trash an existing subscriber                                          |
| Subscribers | Listing	            | Delete from the trash existing subscriber                                       |
| Subscribers | Listing	            | Filter subscribers by statuses and lists                                        |
| Subscribers | Edit User	    | Edit an existing subscriber                                                     |
| Subscribers | Statistics	    | Check the statistics of the existing subscriber                                 |
| Subscribers | Import  	    | Import subscribers via paste-box field                                          |
| Subscribers | Import  	    | Import subscribers via uploaded file                                            |
| Subscribers | Import  	    | Import subscribers via key from MailChimp                                       |
| Subscribers | Export  	    | Export subscribers via CSV file                                                 |
| Subscribers | Export  	    | Export subscribers via Excel file                                               |
| Lists	      | Listing		    | Add a new list                                                                  |
| Lists	      | Listing		    | Recalculate now button recalculates subs count                                  |
| Lists	      | Listing		    | Move to the trash existing list                                                 |
| Lists	      | Listing		    | Delete from the trash existing list                                             |
| Lists	      | Listing		    | View subscribers of the list                                                    |
| Lists	      | Listing		    | Duplicate a list                                                                |
| Lists       | Edit List	    | Edit an existing list                                                           |
| Segments    | Listing 	    | Add a new segment                                                               |
| Segments    | Edit Segment	    | Edit an existing segment                                                        |
| Segments    | Listing 	    | Move a segment to the trash                                                     |
| Segments    | Listing 	    | Delete a segment from the trash                                                 |
| Segments    | Listing 	    | View subscribers of the segment                                                 |
| Segments    | Edit Segment	    | Make a complex segment based on Any value                                       |
| Segments    | Edit Segment	    | Make a complex segment based on All value                                       |
| Segments    | Listing 	    | Check the counter for subscribers in your plan                                  |
| Settings    | Basics	            | Default sender authorized                                                       |
| Settings    | Basics	            | Default sender unauthorized (popup)                                             |
| Settings    | Basics	            | Subscribe in comments                                                           |
| Settings    | Basics	            | Subscribe in registration form                                                  |
| Settings    | Basics	            | Custom Manage Subscription page                                                 |
| Settings    | Basics	            | Custom Unsubscribe pages                                                        |
| Settings    | Basics	            | Custom Re-engagement page                                                       |
| Settings    | Basics	            | New subscriber & stats notifications                                            |
| Settings    | Basics	            | Shortcode generator                                                             |
| Settings    | Sign-up Confirm     | Enable/Disable sign-up confirmation                                             |
| Settings    | Sign-up Confirm	    | Email’s subject and content                                                     |
| Settings    | Sign-up Confirm	    | Custom page for redirecting after confirming                                    |
| Settings    | Send With…	    | MailPoet Sending Service                                                        |
| Settings    | Send With…	    | Other sending services such as Amazon, Sendgrid…                                |
| Settings    | WooCommerce	    | Opt-in on WC checkout to subscribe users to                                     |
| Settings    | WooCommerce	    | Use MailPoet to customize WC emails                                             |
| Settings    | Advanced	    | Newsletter task scheduler (corn)                                                |
| Settings    | Advanced	    | Enable or disable open and click tracking                                       |
| Settings    | Advanced	    | Stop sending to inactive subscribers after x time                               |
| Settings    | Advanced	    | Protect forms against spam signups via ReCaptcha                                |
| Settings    | Advanced	    | Roles and capabilities configured by installing a 3rd party plugin              |
| Settings    | Advanced	    | Recalculate Subscriber Scores                                                   |
| Settings    | Advanced	    | Reinstall from scratch                                                          |
| Settings    | Key Activation	    | Can validate a valid activation key                                             |