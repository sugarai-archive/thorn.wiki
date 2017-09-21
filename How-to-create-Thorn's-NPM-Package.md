* [ ] Create a new branch
* [ ] Wipe out `node_modules` folder
* [ ] If there’s no `.npmignore`, then any hidden files not covered on `.gitignore` should be taken out, e.g.: `.idea`
* [ ] Edit `package.json`:
* [ ] Bump version number to the new version, e.g.: `0.1-beta.1`
* [ ] Commit version number changes
* [ ] Run: `git tag 0.1-beta.1`
* [ ] Run: `npm pack` dry run to create the tarball
* [ ] Expand tarball and check:
* [ ] Make sure the `dist` folder is generated. If it's not, we need to make sure it runs gulp build before publishing
If gulp build is run and the `dist` folder is still missing, make sure that the `dist` folder is not in the `.gitignore` file
* [ ] Run: `npm install` on expanded folder to get `node_modules`
* [ ] Finally, make sure tests pass.
* [ ] Run: `npm publish`
* [ ] Run: `git push --tags upstream`
* [ ] While in master branch run: `git merge 0.1-beta.1`
* [ ] Run: `git push upstream`


