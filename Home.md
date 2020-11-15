![ui](./img/ui.png)  
  
Modular UI elements, made with JS + CSS + Webpack. Lightweight and easy to use.   
  
Create UI layouts by specifying UI elements, row by row, within a div.  

View the [example webpage](https://jinjagit.github.io/Modular_UI/).  

Each row (an element or, in some cases, a row of elements) is created using a specific function. See this wiki's pages and [`uiLayout.js`](https://github.com/jinjagit/Modular_UI/blob/master/src/uiLayout.js) for example usage of these UI-element-creating functions.  
  
Parameter values are set in the [`uiParams`](https://github.com/jinjagit/Modular_UI/blob/master/src/params.js) map, and 'action arguments' are passed to the [`uiActions.action(id)`](https://github.com/jinjagit/Modular_UI/blob/master/src/uiActions.js) function. Variable names and ids are based on the string provided as the name of each element (where applicable).  

Note that where an element has an argument called `name` you should use `_` for spaces, since this string will be used for the element id and the related variable or action name. The name will also be used for the element text (where applicable), and will be displayed with a space in place of each `_`.  
  
Tested on Chrome, Firefox and Safari.  

Desktop version only - not mobile friendly.  

N.B. Number input fields look funky on Linux version of FireFox = use Chromium.