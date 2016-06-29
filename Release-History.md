### As of Jun 29, 2016, release notes can be found in the [Changelog](https://github.com/dpla/frontend/blob/develop/Changelog.md).

### [v21.1.1](../releases/tag/v21.1.1) - May 10, 2016

* Remove DPLAfest 2016 slide from homepage slideshow

### [v21.1.0](../releases/tag/v21.1.0) - May 4, 2016

* Make verification of api's SSL cert optional

### [v21.0.0](../releases/tag/v21.0.0) - Apr 21, 2016

* Add thumbnail proxy support

### [v20.4.6](../releases/tag/v20.4.6) - Apr 7, 2016

* Update nav menu

### [v20.4.5](../releases/tag/v20.4.5) - Jan 28, 2016

* Ensure edm:object values are HTTP(S) URIs when building thumbnails
* Reenable Codeclimate
* Forbid tampering with the `:back_uri` parameter

### [v20.4.3](../releases/tag/v20.4.3) - Dec 21, 2015

* Add slide to homepage slideshow

### [v20.4.2](../releases/tag/v20.4.2) - Dec 7, 2015

* Update menu

### [v20.4.1](../releases/tag/v20.4.1) - Nov 10, 2015

* Hyperlink item thumbnails

### [v20.4.0](../releases/tag/v20.4.0) - Nov 4, 2015

* Add date to search results
* Remove assets gem

### [v20.3.1](../releases/tag/v20.3.1) - Oct 20, 2015

* Fix outreach link in education menu

### [v20.3.0](../releases/tag/v20.3.0) - Oct 20, 2015

* Add Primary Source Sets slide to slide deck
* Add Education menu

### [v20.2.1](../releases/tag/v20.2.1) - Oct 16, 2015

