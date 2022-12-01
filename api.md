<details>
  <summary><b>Environment</b></summary><br>

 Environment, like the name suggest, is similar to the concept of closure in ECMAScript. Everytime a Canvas is created from environment, it gets the configuration from environment itself. All the getter setter methods in environment except canvas are also available in Canvas component. For example, if you want different width and height for each canvas, you can set it on canvas itself.

#  

  ### canvas
  Returns an instance which can be used to create a visualization. All canvases created from the same environment will get all the configurations passed in that environment.

  * Syntax

  ```javascript
   canvas()
  ```

  * Usage

  ```javascript
   (async () => {
     const env = await muze(); // Creates an environment
     const canvas = env.canvas(); // Returns an instance of canvas
   })();
  ```

#  

  ### data
  Gets or sets a DataModel instance in the environment

  * Syntax

  When used as a setter,
  ```javascript
   data(data)
  ```

  When used as a getter,
  ```javascript
   data()
  ```

  * Usage

  When used as a setter,
  ```javascript
    (async () => {
     const env = await muze(); // Creates an environment
     env.data(dm)
    })();
  ```

  When used as a getter,
  ```javascript
    const env = await muze(); // Creates an environment
    env.data(dm); // Sets the datamodel instance
    const returnDm = env.data(); // Gets the datamodel instance from the environment
  ```

#  

  ### width
  Gets or sets the width of the chart. If width is not passed, then the width of the mountPoint is used.

  * Syntax

  When used as a setter,
  ```javascript
   width(width)
  ```

  When used as a getter,
  ```javascript
   width()
  ```

  * Usage

  When used as a setter,
  ```javascript
    const env = await muze(); // Creates an environment
    env.width(500); // Sets the width
  ```

  When used as a getter,
  ```javascript
    const env = await muze(); // Creates an environment
    env.width(500); // Sets the width
    const width = env.width(); Gets the width
  ```

#  

  ### height
  Gets or sets the height of the chart. If height is not passed, then the height of the mountPoint is used.

  * Syntax

  When used as a setter,
  ```javascript
   height(height)
  ```

  When used as a getter,
  ```javascript
   height()
  ```

  * Usage

  When used as a setter,
  ```javascript
    const env = await muze(); // Creates an environment
    env.height(500); // Sets the height
  ```

  When used as a getter,
  ```javascript
    const env = await muze(); // Creates an environment
    env.height(500); // Sets the height
    const height = env.height(); Gets the height
  ```

#  

  ### minUnitWidth
  Gets or sets the minimum unit width of the chart. When a faceted visualization is created using muze, it consists of multiple charts which are called visual units. minUnitWidth is the minimum horizontal space each chart is allocated during space allocation.

  * Syntax

  When used as a setter,
  ```javascript
   minUnitWidth(mintUnitWidth)
  ```

  When used as a getter,
  ```javascript
   minUnitWidth()
  ```

  * Usage

  When used as a setter,
  ```javascript
    const env = await muze(); // Creates an environment
    env.minUnitWidth(200); // Sets the minimum unit width
  ```

  When used as a getter,
  ```javascript
    const env = await muze(); // Creates an environment
    env.minUnitWidth(200); // Sets the minimum unit width
    const minWidth = env.minUnitWidth(); // Gets the minimum unit width
  ```

#  

  ### minUnitHeight
  Gets or sets the minimum unit height of the chart. When a faceted visualization is created using muze, it consists of multiple charts which are called visual units. minUnitHeight is the minimum vertical space each chart is allocated during space allocation.

  * Syntax

  When used as a setter,
  ```javascript
   minUnitHeight(minUnitHeight)
  ```

  When used as a getter,
  ```javascript
   minUnitHeight()
  ```

  * Usage

  When used as a setter,
  ```javascript
    const env = await muze(); // Creates an environment
    env.minUnitHeight(200); // Sets the minimum unit height
  ```

  When used as a getter,
  ```javascript
    const env = await muze(); // Creates an environment
    env.minUnitHeight(200); // Sets the minimum unit height
    const minHeight = env.minUnitHeight(); // Gets the minimum unit height
  ```

#  

  ### config
  Gets or sets the configuration of canvases. Each canvas created from the same environment will share the configuration passed to that environment. When configuration is passed, then it is merged with the default configuration and set to canvas.

  * Syntax

  When used as a setter,
  ```javascript
   config(config)
  ```

  When used as a getter,
  ```javascript
   config()
  ```

  * Usage

  When used as a setter,
  ```javascript
    const env = await muze(); // Creates an environment
    const canvas = env.canvas(); // Creates an instance of canvas
    canvas.config({
     showHeaders: true,
     axes: {
      x: {
       show: false
      }
     }
    });
  ```

  When used as a getter,
  ```javascript
    const env = await muze(); // Creates an environment
    const canvas = env.canvas(); // Creates an instance of canvas
    canvas.config({
     showHeaders: true,
     axes: {
      x: {
       show: false
      }
     }
    });
    canvas.config(); // Gets the config
  ```
