# TL;DR (for advanced developers)

Since this library should also make using dialogs accessible for developers who are still more at a beginner level, the explanations can be quite lengthy at times. If you already know how to develop plugins, this page might be right for you.

## Installing the plugin
1. If you use npm in your plugin, use `npm install xd-dialog-helper`
2. Else, copy the dialog-helper.js file into your project

## Getting a reference to the library
```javascript
const DialogHelper = require('xd-dialog-helper'); // or './lib/dialog-helper' if you're not using npm and webpack or similar
```

## Using the library
There's one main method: `DialogHelper.showDialog(...): Promise<Object>`.

There are 4 parameters:
1. `id: string` – A string identifying this individual dialog (must be unique for one kind of dialog in a plugin)
2. `title: string` – The title that gets shown as `<h1>` on the top of the dialog
3. `contents: Array<Object>` – An array containing the content elements of the modal (see below)
4. `options: Object` – An object to pass further configuration details for the dialog. For a detailed reference on all the available options, take a look at [Dialog Configuration](https://github.com/pklaschka/xd-dialog-helper/wiki/Dialog-Configuration)

## Content Elements
Content elements get specified in the `contents` parameter of `showDialog(...)`. These are objects that represent content elements (text inputs, texts, sliders, checkboxes etc.) which get shown in the dialog in the vertical order they're represented in in the array.

A content element looks something like this:
```javascript
{
    type: DialogHelper.HR, // <hr>
    id: 'myHR',
    [...] // additional parameters depending on the type (e.g., a label or similar)
}
```

**It is important** to note that every (!) element needs an `id: string` that's unique for that dialog (to later retrieve values from input fields etc.).

All element types are represented by static constants defined in the `DialogHelper` class. Below, those constants are listed. Please refer to the individual element type's page (see the sidebar) to get more details about an element (such as its parameters etc.).

* `DialogHelper.HEADER` for headlines (dividing your dialog into sections) 
* `DialogHelper.TEXT` for plain text 
* `DialogHelper.HR` for a horizontal rule (`<hr>`) 
* `DialogHelper.TEXT_INPUT` for a text field (allowing users to input text) 
* `DialogHelper.TEXT_INPUT` for a text field (allowing users to input text) 
* `DialogHelper.TEXTAREA` for a text area (allowing users to input multiline text) 
* `DialogHelper.SELECT` for a dropdown/select box (allowing users to choose one of multiple options) 
* `DialogHelper.SLIDER` for a slider (allowing users to input numerical values in a specified range) 
* `DialogHelper.CHECKBOX` for a checkbox

## Dealing with the results

The library makes dealing with the results of a dialog extremely simple. The Promise returned by `showDialog(...)` rejects, when the dialog gets canceled (by the user hitting ESC or pressing the 'Cancel' button) and resolves with an object containing the forms data (i.e. the values of all 'interactive' elements) in a key-value-pair form with the key being the `id` of the content element, which means that

```
DialogHelper.showDialog('myId', 'Hello World', [
    {
        type: DialogHelper.TEXT_INPUT,
        id: 'myInput',
        label: 'Enter something:'
    }
]).then(results => {
    console.log(results['myInput']);
});
```

would print the value entered into the text field to the console.

It should be noted that elements except checkboxes contain their 'real' values (i.e. `element.value`), but checkboxes actually produce a boolean representing if they are checked (`results('someCheckbox') == thatCheckbox.checked`).