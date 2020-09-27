Many UI element components are assigned ids, which may be useful for writing custom css styling.  
  
For an example of a custom tooltip, see `div#Modular_UI { ... }` and `div#Modular_UI:hover::after { ... }` styling in [`style.css`](https://github.com/jinjagit/Modular_UI/blob/master/dist/css/style.css).  

To create a custom action, add a conditional block to the `action(id)` function in [uiActions.js](https://github.com/jinjagit/Modular_UI/blob/master/src/uiActions.js) with the id of the element you wish to use to call the action in the conditional statement. See existing examples in [uiActions.js](https://github.com/jinjagit/Modular_UI/blob/master/src/uiActions.js).  