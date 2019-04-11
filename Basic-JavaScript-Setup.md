This article covers setting up an environment to test basic JavaScript. It does not cover setting up an environment for  JavaScript ES6. For an overview of JavaScript ES6 see [JavaScript ES6 — write less, do more](https://medium.freecodecamp.org/write-less-do-more-with-javascript-es6-5fd4a8e50ee2). Please note there are multiple ways to set up your environment, this is just my preferred method. 

# Download and Install [Visual Studio Code](https://code.visualstudio.com/)

When installing to make development easier you may want to check
* Create a desktop icon 
* Add "Open with Code" action to Windows Explorer file context menu
* Add "Open with Code" action to Windows Explorer directory context menu
* Register Code as an editor for supported file types
* Add to PATH (available after restart)

![VS Code](https://user-images.githubusercontent.com/11257976/55839978-6df58000-5aef-11e9-8634-427d69d1786f.png)

# Configure VS Code
To change configurations such as Auto Save, Font Size, terminal and more go to File > Preferences > Setting or `Ctrl` + `,`.

## Extensions
To view the extensions click on the extension icon on the left-hand side or use the shortcut `Ctrl` + `Shift` + `X`. 

### Recommend extensions
* Live Server - this extension allows us to open up a regular HTML file on our [localhost](https://www.geeksforgeeks.org/computer-network-what-is-local-host/) so that we don't have to open it up from the file system. 
* Bracket Pair Colorizer - this extension makes bracket pairs a certain color making it easier when working with nested statements. 

### Installing Extensions
To install the extensions: 
* Type the name of the extension in the field that says "Search Extensions in Marketplace".
* Left click on install.

# Playing Around with JavaScript in VS Code
* Create a folder and name it whatever you like. 
* Right-click on the file and select "Open with Code"
* Create two files: `index.html` and `app.js`. To create a file you can either left click on File > New File, use the shortcut `Ctrl` + `N`, or left click on the new file icon
![Create a new file in VS Code](https://user-images.githubusercontent.com/11257976/55922532-3ce87e80-5bc7-11e9-95c9-8a6f4bddd43d.png)
* Create the basic HTML structure using Emmet by typing `!` and pressing the `Tab` key. Emmet is installed with VS Code by default and makes development much quicker with shortcuts. To learn more about Emmet visit their website at [https://emmet.io](https://emmet.io). Their cheatsheet can be found [here](https://docs.emmet.io/cheat-sheet/).
* Within the `<body></body>` tags type something. For instance, if you type `h1` + `Tab` you will get the level 1 heading tags. Between those tags, you could type `Hello World`
* Save your file by left clicking on File > Save or using the shortcut `ctrl` + `s`.
* Right-click within the file and select "Open with Live Server". This will open a browser window and display your HTML.
![Open with Live Server](https://user-images.githubusercontent.com/11257976/55923075-8fc33580-5bc9-11e9-9e98-f32c09c3357c.png)
* You can insert JavaScript within the HTML file. For example below the `h1` tags, you could type 
```javascript
<script>
    alert(`Hello`);
</script>
```
* Save the file and you will see in the browser window an alert. 
![JavaScript inline](https://user-images.githubusercontent.com/11257976/55923517-7f13bf00-5bcb-11e9-9d54-d8d7a3a4124b.png)
* It is better to link to an external JavaScript file. To do that, before the `</body>` type
```html
<script src="app.js"></script>
```
* Remove the alert code that you wrote from the HTML file and save 
* In your `app.js` file type `alert("Hello");` and save; you should now see the alert as you did before. 

# Using the Google Chrome Console

The Google Chrome Console is a great tool to test things and debug your code. If you don't already have Google Chrome download [here](https://www.google.com/chrome/?brand=CHBD&gclid=EAIaIQobChMInNjdxu_G4QIVg5-fCh1wTwSEEAAYASAAEgKJGPD_BwE&gclsrc=aw.ds). 

To utilize the Google Chrome Console 
* In the browser window right click and select "Inspect" or press the `F12` key and select the "Console" menu item.
* Within the console you can type some JavaScript. For example, you can type `alert("I am awesome");` and an alert will display. 
![Alert in console](https://user-images.githubusercontent.com/11257976/55924512-c603b380-5bcf-11e9-967f-683199cacd0c.png)
* Another way to use the console is alongside VS Code.
![12 * 15](https://user-images.githubusercontent.com/11257976/55924695-84273d00-5bd0-11e9-81fa-2bde6054a5b8.png) For example say you want to see the result of 12 * 15. 
* To do this, in your app.js file type the below and save.
```javascript
myVar = 12 * 15;
console.log(myVar);
```
# Helpful Resources
* [freeCodeCamp](https://learn.freecodecamp.org) Great introductory course on JavaScript and more
* [codeacademy Introduction To JavaScript](https://www.codecademy.com/learn/introduction-to-javascript)
* [w3schools JavaScript Tutorial](https://www.w3schools.com/js/)
* [MDN web docs JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
* [Using the Console](https://developers.google.com/web/tools/chrome-devtools/console/) More information on using the console with Chrome DevTools
