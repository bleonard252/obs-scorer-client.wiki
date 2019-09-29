Names for your setting:
* Display name: This is the name that you will see when you are using the Scorer Client. This usually ends in "scene" or "source".
* HTML ID: This is the ID of the setting field, prefixed with `osc--settings--`.
* Setting ID: This is the internal name the setting will be stored in and accessed by using the `getSetting()` and `setSetting()` methods.

Steps to add a new setting:
1. Find "//# Setting Fields" in index.html.
2. At the bottom of the list of fields in the DIV the comment is in, place the following code, filling in your names (there are 2 HTML IDs and the Display Name).
```html
								<div class="mdl-textfield mdl-js-textfield mdl-textfield--floating-label">
									<input class="mdl-textfield__input" type="text" id="osc--settings--HTMLID">
									<label class="mdl-textfield__label" for="osc--settings--HTMLID">DISPLAY NAME</label>
								</div>
```
3. Find "//# Setting Field Scripts" in index.html.
4. At the bottom of the list, before the divider ("// ---"), place the following code, filling in your names (there is one HTML ID and one Setting ID).
```js
		document.querySelector("#osc--settings--HTMLID").value = getSetting("settingId") || "";
```
5. At the bottom of the list ***after the divider*** ("// ---"), place the following code, filling in your names (there is one HTML ID and one Setting ID).
```js
		document.querySelector("#osc--settings--HTMLID").addEventListener("blur",(e) => {setSetting("settingId",e.target.value)});
```
6. Implement the setting using `getSetting("settingId")` (with your Setting ID).