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
</details>

<details>
  <summary><b>Layers</b></summary>
  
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
  <summary><b>Operators</b></summary>
  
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
  <summary><b>Configuration</b></summary>
  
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
