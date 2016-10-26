These are the steps needed to prepare and publish a new release of MailPoet.

1. Ensure all issues have been merged into `master` branch and all tests pass;
2. Update release version in `/mailpoet.php` and `readme.txt`;
3. Update list of changes in changelogs:
  - `views/update.html`
  - `readme.txt`
4. Run `./build.sh` script to build the release, this will generate a `/mailpoet.zip` distributable archive;
5. Install this distributable on a test machine (e.g. our Vagrant test VM) and ensure features are working properly;
6. If release is working properly, commit and push plugin version changes to `master`;
7. Create a new release:
  - Open [releases page](https://github.com/mailpoet/mailpoet/releases);
  - Assign a new version ;
  - Describe the changes;
  - If this is an internal version, mark as "__This is a pre-release__";
  - Select and upload the `/mailpoet.zip` distributable archive;
  - "Publish release".
8. Install the new version of the plugin to our test site at [test.mailpoet.net](http://test.mailpoet.net).

That's it!