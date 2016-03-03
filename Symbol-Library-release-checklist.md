This is a rough overview for creating new releases to the symbol library, and updating dependencies that reference the symbol library, specifically [NPMap.js](https://github.com/nationalparkservice/npmap.js) and [NPMap Builder.](https://github.com/nationalparkservice/npmap-builder)

* Create an issue for each bug fix, symbol addition, symbol removal, or other modification. 
* Tie issue to a milestone, named for the release it will be a part of.
  * Reminders: 
    * Bug fix releases add a number to the last digit (0.0.**x**)
    * New symbol releases: middle digit (0.**x**.0)
    * Major change releases: first digit (**x**.0.0) (Symbols removed, sprite scheme changed, among others)
    * Consistently use all three digits in each release (ex., "2.3.0", not "2.3")

* **For new symbols** Prepare artwork in .svg format. See [Symbol Library specifications](https://github.com/nationalparkservice/npmap-symbol-library/wiki/Symbol-Library-specifications) for more information.
    * For each release incorporating new artwork, a review document will need to be sent to HFC for review; verify one is active for your symbol's release 
    * Post new designs as a comment to the symbol's issue for internal (NPMap) feedback
    * Make modifications to artwork based on internal feedback, as necessary
    * Add .svg artwork to builder and standalone directories, and close issue 
    * Once all artwork is uploaded to the repo and their issues are closed, compile a .pdf of release's vector artwork and send it to HFC for review (see [this document](https://github.com/nationalparkservice/npmap-symbol-library/blob/gh-pages/symbol_specification_images/symbol-review-v2-2-0.pdf) for an example)
    * Close the issue for the review document once sent
    * For symbols that need editing based on feedback from HFC, reopen the issue
    * Close remaining issues as artwork is finalized

* Update repository
  * Currently, rendering for mobile pngs happens separately until render.sh is modified. (More details pending.)
  * Update package.json with new version number
  * Update the npmap-symbol-library.json files in both the www/standalone and www/builder directories. Each symbol, grouped by color, needs to be represented in these files to be rendered properly.
  * Run render.sh in the command line
  * Add, commit, and push changes 
  * Create a new release with the appropriate tag
  * Update the readme [Changelog](https://github.com/nationalparkservice/npmap-symbol-library#changelog) with new release; link to issues tied to the milestone. Example for Release 2.1.0: `https://github.com/nationalparkservice/npmap-symbol-library/issues?q=is%3Aclosed+milestone%3A%22Release+2.1.0%22`

Open an issue on the npmap.js repository to update it with the latest symbol library release, and assign it to Nate. He'll do the following:

* In npmap.js, update the symbol dependency in package.json with the latest version number.
* Commit with a message along the following lines: "Bump symbol library to version x.x.x, fixes #xxx". #xxx references the issue created above.
* Release a new version of npmap.js
* In npmap-builder, update var npmapjsVersion = 'x.x.x' in app.js