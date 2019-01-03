[TOC]

Now that we've successfully integrated the library in our plugin, we can get to the "good stuff": Presenting a dialog (this – after all – is what this library is about).

We assume that you've already established a reference to the helper with the name `DialogHelper` by something like
```javascript
const DialogHelper = require('xd-dialog-helper');
```
If you haven't, please refer to the ["integration" section](https://github.com/pklaschka/xd-dialog-helper/wiki/Integrating-the-library#using-the-library) of the Wiki.

## `async DialogHelper.showDialog(id,title,contents,options)`
The library basically consists of one main (asynchronous) method: `DialogHelper.showDialog(id: string, title: string, contents: Array<contentElement>, options: Object): Promise<Object>`.

Because there are many different options, some of them are described on other pages of this Wiki (e.g., [Dialog Configuration](https://github.com/pklaschka/xd-dialog-helper/wiki/Dialog-Configuration) for the a detailed descriptions of all the possible parameters of the `options` configuration object).

*While this may look quite complicated now, you'll see that it is actually a lot easier than you might imagine right now and the complex stuff is only there if you need it.*

Before we get into any more technical details, let's just take a look at how we could create a very simple, but working dialog with this function.

To get the dialog working, your code could look something like this:

```javascript
async function myDialogFunction(selection) {
    DialogHelper.showDialog('sampleDialog', 'Hello World!', [], {});
}
```

With this, you could already open a dialog that looks something like this:

![screenshot of the dialog](img/dialog-1.png)

While that might look a bit intimidating at first, I can guarantee you that it will make sense after having read this page.

### Let's now take a look at this step by step.

First, we pass the function an `id` (here `'sampleDialog'`). This is actually more of a technical detail, but it is important that all your dialogs have unique and identifying IDs to work properly (especially when you open multiple different dialogs in your plugin). You'll find more details on the ID in the [Technical Details section](#technical-details).

Next, pass the dialog a title. This – in our case – is `'Hello World'` and actually gets shown to the user on the top of the dialog.

After that, there's only an empty array and and empty object left, since we don't want any additional content elements like texts, input etc. to be displayed (therefore the empty array) and also don't need to specify any additional options (therefore the empty object).

If you now let that plugin run, you'll see the dialog from the image above and with that, you've already created your first "Hello World" dialog with this library.

### Content elements
Content elements (the things in the array which we left empty for our first example) are pretty much the heart of the library. They represent the building blocks for the main content of any dialog (may that be text, interactive elements like sliders or something else).

At a basic level, content elements (in the `contents` array) get represented as objects that all have a `type`, an `id` (to later refer to them) and – depending on the type – maybe some other properties like a `label` of a slider or similar.

To identify the type of an element, there are constants defined in the `DialogHelper` class (you can find more details to specific elements like their properties etc. on their individual pages which you can find on the sidebar on the right):

* `DialogHelper.HEADER` for headlines (dividing your dialog into sections) 
* `DialogHelper.TEXT` for plain text 
* `DialogHelper.HR` for a horizontal rule (`<hr>`) 
* `DialogHelper.TEXT_INPUT` for a text field (allowing users to input text) 
* `DialogHelper.TEXT_INPUT` for a text field (allowing users to input text) 
* `DialogHelper.TEXTAREA` for a text area (allowing users to input multiline text) 
* `DialogHelper.SELECT` for a dropdown/select box (allowing users to choose one of multiple options) 
* `DialogHelper.SLIDER` for a slider (allowing users to input numerical values in a specified range) 
* `DialogHelper.CHECKBOX` for a checkbox

The simplest content element is a horizontal rule (`<hr>` in HTML), which only needs the two basic properties mentioned above. Therefore, to create a horizontal rule under the title, we'd need to modify the code of our `'sampleDialog'` to look like this:

```javascript
[...]
DialogHelper.showDialog('sampleDialog', 'Hello World!', [
    {
        type: DialogHelper.HR,
        id: 'myHR'
    }
], {});
[...]
```

As you can see, the only thing we've changed was inserting an object representing our element in the `contents` array. It works the same way for any other content element as well (although they might need some more specified attributes like `label` – please refer to the individual element's section for more details on that).

To make things even simpler, you can just add as many elements as you'd like and they'll just get shown in your dialog from top to bottom.

To now create a dialog that could actually do something useful, we'll add another element: a text field (let's stick with our Hello World example and assume our plugin asks for a user's name to greet him inthe console). This will also (very conveniently :wink:) get to the next section after that, which is dealing with the results of a dialog...

To add another content element to the array. This time, the type will be `DialogHelper.TEXT_INPUT` and we'll need to also include a `label` property for this element since this is required for a text field.

By adding it below (meaning it will also get displayed below) our horizontal rule, we'll get some code that looks something like this:

```javascript
[...]
DialogHelper.showDialog('sampleDialog', 'Hello World!', [
    {
        type: DialogHelper.HR,
        id: 'myHR'
    },
    {
        type: DialogHelper.TEXT_INPUT,
        id: 'userName',
        label: 'Your Name:'
    }
], {});
[...]
```

For further details on the text field, please refer to the [Text field page](https://github.com/pklaschka/xd-dialog-helper/wiki/Element-type-–-Text-field) of the Wiki.

For now, let's just say a text field additionally requires the `label` attribute which determines the text in the label above the text field as well as the placeholder text of the text field itself. Please remember that we've given our input an `id` of `'userName'` – we'll use that in the next section.

When we now run the plugin, our dialog looks something like this:

TODO: [image of dialog in stage 2]

### Results of the dialog

Now that we've created a dialog that asks the user for his name, the last step to making our dialog useful requires us to read the results. This – thanks to the library – is one of the easiest aspects of the process.

Before you continue reading, I'd like to mention that you'll require a basic understanding of Promises in JavaScript. If you don't know about Promises yet, there are many helpful reosurces for you. Please take a look at one of them and then come back here.

Some great resources regarding Promises in JavaScript (external links from other creators):
1. https://adobexdplatform.com/plugin-docs/reference/javascript/sync-async.html
2. https://www.youtube.com/watch?v=2d7s3spWAzo
3. https://developers.google.com/web/fundamentals/primers/promises
4. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise

As mentioned before, the `DialogHelper.showDialog(...)` method returns a Promise.

If a user cancels the dialog (either by pressing `ESC` on their keyboard or by hitting the 'Cancel' button), the Promise rejects. Therefore, you can assume that either the user cancelled the dialog or something went totally wrong (and your code is to blame :wink:) when the returned Promise rejects.

When the user clicks the 'Ok' button, however, the Promises resolves with an Object that contains all the user's input in a key-value-pair form where the key is equivalent to the id of the corresponding input.

This means that this code

```javascript
DialogHelper.showDialog('sampleDialog', 'Hello World!', [
    {
        type: DialogHelper.HR,
        id: 'myHR'
    },
    {
        type: DialogHelper.TEXT_INPUT,
        id: 'userName',
        label: 'Your Name:'
    }
], {}).then((results) => {
    console.log('Hello ' + results['userName'] + '!');
}, (reason) => {
    // Dialog got rejected
    console.log('The dialog got rejected');
});
```

will
1. log `'The dialog got rejected'` to the console if the dialog gets closed
2. log `'Hello [value of userName text field]!` when the user presses the Ok button.

Please note, that – except for checkboxes – all types will have their real value (determined with `element.value`) listed in this results object. However, checkboxes will have the value `true` if they were checked and `false` if they were not.

### Technical details

Now that you've created your first dialog, here are the technical details for the parameters:

#### `id: string`
A unique identifier for the dialog (unique in the scope of the plugin). This gets used as an `id` for the dialog element (`<dialog id="[id]">[...]</dialog>`) and besides things in the background making it necessary for it to be unique also gets used to identify the dialog when applying style sheets.

This will also be important later when there are options like having previous values as initial values etc.

#### `title: string`
The title of the modal. This gets displayed as `<h1>` at the top of any modal and serves as the modal's title. Since this string gets "inserted" with `innerHTML`, it is also possible to inject HTML (`<strong>` etc.) here.

#### `contents: Array<Object>`
An array representing all the content elements of the dialog. They will get displayed from top to bottom in the order they're listed in the array. For more information regarding a specific content type (required and optional properties etc.), please refer to the individual type's section:
  - [Heading](https://github.com/pklaschka/xd-dialog-helper/wiki/Element-type-–-Heading)
  - [Text](https://github.com/pklaschka/xd-dialog-helper/wiki/Element-type-–-Text)
  - [Rule `<hr>`](https://github.com/pklaschka/xd-dialog-helper/wiki/Element-type-–-Rule)
  - [Text field](https://github.com/pklaschka/xd-dialog-helper/wiki/Element-type-–-Text-field)
  - [Textarea](https://github.com/pklaschka/xd-dialog-helper/wiki/Element-type-–-Textarea)
  - [Checkbox](https://github.com/pklaschka/xd-dialog-helper/wiki/Element-type-–-Checkbox)
  - [Dropdown/Select](https://github.com/pklaschka/xd-dialog-helper/wiki/Element-type-–-Dropdown-Select)
  - [Slider](https://github.com/pklaschka/xd-dialog-helper/wiki/Element-type-–-Slider)

#### `options: Object`
Since the `options` object has quite a lot of options with which you can configure your dialogs to fit your needs, this gets covered on an own page. Therefore, please refer to [Dialog configuration](https://github.com/pklaschka/xd-dialog-helper/wiki/Dialog-Configuration) for that.