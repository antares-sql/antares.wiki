## The Developer's Way

1) [Fork](https://docs.github.com/en/github/getting-started-with-github/fork-a-repo) this repo and clone the forked copy on your machine. 
2) Open `antares` folder with your editor of choice.
3) Go to `antares/src/renderer/i18n/`.
4) Create a copy of `en-US.js` and rename with your locale shortcode (eg. it-IT).
5) Translate all strings contained in this new file. Make sure to not delete `{variables}` or `|`.
6) In the same folder, edit `index.js` and add a key: value pair as `'short-code': require('./loocale-file')`, like follow:
```js
messages: {
   'en-US': require('./en-US'),// <- do not forget comma on the line above your new locale
   'it-IT': require('./it-IT')
}
```
7) In the same folder, edit `supported-locales.js` to add a key: value pair with `'short-code': 'Language Name'` ('Language Name' in original language) as follow:
```js
export default {
   'en-US': 'English',// <- do not forget comma on the line above your new locale
   'it-IT': 'Italiano'
};
```
8) Save and run `npm i` & `npm run dev` in `antares` folder.
9) In Antares app just opened go to setting, select your brand new translation and test that everything works.
10) Commit and make a [pull request](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request) on this repo!

## The Fast Way

1) Download [this file](https://raw.githubusercontent.com/EStarium/antares/master/src/renderer/i18n/en-US.js).
5) Translate all strings contained in this file. Make sure to not delete `{variables}` or `|`.
3) Rename it with your locale shortcode (eg. fr-FR).
4) Open a [new issue](https://github.com/EStarium/antares/issues) with title "New Translation: {Locale name in original language}".
5) Drag the file in the issue, write your name and the link to your Github profile (if you want), i'll add in README.md.
6) Submit.