</details>

<details>
  <summary><b>Canvas</b></summary><br>

Canvas is a logical component which houses a visualization by taking multiple variable in different encoding channel. Canvas manages lifecycle of many other logical component and exposes one consistent interface for creation of chart. Canvas is intialized from environment with settings from environment and singleton dependencies.

To create an instance of canvas,
```javascript
 const env = await muze();
 const canvas = env.canvas();
```

#
  
  ### rows
  Gets or sets an array of fields which will be used to create the left and right facets and axis.

  * Syntax

  When used as a setter,
  ```javascript
   rows(fieldsArr)
  ```

  When used as a getter,
  ```javascript
   rows()
  ```

  * Usage

  When used as a setter,
  ```javascript
    const env = await muze();
    const canvas = env.canvas();
    canvas.rows(['Acceleration']);
  ```

  When used as a getter,
  ```javascript
    const env = await muze();
    const canvas = env.canvas();
    canvas.rows(['Acceleration']);
    canvas.rows();
  ```

#
  
  ### columns
  Gets or sets an array of fields which will be used to create the top and bottom facets and axis.

  * Syntax

  When used as a setter,
  ```javascript
   columns(fieldsArr)
  ```

  When used as a getter,
  ```javascript
   columns()
  ```

  * Usage

  When used as a setter,
  ```javascript
    const env = await muze();
    const canvas = env.canvas();
    canvas.columns(['Horsepower']);
  ```

  When used as a getter,
  ```javascript
    const env = await muze();
    const canvas = env.canvas();
    canvas.columns(['Horsepower']);
    canvas.columns();
  ```

#
  
  ### color
  Gets or sets a field in the canvas which will be used to derive the color of the data plots with respect to the value. Setting color automatically creates a legend in the chart.

  * Syntax

  When used as a setter,
  ```javascript
   color(colorField)
  ```

  When used as a getter,
  ```javascript
   color()
  ```

  When passed an object instead of the name of the color field. You can set additional properties like range, step in this object.
  ```javascript
   color(colorConfig)
  ```

  * Usage

  When used as a setter,
  ```javascript
    const env = await muze();
    const canvas = env.canvas();
    canvas.color('Origin');
  ```

  When used as a getter,
  ```javascript
    const env = await muze();
    const canvas = env.canvas();
    canvas.color('Origin');
    canvas.color();
  ```

  When passed an object,
  ```javascript
    const env = await muze();
    const canvas = env.canvas();
    canvas.color({
     field: 'Acceleration',
     step: true
    });
  ```

#
  
  ### size
  Gets or sets a field in the canvas which will be used to derive the size of the plots with respect to the data value. Setting a size field automatically creates a size legend in canvas. Size field is only supported in point, line, bar and arc layer.

  * Syntax

  When used as a setter,
  ```javascript
   size(sizeField)
  ```

  When used as a getter,
  ```javascript
   size()
  ```

  When passed an object containing the name of the field and other configurations like stops and step,
  ```javascript
   size(sizeConfig)
  ```

  * Usage

  When used as a setter,
  ```javascript
    const env = await muze();
    const canvas = env.canvas();
    canvas.size('Origin');
  ```

  When used as a getter,
  ```javascript
    const env = await muze();
    const canvas = env.canvas();
    canvas.size('Origin');
    canvas.size();
  ```

  When passed an object,
  ```javascript
    const env = await muze();
    const canvas = env.canvas();
    canvas.size({
     step: true
    });
  ```

#
  
  ### shape
  Gets or sets a field which will be used to derive the shapes of the plots with respect to the value. Shape field should be of dimension type. Setting shape field automatically creates a shape legend in canvas.

  * Syntax

  When used as a setter,
  ```javascript
   shape(shapeField)
  ```

  When used as a getter,
  ```javascript
   shape()
  ```

  * Usage

  When used as a setter,
  ```javascript
    const env = await muze();
    const canvas = env.canvas();
    canvas.shape('Origin');
  ```

  When used as a getter,
  ```javascript
    const env = await muze();
    const canvas = env.canvas();
    canvas.shape('Origin');
    canvas.shape();
  ```

