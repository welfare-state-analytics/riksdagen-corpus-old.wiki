TODO: Rewrite to match new curation process

All curation and edits to segmentation are done directly in the parla-clarin files in the data folder.

# Manual curation

It is possible to make manual corrections directly on the project's github page.

GIF 1: Select a file and start editing

GIF 2: Commit the edits to a new branch and create a pull request

In addition to that, it is possible to clone the repository, make and commit the changes and pust & create a pull request.

# Automatic curation

Rule number one: do not overwrite manual corrections. Each element has a hash in its @n attribute. A new hash can be calculated with a function in the python module. If this new hash does not match the content, it has been changed in the meantime – manually.

For this reason, an automatic workflow should be done in the following manner:

1. Check whether the element is by comparing the old and the new hash
2. If the element has not been manually edited, apply the potential changes
3. If the element has not been manually edited, recalculate the hash and set @n to it

When you are done with the editing, submit a pull request to the main branch.