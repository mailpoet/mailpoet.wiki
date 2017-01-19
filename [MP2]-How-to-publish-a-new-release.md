# How to release a new version of MP2 (free & premium)

## Notes
- the "Dev" column of the packager can be ignored, it used to be our "beta" branch a long time ago.
- if the changelog on the WP repo fails to update, make a dummy commit using the following command: `svnmucc propset dummy_prop 0 -m "increases revision" https://plugins.svn.wordpress.org/wysija-newsletters`

## Free (`wysija-newsletters`)
1. Make sure all pull requests are merged into the master branch.
2. Update the version number in the following files:
  - `index.php`: `Version: 2.x.y`
  - `readme.txt`: `Stable tag: 2.x.y`
  - `core/base.php`: `static $version = '2.x.y';`
3. Update the changelog in `readme.txt`.
4. Commit and push your changes onto the master branch.
5. Go to http://packager.mailpoet.com/ and click on the "Package" button below "Free" > "Master". This will pull the latest version off the master branch, grab translations from transifex and build the release.
6. Once the operation is complete, the version number below "Master" should now be the new version number. Click on the "Download" button to get the plugin.
7. Extract the downloaded zip and overwrite the SVN repository's trunk folder with its content. In order to release the new version onto the WordPress plugins repositoy, simply follow Task 2 & Task 3 from [this page](https://wordpress.org/plugins/about/svn/).


---
## Premium (`wysija-newsletters-premium`)
1. Make sure all pull requests are merged into the master branch.
2. Update the version number in the following files:
  - `index.php`: `Version: 2.x.y`
  - `index.php`: `return '2.x.y';`
3. Commit and push your changes onto the master branch.
4. Go to http://packager.mailpoet.com/ and click on the "Package" button below "Premium" > "Master".
5. In order to make the new version publicly available, look under "Premium" > "Public", you should see the current version highlighted in green. Click on the new version, it should show a warning, confirm and voilà! 
