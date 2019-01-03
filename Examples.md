# Examples
Some examples of how certain UIs can be achieved (and used).

## Hello xd-dialog-helper
#### Screenshot
TODO: [screenshot]
#### Description
A simple "Hello World" example demonstrating the plugin (explained on the [showDialog(...) page](https://github.com/pklaschka/xd-dialog-helper/wiki/DialogHelper.showDialog())) that asks a user for his/her name and then outputs `'Hello [name]!'` to the console.
#### Code
```javascript
const DialogHelper = require('xd-dialog-helper');

function myFunction(selection) {
    DialogHelper.showDialog('hello-xd-dialog-helper', 'Hello xd-dialog-helper!', [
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
        // Dialog got accepted
        console.log('Hello ' + results['userName'] + '!');
    }, (reason) => {
        // Dialog got rejected
        console.log('The dialog got rejected');
    });
}
```

## Replace text dialog

#### Screenshot

TODO: [screenshot]

#### Description

A dialog to find and replace text. It includes a simple explanation text, text inputs for the searched and replace texts, a checkbox to "ask" whether finding the text is case-sensitive and the Ok- and Cancel-buttons (where the Ok-button is labeled "Replace text").

#### Code

```javascript
const DialogHelper = require('xd-dialog-helper');

function myFunction(selection) {
    DialogHelper.showDialog('replace-text-dialog', 'Replace text', [
        {
            type: DialogHelper.HR,
            id: 'myHR'
        },
        {
            type: DialogHelper.TEXT,
            id: 'explanation',
            label: 'Just enter the text you want to replace and the one you want to replace it with and hit the "Replace text" button below.'
        },
        {
            type: DialogHelper.TEXT_INPUT,
            id: 'match',
            label: 'Find'
        },
        {
            type: DialogHelper.TEXT_INPUT,
            id: 'replace',
            label: 'Replace with'
        },
        {
            type: DialogHelper.CHECKBOX,
            id: 'caseInsensitive',
            label: 'Ignore casing',
            value: false
        }
    ], {
        okButtonText: 'Replace text'
    }).then((results) => {
        // Repalce the text
        results.match // The value of the first text input
        results.replace // The value of the second text input
        results.caseInsensitive // Boolean: Checkbox checked?
    }, (reason) => {
        // Dialog got rejected
        console.log('The dialog got rejected');
    });
}
```


## Asynchronous example

#### Description

An example demonstrating the usage of async/await in order to perform asynchronous code after the dialog and also allow to make edits to the `scenegraph` afterwards.

#### Code

```javascript
const DialogHelper = require('xd-dialog-helper');

async function myFunction(selection) {
    try {
        const result = await DialogHelper.showDialog('replace-text-dialog', 'Replace text', [
            {
                type: DialogHelper.HR,
                id: 'myHR'
            },
            {
                type: DialogHelper.TEXT,
                id: 'explanation',
                label: 'Just enter the text you want to replace and the one you want to replace it with and hit the "Replace text" button below.'
            },
            {   
                type: DialogHelper.TEXT_INPUT,
                id: 'match',
                label: 'Find'
            },
            {
                type: DialogHelper.TEXT_INPUT,
                id: 'replace',
                label: 'Replace with'
            },
            {
                type: DialogHelper.CHECKBOX,
                id: 'caseInsensitive',
                label: 'Ignore casing',
                value: false
            }
        ], {
            okButtonText: 'Replace text'
        });
        
        // now, result is the object containing all the values
        await someExampleAsynchronousFunction(); // wait for 2 seconds
        selection.items[0].text = selection.items[0].text.split(results.match).join(results.replace); // Replace all isntances of results.match with results.replace in the first selected layer
    } catch (e) {
        // The dialog got canceled by the user.
    }
    
}

/**
 * A sample asynchronous function, could also be a network request, some file I/O stuff or anything else
 * Holds the execution of code for two seconds.
 */
function someExampleAsynchronousFunction() {
    return new Promise((resolve) => {
        setTimeout(resolve, 2000);
    })
}
```

