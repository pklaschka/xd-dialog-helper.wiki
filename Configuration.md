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
With the `okButtonText` (which must be a string) sets the text on the blue CTA-Button in the footer of the dialog. If none is specified, 'Ok' will get used, but it is recommended (or maybe even required) for plugins to use clear text for submission to the Discover Plugins panel (see https://adobexdplatform.com/plugin-docs/reference/ui/elements/buttons.html#use-clear-text), so you should probably replace that text to something clearer.

#### `cancelButtonText: string = 'Cancel'`
