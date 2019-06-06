The applications are built and deployed using from Travis for every tag build.

## Run a tag build

* `yarn install`: Ensures Lerna is installed and up-to-date
* `yarn lerna version`: Lets you select the new version and updates projects. This automatically pushes commits and tags.