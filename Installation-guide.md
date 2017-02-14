# React-handsontable installation guide
1. [Basic installation](#basic-installation)
2. [With Handsontable Community Edition](#handsontable-community-edition)
    * [Embedding scripts directly into HTML](#hot-ce-html)
    * [Using Webpack and Babel](#hot-ce-webpack)
3. [With Handsontable Pro](#handsontable-pro)

<br>

## Basic installation
To install the component, use our npm package:
```
npm install react-handsontable
```

If you don't want to use `npm`, you can always clone the [react-handsontable repo on Github](https://github.com/handsontable/react-handsontable) and then build it by calling:
```
npm run build
```

Regardless, the files you need are located in the `/dist/` directory:
* `react-handsontable.js`
* `react-handsontable.min.js`

<br>

## Handsontable Community Edition
Using `react-handsontable` with [Handsontable Community Edition](https://github.com/handsontable/handsontable) is pretty straightforward. I'll quickly go through two ways of implementing it:

* [Embedding scripts directly into HTML](#hot-ce-html)
* [Using Webpack and Babel](#hot-ce-webpack)

<a name="hot-ce-html"></a>
### Embedding scripts directly into HTML 
In this example we're going to use `babel-standalone` along with `react` and `handsontable` javascript files included directly into a HTML file. It's not the best scenario (you'll probably better off with [bundling it with webpack](#hot-ce-webpack)), but it's a good way to quickly learn what's what.

Firstly, let's setup a simple HTML page:
```html
<html>
<head>
  <meta charset="utf-8">
  <title>React-handsontable demo</title>
</head>
<body>
  <div id="container" />
</body>
</html>
```

Then, include all the needed `.js` and `.css` files:
```html
<head>
  <script src="https://unpkg.com/babel-standalone@6/babel.min.js" type="text/javascript"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/react/15.3.1/react.js" type="text/javascript"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/react/15.3.1/react-dom.js" type="text/javascript"></script>
  <script src="https://unpkg.com/handsontable@0.30.1/dist/handsontable.full.min.js" type="text/javascript"></script>
  <script src="https://unpkg.com/react-handsontable@0.2.0/dist/react-handsontable.min.js" type="text/javascript"></script>
  <link rel="stylesheet" href="https://unpkg.com/handsontable@0.30.1/dist/handsontable.full.min.css">
</head>
```

Next step would be to create a simple `jsx` script containing a parent component for `react-handsontable` and placing it into our `#container` element:
<a name="jsx-example"></a>
```html
<script type="text/jsx">
  class HandsontableParent extends React.Component {
    render () {
      return <div>
        <HotTable 
          data={[['some', 'test'], ['handsontable', 'data']]} 
          contextMenu={true} 
          colHeaders={true} 
        />
      </div>;
    }
  }

  ReactDOM.render(<HandsontableParent/>, document.getElementById('container'));
</script>
```

Refresh the page, and you should see a fully working table within React.

<a name="hot-ce-webpack"></a>
### Using Webpack and Babel
First thing you'll need to do is to configure Webpack to work with React. There are plenty of great tutorials around, [you can use this one, for example](https://www.codementor.io/tamizhvendan/beginner-guide-setup-reactjs-environment-npm-babel-6-webpack-du107r9zr).

When you're done doing that, open your app's `.jsx` file where you want to use the component and import `Handsontable`, all of its dependencies and `react-handsontable` along with `react` and `react-dom`:

```js
import React from 'react';
import ReactDOM from 'react-dom';
import moment from 'moment';
import numbro from 'numbro';
import pikaday from 'pikaday';
import Zeroclipboard from 'zeroclipboard';
import Handsontable from 'handsontable';
import HotTable from 'react-handsontable';
import 'handsontable/dist/handsontable.full.css';
```

They should all be available after installing `react-handsontable` through npm.

The parent component can look identical to [the one from the example above](#jsx-example).

Now, in `webpack.config.js`, we'll need expose all of the Handsontable's dependencies to the global context:

```js
module : {
    loaders : [
      {
        test: (/\.css$/), loader: "style-loader!css-loader"
      },
      {
        test: require.resolve('numbro'),
        loader: 'expose-loader?numbro'
      },
      {
        test: require.resolve('moment'),
        loader: 'expose-loader?moment'
      },
      {
        test: require.resolve('pikaday'),
        loader: 'expose-loader?Pikaday'
      },
      {
        test: require.resolve('zeroclipboard'),
        loader: 'expose-loader?ZeroClipboard'
      }
    ]
  }
```

Of course, you'll need to have the `expose-loader` installed. Note, that we're also adding a css loader to handle importing the `.css` file from `.jsx`.

When you're done with that, build a package with `webpack -d`, include the resulting bundle in your HTML page, and everything should be ready.

<br>

## Handsontable Pro
To make `react-handsontable` work with Handsontable Pro, recreate all the steps from the [Community Edition tutorial above](#handsontable-community-edition), along with these changes:

* Handsontable Pro, when used with Webpack, needs to have one additional dependency added:
```js
import {Parser} from 'hot-formula-parser';
```
The `hot-formula-parser` needs to be exposed as well as the other dependencies. So extend your `webpack.config.js` configuration with:
```js
module : {
    loaders : [
      // ... all the loaders from HOT CE tutorial ...
      {
        test: require.resolve('hot-formula-parser/dist/formula-parser.js'),
        loader: 'expose-loader?formulaParser'
      }
    ]
  }
```
* The `react-handsontable` component expects Handsontable to be available as a `handsontable` package, which causes a problem, because the Pro version installs itself as `handsontable-pro`. To fix this problem, add this section to `webpack.config.js`:
```js
module.exports = {
  // ...
  resolve: {
    alias: {
      handsontable: path.resolve(__dirname, 'node_modules/handsontable-pro')
    }
  },
  // ...
}
```
where `'node_modules/handsontable-pro'` is the path to the location of `handsontable-pro`. If it's installed to a different directory than *node_modules*, please change it.

<br> If you plan to only use it in the plain HTML way, no changes need to be made.
