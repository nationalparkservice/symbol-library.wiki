This is a rough overview for creating new releases to the symbol library, and updating dependencies that reference the symbol library, specifically [NPMap.js](https://github.com/nationalparkservice/npmap.js) and [NPMap Builder.](https://github.com/nationalparkservice/npmap-builder)

* Create an issue for each bug fix, symbol addition, symbol removal, or other modification. 
* Tie issue to a milestone, named for the release it will be a part of.
  * Reminder: 
    * Bug fix releases add a number to the last digit (0.0.**x**)
    * New symbol releases: middle digit (0.**x**.0)
    * Major change releases: first digit (**x**.0.0) (Symbols removed, sprite scheme changed, among others)
* (If applicable) Finalize artwork in .svg format
  * Standalone versions: 3 sizes (16px, 24px, and 32px) for each of the three colors (black, white, and slate)
  * Builder versions: 3 sizes (12px, 18px, and 24px) for both colors (black and white)

* Update repository
  * Pull down current repository
  * Create a new branch
  * Add artwork to directories
  * Update package.json with new version number
  * Update the npmap-symbol-library.json files in both the www/standalone and www/builder directories. Each symbol, grouped by color, need to be represented in these files to be rendered properly.
  * Run render.sh in the command line
  * Add, commit, and push changes to the branch
  * Merge the branch into gh-pages
  * Create a new release with the appropriate tag

(below is a work in progress)
* update npmap.js to tie to new symbol library release
* update NPMap Builder