#
  
  ### detail
  Gets or sets an array of fields which increases the level of detail in the chart. For example, if we plot a measure in x-axis vs a measure in y-axis, then only one point will be shown in the chart as there are no dimensional values. Adding dimensions in the detail fields will increase the granularity of the data which will be displayed in the chart whereas adding measures in detail field will not affect the granularity of the data but they will be shown in the tooltip of the chart.

  * Syntax

  When used as a setter,
  ```javascript
   detail(fieldArr)
  ```

  When used as a getter,
  ```javascript
   detail()
  ```

  * Usage

  When used as a setter,
  ```javascript
    const env = await muze();
    const canvas = env.canvas();
    canvas.detail(['Acceleration']);
  ```

  When used as a getter,
  ```javascript
    const env = await muze();
    const canvas = env.canvas();
    canvas.detail();
  ```

#
  
  ### layers
  Gets or sets an array of layer definitions in the canvas which will be used to create various layers in the canvas. If an empty array is passed in arguments, then it disposes the previous layers and renders a default layer based on the type of fields provided in rows and columns.

  * Syntax

  When used as a setter,
  ```javascript
   layers(layerDefinitions)
  ```

  When used as a getter,
  ```javascript
   layers()
  ```

  * Usage

  When used as a setter,
  ```javascript
    const env = await muze();
    const canvas = env.canvas();
    canvas.layers([{
     mark: 'bar',
     encoding: {
       y: 'Acceleration'
      }
     }, {
     mark: 'line',
     encoding: {
       y: 'Horsepower'
      }
     }]);
  ```

  When used as a getter,
  ```javascript
    const env = await muze();
    const canvas = env.canvas();
    canvas.layers();
  ```

#
  
  ### mount
  Gets or sets the mount point where the canvas will be rendered. Mount point can be a dom node or a css selector like #chart-container or .chart-container.

  * Syntax

  When used as a setter,
  ```javascript
   mount(domElement)
  ```

  When used as a getter,
  ```javascript
   mount()
  ```

  * Usage

  When used as a setter,
  ```javascript
    canvas.mount('#chart');
    // or
    canvas.mount(domNode);
  ```

  When used as a getter,
  ```javascript
    const env = await muze();
    const canvas = env.canvas();
    canvas.mount();
  ```

#
  
  ### config
  Gets or sets the configuration of the canvas.

  * Syntax

  When used as a setter,
  ```javascript
   config(config)
  ```

  When used as a getter,
  ```javascript
   config()
  ```

  * Usage

  When used as a setter,
  ```javascript
    canvas.config({
      scrollBar: {
       vertical: {
        initialScrollPercent: 50,
       },
       horizontal: {
        initialScrollPercent: 50,
       },
      },
    });
  ```

  When used as a getter,
  ```javascript
    const env = await muze();
    const canvas = env.canvas();
    canvas.config();
  ```

#
  
  ### title
  Gets or sets the title of the canvas.

  * Syntax

  When used as a setter,
  ```javascript
   title(titleString, options)
  ```

  When used as a getter,
  ```javascript
   title()
  ```

  * Usage

  When used as a setter,
  ```javascript
    canvas.title('Chart title');
    // or use html
    canvas.title(html`<span style=color:blue;>Chart</span>Title<span>`);
  ```

  When used as a getter,
  ```javascript
    const env = await muze();
    const canvas = env.canvas();
    canvas.title();
  ```

#
  
  ### subtitle
  Gets or sets the subtitle of the canvas.

  * Syntax

  When used as a setter,
  ```javascript
   subtitle(subtitleString, options)
  ```

  When used as a getter,
  ```javascript
   subtitle()
  ```

  * Usage

  When used as a setter,
  ```javascript
    canvas.subtitle('Chart subtitle');
    // or use html
    canvas.subtitle(html`<span style=color:blue;>Chart</span>SubTitle<span>`);
  ```

  When used as a getter,
  ```javascript
    const env = await muze();
    const canvas = env.canvas();
    canvas.subtitle();
  ```

#
  
  ### firebolt
  Returns the firebolt instance of canvas.

  * Syntax

  ```javascript
   firebolt()
  ```

  * Usage

  ```javascript
    const env = await muze();
    const canvas = env.canvas();
    canvas.firebolt();
  ```

#
  
  ### transform
  Sets data transformation methods for layers. It takes an object where each key is a unique name which can be referred in the layer definition's source property and the value is a function which takes a datamodel, applies some operations and returns a transformed datamodel. Layers can use the transformed datamodel to create a visualization.

  * Syntax

  ```javascript
   transform(transformObj)
  ```

  * Usage

  ```javascript
    const env = await muze();
    const canvas = env.canvas();
    canvas.transform({
    // Create a named data source which can be used by layers.
     weightChangeModel: (ds) => ds.groupBy([])
    })
    .layers([{
      mark: 'bar'
     }, {
      mark: 'text',
      // Set the name of the data source defined in transform in source property to
      // be used by this layer.
      source: 'weightChangeModel'
    }]);
  ```

