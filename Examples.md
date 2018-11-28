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