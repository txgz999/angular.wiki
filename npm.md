### How to run locally installed npm package in the command line?

* https://css-tricks.com/why-npm-scripts/
* https://stackoverflow.com/questions/36131606/run-node-package-from-commandline
* https://stackoverflow.com/questions/9679932/how-to-use-package-installed-locally-in-node-modules

```cmd
npm install node-sass
node node_modules/node_sass --output-style compressed -o dist/css src/scss
npx node_sass --output-style compressed -o dist/css src/scss
```
or we can put in the following in the scripts section in package.json,
```json
"scss": "node-sass --output-style compressed -o dist/css src/scss"
```
then we can run in command line:
```cmd
npm run scss
```