#
  
  ### dispose
  Disposes the canvas instance.

  * Syntax

  ```javascript
   dispose()
  ```

  * Usage

  ```javascript
    const env = await muze();
    const canvas = env.canvas();
    canvas.dispose();
  ```
</details>

<details>
  <summary><b>Layers</b></summary><br>

Layers can be configured using the following api,
```javascript
 canvas.layers(layersArray)
```

 ### layerFactory
 Creates layer instances and registers composite layer definitions. Layer instances are created internally by canvas using layerFactory.
 
 To access layerFactory,
 ```javascript
  const layerFactory = muze.layerFactory;
 ```

#
  
  ### composeLayers
  Registers composite layer definition in the layer factory.

  * Syntax

  ```javascript
   composeLayers(layerName, definition)
  ```

  * Usage
  ```javascript
   const layerFactory = muze.layerFactory;
   layerFactory.composeLayers('tickPoint', [{
    name: "errorTick",
    mark: "tick",
    encoding: {
      y0: "tickPoint.encoding.lowerLimit",
      y: "tickPoint.encoding.upperLimit",
      x: "tickPoint.encoding.x",
      color: {
        value: () => '#4c8579'
      }
    },
    transform: {
      type: "identity"
    }
   }, {
    name: "errorPoint",
    mark: "point",
    encoding: {
      y: "tickPoint.encoding.center",
      x: "tickPoint.encoding.x",
      color: {
        value: () => 'red'
      }
    },
    transform: {
      type: "identity"
    }
   }]);
  ```
</details>

<details>
  <summary><b>Operators</b></summary><br>

Muze provides some operators which is needed to do various operations like creating shared fields or sanitize html strings.

To access operators,
```javascript
 const Operators = muze.Operators;
```

#  
  
  ### html
  A string template tagged function which sanitizes input html formatted string according to the allowed html tags. This is used to render html in canvas components like title and tooltip.

  * Syntax

  ```javascript
   html`templateString`
  ```

  * Usage

  ```javascript
    const env = await muze();
    const canvas = env.canvas();
    canvas.title(html`<span style=font-size:20px;>TITLE</span>`);
  ```

#  

  ### share
  Creates a new composed variable instance from multiple variables. This is required when we need to map multiple fields in a single axis. For example, we want to show minimum temperature and maximum temperature on y-axis, then we have to create a shared field.

  * Syntax

  ```javascript
   share(...measures)
  ```

  * Usage

  ```javascript
   const env = muze();
   const canvas = env.canvas();
   const { share } = muze.Operators;
   const sharedField = share('maxTemp', 'minTemp');
   canvas.rows([sharedField])
    .columns(['date'])
    .mount('#chart');
  ```
</details>

<details>
  <summary><b>Configuration</b></summary><br>
  
  ### canvas
  Returns an instance which can be used to create a visualization. All canvases created from the same environment will get all the configurations passed in that environment.

  * Syntax

  ```js
   canvas()
  ```

  * Usage
  ```js
   (async () => {
     const env = await muze(); // Creates an environment
     const canvas = env.canvas(); // Returns an instance of canvas
   })();
  ```
</details>

<details>
  <summary><b>Action Model</b></summary>
  
  ### canvas
  Returns an instance which can be used to create a visualization. All canvases created from the same environment will get all the configurations passed in that environment.

  * Syntax

  ```js
   canvas()
  ```

  * Usage
  ```js
   (async () => {
     const env = await muze(); // Creates an environment
     const canvas = env.canvas(); // Returns an instance of canvas
   })();
  ```
</details>

<details>
  <summary><b>Firebolt</b></summary>
  
  ### canvas
  Returns an instance which can be used to create a visualization. All canvases created from the same environment will get all the configurations passed in that environment.

  * Syntax

  ```js
   canvas()
  ```

  * Usage
  ```js
   (async () => {
     const env = await muze(); // Creates an environment
     const canvas = env.canvas(); // Returns an instance of canvas
   })();
  ```
</details>

<details>
  <summary><b>Sorting Direct Manipulation</b></summary>
  
  ### canvas
  Returns an instance which can be used to create a visualization. All canvases created from the same environment will get all the configurations passed in that environment.

  * Syntax

  ```js
   canvas()
  ```

  * Usage
  ```js
   (async () => {
     const env = await muze(); // Creates an environment
     const canvas = env.canvas(); // Returns an instance of canvas
   })();
  ```
</details>
