# Configuration options for the dialog

When using `DialogHelper.openDialog(...)`, you can pass a configuration object (called `options`) to configure a lot about the dialog (may that be appearence, behaviour or even more complex custom things).

You can pass such an object like this:

```javascript
DialogHelper.showDialog('dialogID', 'My dialog', [
    // contents
], {
    width: 480, // make the dialog 480px wide
    okButtonText: 'Insert' // Change button text from 'Ok' to 'Insert'
    // configuration < that's what this section is about ;-)
});
```

There are many different parameters that can get set here, so below, you'll find a list explaining all of them.

## How to read the reference
It is important to note that all parameters are completely optional. Therefore, this won't be explicitly mentioned below.

We will also use the following syntax to explain a parameter:
```
[name]: [type(s)] = [default value, if one exists]
```

If multiple types are allowed for one data type, they will be combined with a `|` symbol (e.g. `string | number`).

Some parameters can also be callback functions. To specify these, a syntax like `([parameter1]: [parameter1 type], [...])=>[return type]` will get used. This means that the type is a function getting the parameters `[parameter1]` of the type `[parameter 1 type]` etc. and expects a returned value of the type `[retrun type]`. 

## Configuration option reference
#### `okButtonText: string = 'Ok'`
With the `okButtonText` (which must be a string) sets the text of the blue CTA-Button in the footer of the dialog. If none is specified, 'Ok' will get used, but it is recommended (or maybe even required) for plugins to use clear text for submission to the Discover Plugins panel (see https://adobexdplatform.com/plugin-docs/reference/ui/elements/buttons.html#use-clear-text), so you should probably replace that text to something clearer.

#### `cancelButtonText: string = 'Cancel'`
With the `cancelButtonText` (which must be a string) sets the text of the gray cancel button in the footer. By default (i.e. if no other value is specified), the button will say 'Cancel'.

#### `css: string = ''`
Custom CSS styles that get applied to the dialog. If you specify them, they will be injected into a style node which is a direct child of the dialog.

#### `width: number = 360`
The width of the dialog in px. If none is specified, the dialog will be 360px wide.

#### `onBeforeShow: (dialogElement: HTMLDialogElement, elements: Object) => void`
A callback that gets triggered just before the dialog gets shown (when its contents were already created). Here, you can inject some custom behaviour if you want to.

The `dialogElement` parameter contains the `HTMLDialogElement` of the dialog, which serves as the root to your dialog (containing a `<form>` element and a `style` element as its direct children).

The `elements` parameter contains references to all the elements created for your content elements (including the wrapper of everything that belongs to the input as well as – if available – the input element itself. This is done in a key-value-pair way where the `id` specified for the content element serves as key.

For example, if you had one `DialogHelper.TEXT` element with an `id` of `'myText'` and a `DialogHelper.TEXT_INPUT` element with an `id` of `'myInput'`, the passed object would look something like this:

```javascript
{
    'myText':  { 'wrapper': { /* The wrapper element (i.e. the <p> element) */ } },
    'myInput': { 
        'wrapper': { /* The wrapper including the <input> element as well as all the labels etc. (i.e. a <div>) */ },
        'input':   { /* The actual <input> element, has a value etc. */ }
    }
}
```

So that `elements['myInput'].input` would give you a reference to the text input element (allowing you to further manipulate it in any way you see fit).

#### `onValidate: (values: Object) => boolean`
Gets called whenever the values of the input elements of the dialog change. The return value determines if the current values are valid. This determines if the dialog can be closed by either calling `close()` from `onBeforeShow()` or pressing the ok button (which is disabled if the values are deemed invalid).

The `values` parameter contains all the values in a key-value form (they are exactly the same as the values with which the dialog [would resolve](https://github.com/pklaschka/xd-dialog-helper/wiki/DialogHelper.showDialog()#results-of-the-dialog) upon closing or accepting the dialog).