# google docs
* We record meetings in google docs as “yyyy-mm-dd person project” 
* If there are todo items from the meetings, those are logged in github, not here

# slack
* We use slack to keep each other posted about things
* Slack is not a system of record. Because we are using the free version, we do not have full archiving capability. Anything important that we will want to reference in the future should go in github.

# lyx
* We write papers in Lyx

# disclosures from Chase
* Files go in `analysis/input/disclose/<date>/` in `master` branch
  * for `tex` tables and individual `pdf` plots, make a second copy of these files in the the `analysis/input/disclose/latest/` folder. (do not put Excel workbooks, PDF chartbooks and HTML renderings of tables into this folder.)

# lab storage
* Github
  * Code
  * Statistical output
  * Data
    * For files above 200mb but below 2GB, use git lfs and add a note in the readme listing the large files.
    * For files above 2GB or which have security requirements, we will use alternative university-maintained storage. Git lfs [quick start](https://git-lfs.github.com/), [comprehensive tutorial](https://github.com/git-lfs/git-lfs/wiki/Tutorial), and [github recs on collaboration with git lfs](https://help.github.com/articles/collaboration-with-git-large-file-storage/)
    * In your script, use a name like `outside_data_path` to describe the file path for the data in order to clarify that you are using data not included in the repo.
* Google Drive
  * Google docs (e.g. notes and meetings) 
  * Prior literature
  * Correspondence
  * Anything not explicitly allocated to github