* Set default thumbnail for `sourceResource.type='moving image'` (fixes [#8080](https://issues.dp.la/issues/8080))

### [v20.2.0](../releases/tag/v20.2.0) - Oct 5, 2015

* Tighten fog-related dependencies
* Remove capistrano-deploy from Gemfile (refs [#7840](https://issues.dp.la/issues/7840))
* Changes to top-level menu items (fixes [#8054](https://issues.dp.la/issues/8054))
* Remove obsolete files (fixes [#7840](https://issues.dp.la/issues/7840))

### [v20.1.6](../releases/tag/v20.1.6) - Sep 10, 2015

* Edit nav menu (fixes [#7988](https://issues.dp.la/issues/7988))

### [v20.1.5](../releases/tag/v20.1.5) - Sep 2, 2015

* Pin `rails-backbone` to `~> 0.9.10` (fixes [#7954](https://issues.dp.la/issues/7954))

### [v20.1.4](../releases/tag/v20.1.4) - Aug 31, 2015

* Ensure page limits are only enforced on bookshelf (fixes [#7915](https://issues.dp.la/issues/7915))
* Change drop-down for 'Collection Curation Corps' (fixes [#7895](https://issues.dp.la/issues/7895))
* Pin rails_config to version 0.4.0


### [v20.1.1](../releases/tag/v20.1.1) - Aug 6, 2015

* Fix missing property error in Coffeescript file
* Make bookshelf endpoint reject high page numbers

### [v20.1.0](../releases/tag/v20.1.0) - July 15, 2015

* Fix devise and better_errors versions in Gemfile. ([#7841](https://issues.dp.la/issues/7841))
* Remove facets from bookshelf query. ([#7842](https://issues.dp.la/issues/7842))

### [v20.0.8](../releases/tag/v20.0.8) - June 9, 2015
* Fix map layout on mobile

### [v20.0.7](../releases/tag/v20.0.7) - June 5, 2015
* Add map instructions (task [#7759](https://issues.dp.la/issues/7759))
* Show facets by default on map and timeline (task [#7756](https://issues.dp.la/issues/7756))
* Remove border around search results explanations (task [#7761](https://issues.dp.la/issues/7761))
* Add tooltips to search view icons (task [#7752](https://issues.dp.la/issues/7752))

### [v20.0.6](../releases/tag/v20.0.6) - May 22, 2015
* Change nav link

### [v20.0.5](../releases/tag/v20.0.5) - May 14, 2015
* Render displayDates when sourceResource.date is Array
* Change nav link

### [v20.0.4](../releases/tag/v20.0.4) - April 21, 2015
* Remove DPLAFest 2015 from carousel slider

### [v20.0.3](../releases/tag/v20.0.3) - March 3, 2015
* Add DPLAFest 2015 to carousel slider (fixes #7787)

### [v20.0.2](../releases/tag/v20.0.2) - January 26, 2015
* Update DPLAfest 2015 link

### [v20.0.1](../releases/tag/v20.0.1) - January 22, 2015
* Update DPLA 'Get Involved' nav

### [v20.0.0](../releases/tag/v20.0.0) - January 13, 2015
* Use S3 for storage of assets app library assets

### [v19.1.2](../releases/tag/v19.1.2) - December 24, 2014
* Update gems
* Update carousel links and images.

### [v19.1.1](../releases/tag/v19.1.1) - November 6, 2014

* Add turnout gem for maintenance mode
* Update gems
* Compact description field to remove `nil` elements

### [v19.0.2](../releases/tag/v19.0.2) - Oct 16, 2014

* Request up to 50 items at a time when generating lists (#task [#7620](https://issues.dp.la/issues/7620), pull request [#34](https://github.com/dpla/frontend/pull/34))
* Add "GIF IT UP" link to "Get Involved" dropdown menu (#task [#7721](https://issues.dp.la/issues/7721), pull request [#38](https://github.com/dpla/frontend/pull/38))

### [v19.0.1](../releases/tag/v19.0.1) - Oct 9, 2014

* Remove "Welcome" from home page `<meta>` and `<title>` tags (task[#7666](https://issues.dp.la/issues/7666), pull request [#36](https://github.com/dpla/frontend/pull/36))
* Add `<meta>` description tag to home page (task [#7667](https://issues.dp.la/issues/7667), pull request [#36](https://github.com/dpla/frontend/pull/36))

### [v19.0.0](../releases/tag/v19.0.0) - Sep 2, 2014

* Change mapping of Format to `sourceResource.format` ([#7637](https://issues.dp.la/issues/7637))

Starting with Release 19.0.0, release names will follow the [Semantic Versioning](http://semver.org/) standard.

### [v18.0](../releases/tag/v18.0) - Aug 25, 2014

* Added functionality to refine searches using the new `admin.contributingInstitution` field and facet.  `admin.contributingInstitution` aggregates `dataProvider` and `intermediateProvider` ([#7596](https://issues.dp.la/issues/7596))

* Added awesome print gem to assist with testing and development (test group only).

### [v17.3](../releases/tag/v17.3) - Aug 1, 2014

* Updated isShownAt to parse array of strings ([#7611](https://issues.dp.la/issues/7610))

### [v17.2](../releases/tag/v17.2) - Jul 27, 2014

* Updated hasView to parse array of hashes ([#7610](https://issues.dp.la/issues/7610))

### [v17.1](../releases/tag/v17.1) - Jul 24, 2014

* Reverted changes to map zoom level (7276)

### [v17.0](../releases/tag/v17.0) - Jul 24, 2014

* Added tutorials to help menu ([#7566](https://issues.dp.la/issues/7566))
* MAPV3.1 intermediateProvider and rights ([#7592](https://issues.dp.la/issues/7592))

### [v16.0](../releases/tag/v16.0) - Jun 30, 2014

* Fixed error message ([#7572](https://issues.dp.la/issues/7572))
* removed double periods in item descriptions ([#7535](https://issues.dp.la/issues/7535))
* Refactored yml config files and removed unused settings variables ([#7571](https://issues.dp.la/issues/7571))
* Added `config.log_level = :debug` to development.rb
* Represent entire US on map (7276)

Upgrading:

Step 1. Before merging the new branch, backup any of the following configuration files you have in your current version:

```
config/settings.yml
config/settings/#{environment}.yml
config/environments/#{environment}.yml

config/settings.local.yml
config/settings/#{environment}.local.yml
config/environments/#{environment}.local.yml
```

Step 2. After merging the new branch, create a file at `config/settings.local.yml` if you do not already have one.  Edit this file, using `config/settings.local.yml.example` as an example.  You may need to refer to the files you backed up in step 1.  If the same settings variable has been defined in more than one of your backed-up files, refer to the list above; files lower on the list override those higher on the list.

Step 3. Delete any of the following files that remain:

```
config/settings/#{environment}.yml
config/environments/#{environment}.yml

config/settings/#{environment}.local.yml
config/environments/#{environment}.local.yml
```

### v15.0 - May 10, 2014

* Update nav for new DPLA WordPress information architecture

### v14.0.2 - April 17, 2014

* Add OGP/Twitter Card meta tags (fixes [#7268](https://issues.dp.la/issues/7268))
* Update Rails to 3.2.17

### v13.1 - April 10, 2014

* Add link to Tumblr

### v13.0 - April 4, 2014

* Change link to Benjamin Sewell Blake ("jumping boy") image

### v12.2 - March 5, 2014

* Change default sort order for apps

### v12.1 - March 3, 2014

* Add Projects to nav

### v12.0 - Feb 21, 2014

* Update link to Facebook

### v11.0.10 - Feb 5, 2014

* Update favicons

### v11.0.9 - Dec 12, 2013

* Re-enable subject facets

### v11.0.8 - Dec 2, 2013

* Update secondary navigation (#6518, #6444, #6376)
* Increase number of apps per page from 6 to 12 (#6415)
* Change "Owning Institution" label to "Contributing Institution" (#6382)

### v11.0.7 - Nov 22, 2013

* Change bookshelf item queries to explicitly request JSON versions of items
* Updated documentation and git configuration to simplify setup process
* Enable retrieving JSON data for an item by appending ".json" to the URL

### v11.0.5 - Nov 12, 2013

* Remove Google Analytics key from source control
* Disable subject facets on front end

### v11.0.4 - October 28, 2013

* Remove DPLAFest slide from the home page

### v11.0.3 - October 22, 2013

* Fix bug in Bookshelf when multiple filters in the same facet selected
* Don't display broken images in Bookshelf related items

### v11.0.2 - October 21, 2013

* Fixed more bugs related to facet resizing on Bookshelf page
* Tweaked styling of Donate button
* Added "Community Reps" menu item
* Changed language describing book dimensions in Bookshelf

### v11.0.1 - October 16, 2013

* Fix bugs related to facet resizing on Bookshelf page

### v11.0 - October 15, 2013

* Add Bookshelf

### v10.6.2 - October 15, 2013

* Update "Donate" button styling and relocated "Teaching Tools" in the secondary nav

### v10.6.1 - October 9, 2013

* 5653 - Add two items to the secondary nav (Donate and Teaching Tools)
* 5950 - Change "Provider" label on item detail page to "Partner"
* 5410 - Location facet list does not have "more" link if no countries
* 5401 - Front-end app throws a generic Rails HTTP 500 when search is down or times out

### v10.5.4.5 - September 27, 2013

* Tweak grid configuration (use grid method to most detailed zoom level)

### v10.5.4.3 - September 12, 2013

* Enable sorting by date

### v10.5.4.2 - September 11, 2013

* Tweak grid configuration (now 3x5)
* Fix state-level display of Iowa and Arkansas data on map

### v10.5.4.1 - September 5, 2013

* Grid-based map marker loading

### v10.5.3 - September 4, 2013

* Add Jobs menu item

### v10.5.2 - August 20, 2013

* Remove state-level markers from detailed maps

### v10.5.1 - July 30, 2013

* Add new DPLAFest home page image

### v10.4 - July 23, 2013

* Add DPLAFest menu link ([5323](https://cyber.law.harvard.edu/projectmanagement/issues/5323))

### v10.3 - July 19, 2013

* Alphabetical sorting by title in the search results page (based on the first title field in each record)