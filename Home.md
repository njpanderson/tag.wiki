## How tag works

The basic concept of tag is simple: A [Template](https://github.com/njpanderson/tag/wiki/Templates) area contains incomplete code which can be completed by dragging items ([Droplets](https://github.com/njpanderson/tag/wiki/Droplets)) within the Pallet onto [Drop Zones](https://github.com/njpanderson/tag/wiki/Drop-Zones). Once a user is happy they've placed enough Droplets, they can then update the View.

The View then receives the template re-compiled with all the currently placed Droplets included, and places it into the container you define. The event [`tag:update`](https://github.com/njpanderson/tag/wiki/Events) then runs on the container which allows you to invoke code which might need to act upon the newly replaced code.

## Recommended setup

Before you begin, please note that the below guide is the recommended setup guidance in order to get you started with using tag. If you wish to set things up in a different way, just consider the following:

 - tag `App` must be instantiated from `require('njp-tag').default` on the main page of your app.
 - View `View` must be instantiated from `require('njp-tag/view').default` on the view page of your app, which is referenced by the settings passed to the `App` constructor, and is set to `view.html` by default.

You can also import the tag/view files with ES2015 imports:

```
import App from 'njp-tag';
import View from 'njp-tag/view';
```

An example for the bare minimum required for tag to work is as follows:

```
├── ./
├── index.html [1]
├── view.html [2]
│   ├── js/
│   │   ├── main.js [3]
│   │   ├── view.js [4]
│   ├── css/ [5]
│   ├── templates/
│   │   ├── default.html [6]
│   │   ├── palette.json [7]
```

1. Main page for displaying tag's interface.
2. View page for displaying tag's view frame.
3. Your bootstrapping script for the main class.
4. Vour bootstrapping script for the view frame class.
5. Any css you wish to use for the view frame.
6. The view template.
7. Your Droplet palette, in JSON format.

With the exception of the `html` files and `palette.json`, these are compiled files, usually from somewhere like `src/` in your project's root.

The following is required at bare minimum within the `main.js` source file:

```
// require the App class
const App = require('njp-tag');

// instantiate
var app = new App();

app.load(
	// the view template, with drop zones
	'templates/default.html',
	// the palette, containing droplets
	'templates/palette.json'
).catch((error) => {
	// show errors caught during the promise process
	console.error(error);
});
```

The following is required within the `view.js` source file:

```
// require the View class
const View = require('njp-tag/src/View');

// instantiate view...
new View({
	// ... defining a container div
	container: document.querySelector('.view')
});
```

Everything else is pretty much optional. You don't *need* to define View frame CSS or any extra CSS on top of tag itself, but obviously you'll want to make things look a bit nicer so it's recommended.

## API Docs

If you want to read the API docs, they're a work in progress but can be found here: [neilinscotland.net/files/docs/njp-tag/](http://neilinscotland.net/files/docs/njp-tag/).