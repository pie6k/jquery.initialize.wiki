###  To build:

```
uglifyjs jquery.initialize.js > jquery.initialize.min.js
```

### To publish a new version:

Update version numbers in `package.json`, `bower.json`, `README.md`, etc.

Then:

```
git push
git tag <version>
git push --tags
npm publish
```