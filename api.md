<details>
  <summary><b>Environment</b></summary><br>

 Environment, like the name suggest, is similar to the concept of closure in ECMAScript. Everytime a Canvas is created from environment, it gets the configuration from environment itself. All the getter setter methods in environment except canvas are also available in Canvas component. For example, if you want different width and height for each canvas, you can set it on canvas itself.

```javascript
 (async () => {
   const env = await muze(); // Create an environment
 })();
```

#  

  ### canvas
  Returns an instance which can be used to create a visualization. All canvases created from the same environment will get all the configurations passed in that environment.

  * Syntax

  ```javascript
   canvas()
  ```

  * Usage

  ```javascript
   const canvas = env.canvas(); // Return a canvas instance
  ```

#  

  ### data
  Gets or sets a DataModel instance in the environment

  * Syntax

  When used as a setter,
  ```javascript
   data(data)
  ```
  
  > 
     - data  
        required: true  
        type: DataModel  

  When used as a getter,
  ```javascript
   data()
  ```

  * Usage

  When used as a setter,
  ```javascript
   const parsedData = await DataModel.loadData(data, [
     {
        name: "A",
        type: "dimension",
     },
     {
        name: "B",
        type: "measure",
     },
   ]);
   const dm = new DataModel(parsedData); // Create a datamodel instance
   env.data(dm); // Set the datamodel instance
  ```

  When used as a getter,
  ```javascript
   const returnDm = env.data(); // Get the datamodel instance from the environment
  ```

#  

  ### width
  Gets or sets the width of the chart. If width is not passed, then the width of the mountPoint is used.

  * Syntax

  When used as a setter,
  ```javascript
   width(width)
  ```

  > 
     - width  
        required: true  
        type: number  

  When used as a getter,
  ```javascript
   width()
  ```

  * Usage

  When used as a setter,
  ```javascript
    env.width(500); // Set the width
  ```

  When used as a getter,
  ```javascript
    const width = env.width(); // Get the width
  ```

#  

  ### height
  Gets or sets the height of the chart. If height is not passed, then the height of the mountPoint is used.

  * Syntax

  When used as a setter,
  ```javascript
   height(height)
  ```

  > 
     - height  
        required: true  
        type: number  

  When used as a getter,
  ```javascript
   height()
  ```

  * Usage

  When used as a setter,
  ```javascript
    env.height(500); // Set the height
  ```

  When used as a getter,
  ```javascript
    const height = env.height(); // Get the height
  ```

#  

  ### minUnitWidth
  Gets or sets the minimum unit width of the chart. When a faceted visualization is created using muze, it consists of multiple charts which are called visual units. minUnitWidth is the minimum horizontal space each chart is allocated during space allocation.

  * Syntax

  When used as a setter,
  ```javascript
   minUnitWidth(mintUnitWidth)
  ```

  > 
     - minUnitWidth  
        required: true  
        type: number  
        default: 150  
        description: Minimum width of each visual unit  

  When used as a getter,
  ```javascript
   minUnitWidth()
  ```

  * Usage

  When used as a setter,
  ```javascript
    env.minUnitWidth(200); // Set the minimum unit width
  ```

  When used as a getter,
  ```javascript
    const minWidth = env.minUnitWidth(); // Get the minimum unit width
  ```

> Increasing minimum unit width beyond a certain value may add scrolling in chart because greater the minimum unit width the less number of units can be shown in a single view.

#  

  ### minUnitHeight
  Gets or sets the minimum unit height of the chart. When a faceted visualization is created using muze, it consists of multiple charts which are called visual units. minUnitHeight is the minimum vertical space each chart is allocated during space allocation.

  * Syntax

  When used as a setter,
  ```javascript
   minUnitHeight(minUnitHeight)
  ```

  > 
     - minUnitHeight  
        required: true  
        type: number  
        default: 150  
        description: Minimum height of each visual unit  

  When used as a getter,
  ```javascript
   minUnitHeight()
  ```

  * Usage

  When used as a setter,
  ```javascript
    env.minUnitHeight(200); // Set the minimum unit height
  ```

  When used as a getter,
  ```javascript
    const minHeight = env.minUnitHeight(); // Get the minimum unit height
  ```

> Increasing minimum unit height beyond a certain value may add scrolling in chart because greater the minimum unit height the less number of units can be shown in a single view.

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
   // Set the config for the environment
   env.config({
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
    const config = env.config(); // Get the config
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

  > 
     - fieldsArr  
        required: true  
        type: Array<fieldInf | string>  
        description: Array of fields required to create the left and right part of the chart 

  > 
     - fieldInf
        required: true
        type: Object { field: field, as: as }
        description: Contains the scale type and name of the field

  >
     - field:
        required: true
        type: string
        description: Name of the field
     - as:
        required: false
        type: string
        description: Determines the scale type to be used for this field. Supported values are discrete and continuous

  When used as a getter,
  ```javascript
   rows()
  ```

  * Usage

  When used as a setter,
  ```javascript
    canvas.rows(['Acceleration']); // Set rows of type Array<string>  
    // or
    canvas.rows([{ field: "Quantity", as: "continuous" }]); // Set rows of type Array<fieldInf>  
  ```
  
> Alternatively, a nested array can also be passed in arguments which will contain two arrays. First array of fields will be used for creating the left facets and axis and the second array will be used for creating the right facets and axis.
>   ```javascript
>    canvas.rows([['Horsepower'], [ 'Acceleration']]); // Dual y-axis with horsepower in the left and acceleration in the right
>   ```

  When used as a getter,
  ```javascript
    const rows = canvas.rows(); // Get rows
  ```

#
  
  ### columns
  Gets or sets an array of fields which will be used to create the top and bottom facets and axis.

  * Syntax

  When used as a setter,
  ```javascript
   columns(fieldsArr)
  ```

  > 
     - fieldsArr  
        required: true  
        type: Array<fieldInf | string>  
        description: Array of fields required to create the top and bottom part of the chart 

  > 
     - fieldInf
        required: true
        type: Object { field: field, as: as }
        description: Contains the scale type and name of the field

  >
     - field:
        required: true
        type: string
        description: Name of the field
     - as:
        required: false
        type: string
        description: Determines the scale type to be used for this field. Supported values are discrete and continuous

  When used as a getter,
  ```javascript
   columns()
  ```

  * Usage

  When used as a setter,
  ```javascript
    canvas.columns(['Horsepower']); // Set columns of type Array<string>  
    // or
    canvas.columns([{ field: "Region", as: "discrete" }]); // Set columns of type Array<fieldInf>  
  ```

>   Alternatively, a nested array can also be passed in arguments which will contain two arrays. First array of fields will be used for creating the left facets and axis and the second array will be used for creating the right facets and axis.
>   ```javascript
>    canvas.columns([['Year'], [ 'Year']]); // Set year field in the top and bottom axis
>   ```

  When used as a getter,
  ```javascript
    const columns = canvas.columns(); // Get columns
  ```

#
  
  ### color
  Gets or sets a field in the canvas which will be used to derive the color of the data plots with respect to the value. Setting color automatically creates a legend in the chart.

  * Syntax

  When used as a setter,
  ```javascript
   color(colorField)
  ```

  > 
     - colorField  
        required: true  
        type: string  
        description: Name of the field used to derive the color of the data plots 


  When used as a getter,
  ```javascript
   color()
  ```

  When passed an object instead of the name of the color field. You can set additional properties like range, step in this object.
  ```javascript
   color(colorConfig)
  ```

  > 
     - colorConfig  
        required: true  
        type: Object { field: field, as: as, range: range, step: step, stops: stops, domain: domain }  
        description: Object containing the name of the color field and other configurations  

  >
     - field:  
        required: true  
        type: string  
        description: Name of the color field  
     - as:  
        required: false  
        type: string  
        description: Determines the scale type. Can be discrete/continuous  
     - range:  
        required: false  
        type: Array<string> | string  
        description: An array of color strings or name of the color scheme present in Muze  
     - step:  
        required: false  
        type: boolean  
        default: false  
        description: Creates a step legend  
     - stops:  
        required: false  
        type: number  
        default: 5  
        description: Number of stops. This is only valid when step is true
     - domain:  
        required: false  
        type: Array<number>  
        description: If specified, it overrides the default color domain which is calculated from the original values in the datamodel

  * Usage

  When used as a setter,
  ```javascript
    canvas.color('Origin'); // Set canvas color
  ```

  When used as a getter,
  ```javascript
    const color = canvas.color(); // Get canvas color
  ```

  When passed an object,
  ```javascript
   // Set canvas color by passing an object with field and step
   canvas.color({
     field: 'Acceleration',
     step: true
   });
  ```

#
  
  ### size
  Gets or sets a field in the canvas which will be used to derive the size of the plots with respect to the data value. Setting a size field automatically creates a size legend in canvas.

  * Syntax

  When used as a setter,
  ```javascript
   size(sizeField)
  ```

  > 
     - sizeField  
        required: true  
        type: string  
        description: Name of size field  

  When used as a getter,
  ```javascript
   size()
  ```

  When passed an object containing the name of the field and other configurations like stops and step,
  ```javascript
   size(sizeConfig)
  ```

  > 
     - sizeConfig  
        required: true  
        type: Object { field: field, as: as, range: range, domain: domain }  
        description: Size field configuration  

  >
     - field:  
        required: true  
        type: string  
        description: Name of the size field  
     - as:  
        required: false  
        type: string  
        description: Determines the scale type. Can be discrete/continuous  
     - range:  
        required: false  
        type: Array<number>  
        description: An array of size values  
     - domain:  
        required: false  
        type: Array<number>  
        description: If specified, it overrides the default size domain which is calculated from the original values in the datamodel  

  * Usage

  When used as a setter,
  ```javascript
    canvas.size('Origin'); // Set canvas size
  ```

  When used as a getter,
  ```javascript
    const size = canvas.size(); // Get canvas size
  ```

  When passed an object,
  ```javascript
    canvas.size({ field: "Cylinders" }); // Set canvas size by passing an object with field
  ```
 
> Size field is only supported in point, line, bar and arc layer.

#
  
  ### shape
  Gets or sets a field which will be used to derive the shapes of the plots with respect to the value. Shape field should be of dimension type. Setting shape field automatically creates a shape legend in canvas.

  * Syntax

  When used as a setter,
  ```javascript
   shape(shapeField)
  ```

  > 
     - shapeField  
        required: true  
        type: string  
        description: Name of the shape field  


  When used as a getter,
  ```javascript
   shape()
  ```

  * Usage

  When used as a setter,
  ```javascript
    canvas.shape('Origin'); // Set the canvas shape
  ```

  When used as a getter,
  ```javascript
    const shape = canvas.shape(); // Get the canvas shape
  ```

#
  
  ### detail
  Gets or sets an array of fields which increases the level of detail in the chart. For example, if we plot a measure in x-axis vs a measure in y-axis, then only one point will be shown in the chart as there are no dimensional values. Adding dimensions in the detail fields will increase the granularity of the data which will be displayed in the chart whereas adding measures in detail field will not affect the granularity of the data but they will be shown in the tooltip of the chart.

  * Syntax

  When used as a setter,
  ```javascript
   detail(fieldArr)
  ```

  > 
     - fieldArr  
        required: true  
        type: Array<string>  
        description: Array of field names  

  When used as a getter,
  ```javascript
   detail()
  ```

  * Usage

  When used as a setter,
  ```javascript
   canvas.detail(['Acceleration']); // Set detail
  ```

  When used as a getter,
  ```javascript
   const detail = canvas.detail(); // Get array of detail fields present in the canvas
  ```

#
  
  ### layers
  Gets or sets an array of layer definitions in the canvas which will be used to create various layers in the canvas. If an empty array is passed in arguments, then it disposes the previous layers and renders a default layer based on the type of fields provided in rows and columns.

  * Syntax

  When used as a setter,
  ```javascript
   layers(layerDefinitions)
  ```

  > 
     - layerDefinitions  
        required: true  
        type: Array<layerDefinition>  
        description: An array of layer definitions  

  > 
     - layerDefinition  
        required: true  
        type: Object { mark: mark, encoding: encoding, className: className, transform: transform }  
        description: Configurations for each layer definition  

  >
     - mark:  
        required: true  
        type: string  
        description: Mark type of layer  
     - encoding:  
        required: false  
        type: Object  
        description: Encoding configuration of layer  
     - className:  
        required: false  
        type: string  
        description: Custom class name which will be applied to the dom element of layer  
     - transform:  
        required: false  
        type: Object  
        default: Object { type: type }
        description: Transform configuration of layer. Depending on the transform type, a grouped or stacked chart is created  

  > 
     - type  
        required: false  
        type: string  
        description: Type of transform  

  When used as a getter,
  ```javascript
   layers()
  ```

  * Usage

  When used as a setter,
  ```javascript
   // Set layers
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
    const layers = canvas.layers(); // Get an array of layer definitions
  ```

#
  
  ### mount
  Gets or sets the mount point where the canvas will be rendered. Mount point can be a dom node or a css selector like `#chart-container` or `.chart-container`.

  * Syntax

  When used as a setter,
  ```javascript
   mount(domElement)
  ```

   > 
     - domElement  
        required: true  
        type: HTMLElement | CSSSelector  
        description: Raw dom node or an id or class of the dom node  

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
   const node = canvas.mount(); // Return dom node or css selector
  ```

#
  
  ### config
  Gets or sets the configuration of the canvas.

  * Syntax

  When used as a setter,
  ```javascript
   config(config)
  ```

  > For detailed list of attributes of all configurations, see [Configuration](/shivanibakshimode/wiki-demo/wiki/api)

  When used as a getter,
  ```javascript
   config()
  ```

  * Usage

  When used as a setter,
  ```javascript
   // Set config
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
   const config = canvas.config(); // Get config
  ```

#
  
  ### title
  Gets or sets the title of the canvas.

  * Syntax

  When used as a setter,
  ```javascript
   title(titleString, options)
  ```

  >
     - titleString:  
        required: true  
        type: string  
        description: Title of the chart  
     - options:  
        required: false  
        type: Object  
        default: { 
         position: 'top',
         align: 'left',
         padding: 4,
         className: 'muze-title-container'
        }
        description: Configuration of title  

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
   const title = canvas.title(); // Get title of the chart
  ```

#
  
  ### subtitle
  Gets or sets the subtitle of the canvas.

  * Syntax

  When used as a setter,
  ```javascript
   subtitle(subtitleString, options)
  ```

  >
     - subtitleString:  
        required: true  
        type: string  
        description: Subtitle of the chart  
     - options:  
        required: false  
        type: Object  
        default: { 
         position: 'top',
         align: 'left',
         padding: 16,
         maxLines: 2,
         className: 'muze-subtitle-container'
        }
        description: Configuration of subtitle  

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
   const subtitle = canvas.subtitle(); // Get subtitle of the chart
  ```

#
  
  ### firebolt
  Returns the firebolt instance of canvas.

  * Syntax

  ```javascript
   firebolt()
  ```

  > For more details on firebolt, see [Firebolt](/shivanibakshimode/wiki-demo/wiki/api)

  * Usage

  ```javascript
   const firebolt = canvas.firebolt(); // Get firebolt instance
  ```

#
  
  ### transform
  Sets data transformation methods for layers. It takes an object where each key is a unique name which can be referred in the layer definition's source property and the value is a function which takes a datamodel, applies some operations and returns a transformed datamodel. Layers can use the transformed datamodel to create a visualization.

  * Syntax

  ```javascript
   transform(transformObj)
  ```

  > 
     - transformObj  
        required: true  
        type: Object  
        description: Data transform configuration  

  * Usage

  ```javascript
    canvas.transform({
    // Create a named data source which can be used by layers
    // 'ds' passed in transform function is a DataStore instance created by Muze internally
    // It is a wrapper over DataModel with some additional utility functions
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
    canvas.dispose();
  ```
</details>

<details>
  <summary><b>Layers</b></summary><br>

Layers can be configured using the following api,
```javascript
 canvas.layers(layersArray)
```

>
     - layersArray:  
        required: true  
        type: Array<layerType>  

>
     - layerType:  
        type: Object  

List of configurations of all types of layers present in Muze,

1.  BarLayer (mark type: bar)

>
     - innerPadding:  
        required: false  
        type: number  
        default: 0.1  
        description: Padding between two bars when grouped bar is plotted. In case of stacked and normal bar charts, 
                     padding between bars is calculated from the axis padding property
     - transition:    
        type: Object { transitionConfig } 
     - transform:   
        type: Object { type: type } 
        description: Transform configuration  
        - type:  
           required: false  
           type: string  
           default: identity // Supported values are identity, group and stack  
           description: Transform type of the plot. Changing this type will convert a bar chart to stacked or grouped  
     - interaction:  
        type: Object { interactionConfig }  
        description: Used to configure side effects and map behavioural actions with side effects  
     - encoding:  
        type: Object  
        description: Bar layer encoding  
        - x:  
           required: true  
           type: string | Object  
           description: Information of field using which the x-coordinate of the bar will be calculated. Here, the name of field 
                        can be passed or an object containing the name of field and other properties  
           - field:  
              required: true  
              type: string  
              description: Name of x field  
           - value:  
              required: false  
              type: number | Function (encodingValue)  
              description: Returns the x-coordinate in pixels of the bar  
        - y:  
           required: true  
           type: string | Object  
           description: Information of field using which the y-coordinate of the bar will be calculated. Here, the name of field 
                        can be passed or an object containing the name of field and other properties  
        - x0:  
           required: true  
           type: string | Object  
           description: If x0 field is present, then the width of the bar will be calculated from the difference between x and x0 coordinates. 
                        Also, the domain of the x-axis will be union of both x and x0 fields   
           - field:  
              required: true  
              type: string  
              description: Name of x0 field  
           - value:  
              required: false  
              type: number | Function (encodingValue)  
              description: Returns the x0 value of the bar in pixels  
        - y0:  
           required: true  
           type: string | Object  
           description: If y0 field is present, then the height of the bar will be calculated from the difference between y and y0 
                        coordinates. Also, the domain of the y-axis will be union of both y and y0 fields   
           - field:  
              required: true  
              type: string  
              description: Name of y0 field  
           - value:  
              required: false  
              type: number | Function (encodingValue)  
              description: Returns the y0 value of the bar in pixels  
        - color:  
           required: false  
           type: Object  
           description: Color configuration   
           - field:    
              type: string  
              description: Sets the color encoding field of the bars  
           - value:  
              required: false  
              type: string | Function (encodingValue)  
              description: Returns the color value of the plot element  
        - size:  
           required: false  
           type: Object  
           description: Size configuration   
           - field:    
              type: string  
              description: Sets the size encoding field of the bars  
           - value:  
              required: false  
              type: string | Function (encodingValue)  
              description: Returns the size value of the plot element  
        - detail:  
           required: false  
           type: Array<string>  
           description: Array of detail fields   
        - text:  
           required: false  
           type: Object { textEncoding }  
           description: Text encoding configuration   

2.  PointLayer (mark type: point)

>
     - transition:    
        type: Object { transitionConfig } 
     - transform:   
        type: Object { type: type } 
        description: Transform configuration  
        - type:  
           required: false  
           type: string  
           default: identity // Supported values are identity, group and stack  
           description: Transform type of the plot. Changing this type will convert a point chart to stacked or grouped  
     - encoding:  
        type: Object  
        description: Point layer encoding  
        - x:  
           required: true  
           type: string | Object  
           description: Information of field using which the x-coordinate of the point will be calculated. Here, the name of field 
                        can be passed or an object containing the name of field and other properties  
           - field:  
              required: true  
              type: string  
              description: Name of x field  
           - value:  
              required: false  
              type: number | Function (encodingValue)  
              description: Returns the x-coordinate in pixels of the point  
        - y:  
           required: true  
           type: string | Object  
           description: Information of field using which the y-coordinate of the point will be calculated. Here, the name of field 
                        can be passed or an object containing the name of field and other properties  
        - color:  
           required: false  
           type: Object  
           description: Color configuration   
           - field:    
              type: string  
              description: Sets the color encoding field of the points  
           - value:  
              required: false  
              type: string | Function (encodingValue)  
              description: Returns the color value of the plot element  
        - size:  
           required: false  
           type: Object  
           description: Size configuration   
           - field:    
              type: string  
              description: Sets the size encoding field of the points  
           - value:  
              required: false  
              type: string | Function (encodingValue)  
              description: Returns the size value of the plot element  
        - shape:  
           required: false  
           type: Object  
           description: Shape configuration   
           - field:    
              type: string  
              description: Sets the shape encoding field of the points  
           - value:  
              required: false  
              type: string | Function (encodingValue)  
              description: Returns the shape value of the points  
        - detail:  
           required: false  
           type: Array<string>  
           description: Array of detail fields   
        - text:  
           required: false  
           type: Object { textEncoding }  
           description: Text encoding configuration   

3.  LineLayer (mark type: line)

>
     - transition:    
        type: Object { transitionConfig } 
     - transform:   
        type: Object { type: type } 
        description: Transform configuration  
        - type:  
           required: false  
           type: string  
           default: identity // Supported values are identity, group and stack  
           description: Transform type of the plot. Changing this type will convert a line chart to stacked or grouped  
     - encoding:  
        type: Object  
        description: Line layer encoding  
        - x:  
           required: true  
           type: string | Object  
           description: Information of field using which the x-coordinate of the line will be calculated. Here, the name of field 
                        can be passed or an object containing the name of field and other properties  
           - field:  
              required: true  
              type: string  
              description: Name of x field  
           - value:  
              required: false  
              type: number | Function (encodingValue)  
              description: Returns the x-coordinate in pixels of the line  
        - y:  
           required: true  
           type: string | Object  
           description: Information of field using which the y-coordinate of the line will be calculated. Here, the name of field 
                        can be passed or an object containing the name of field and other properties  
        - color:  
           required: false  
           type: Object  
           description: Color configuration   
           - field:    
              type: string  
              description: Sets the color encoding field of the lines  
           - value:  
              required: false  
              type: string | Function (encodingValue)  
              description: Returns the color value of the plot element  
        - size:  
           required: false  
           type: Object  
           description: Size configuration   
           - field:    
              type: string  
              description: Sets the size encoding field of the lines  
           - value:  
              required: false  
              type: string | Function (encodingValue)  
              description: Returns the size value of the plot element  
        - detail:  
           required: false  
           type: Array<string>  
           description: Array of detail fields   
        - text:  
           required: false  
           type: Object { textEncoding }  
           description: Text encoding configuration   
        - connectNullData:  
           required: false  
           type: boolean  
           default: false  
           description: If true, connects the null data lines in the line path else it creates a gap across the missing data lines   
        - nullDataLineStyle:  
           required: false  
           type: Object   
           default: {}  
           description: If connectNullData is true, this is used as a block of css with css like key value pair  
        - interpolate:  
           required: false  
           type: string   
           default: linear // Supported values are: linear, catmullRom, step  
           description: Changes the shape of the line path. Setting it to catmullRom will create a curved line path 
                        and step will create a path consisting of alternating horizontal and vertical lines  

4.  AreaLayer (mark type: area)

>
     - transition:    
        type: Object { transitionConfig } 
     - transform:   
        type: Object { type: type } 
        description: Transform configuration  
        - type:  
           required: false  
           type: string  
           default: identity // Supported values are identity, group and stack  
           description: Transform type of the plot. Changing this type will convert an area chart to stacked or grouped  
     - encoding:  
        type: Object  
        description: Area layer encoding  
        - x:  
           required: true  
           type: string | Object  
           description: Information of field using which the x-coordinate of the area will be calculated. Here, the name of field 
                        can be passed or an object containing the name of field and other properties  
           - field:  
              required: true  
              type: string  
              description: Name of x field  
           - value:  
              required: false  
              type: number | Function (encodingValue)  
              description: Returns the x-coordinate in pixels of the area  
        - y:  
           required: true  
           type: string | Object  
           description: Information of field using which the y-coordinate of the area will be calculated. Here, the name of field 
                        can be passed or an object containing the name of field and other properties  
        - color:  
           required: false  
           type: Object  
           description: Color configuration   
           - field:    
              type: string  
              description: Sets the color encoding field of the areas  
           - value:  
              required: false  
              type: string | Function (encodingValue)  
              description: Returns the color value of the plot element  
        - size:  
           required: false  
           type: Object  
           description: Size configuration   
           - field:    
              type: string  
              description: Sets the size encoding field of the areas  
           - value:  
              required: false  
              type: string | Function (encodingValue)  
              description: Returns the size value of the plot element  
        - detail:  
           required: false  
           type: Array<string>  
           description: Array of detail fields   
        - text:  
           required: false  
           type: Object { textEncoding }  
           description: Text encoding configuration   
        - connectNullData:  
           required: false  
           type: boolean  
           default: false  
           description: If true, connects the null data areas in the area path else it creates a gap across the missing areas   
        - interpolate:  
           required: false  
           type: string   
           default: linear // Supported values are: linear, catmullRom, step  
           description: Changes the shape of the area path. Setting it to catmullRom will create a curved area path 
                        and step will create a path consisting of alternating horizontal and vertical lines  

5.  TextLayer (mark type: text)

>
     - transition:    
        type: Object { transitionConfig } 
     - transform:   
        type: Object { type: type } 
        description: Transform configuration  
        - type:  
           required: false  
           type: string  
           default: identity // Supported values are identity, group and stack  
           description: Transform type of the plot. Changing this type will convert a text chart to stacked or grouped  
     - encoding:  
        type: Object  
        description: Text layer encoding  
        - x:  
           required: true  
           type: string | Object  
           description: Information of field using which the x-coordinate of the text will be calculated. Here, the name of field 
                        can be passed or an object containing the name of field and other properties  
           - field:  
              required: true  
              type: string  
              description: Name of x field  
           - value:  
              required: false  
              type: number | Function (encodingValue)  
              description: Returns the x-coordinate in pixels of the text  
        - y:  
           required: true  
           type: string | Object  
           description: Information of field using which the y-coordinate of the text will be calculated. Here, the name of field 
                        can be passed or an object containing the name of field and other properties  
        - color:  
           required: false  
           type: Object  
           description: Color configuration   
           - field:    
              type: string  
              description: Sets the color encoding field of the texts  
           - value:  
              required: false  
              type: string | Function (encodingValue)  
              description: Returns the color value of the plot element  
        - detail:  
           required: false  
           type: Array<string>  
           description: Array of detail fields   
        - text:  
           required: false  
           type: Object { textEncoding }  
           description: Text encoding configuration   

> When only discrete fields are present in rows and columns of canvas and canvas contains only a text layer, then muze renders a pivot table

6.  TickLayer (mark type: tick)

>
     - transition:    
        type: Object { transitionConfig } 
     - transform:   
        type: Object { type: type } 
        description: Transform configuration  
        - type:  
           required: false  
           type: string  
           default: identity // Supported values are identity, group and stack  
           description: Transform type of the plot. Changing this type will convert a tick chart to stacked or grouped  
     - encoding:  
        type: Object  
        description: Tick layer encoding  
        - x:  
           required: true  
           type: string | Object  
           description: Information of field using which the x-coordinate of the tick will be calculated. Here, the name of field 
                        can be passed or an object containing the name of field and other properties  
           - field:  
              required: true  
              type: string  
              description: Name of x field  
           - value:  
              required: false  
              type: number | Function (encodingValue)  
              description: Returns the x-coordinate in pixels of the tick  
        - y:  
           required: true  
           type: string | Object  
           description: Information of field using which the y-coordinate of the tick will be calculated. Here, the name of field 
                        can be passed or an object containing the name of field and other properties  
        - x0:  
           required: true  
           type: string | Object  
           description: If x0 field is present, then a horizontal tick is drawn   
           - field:  
              required: true  
              type: string  
              description: Name of x0 field  
           - value:  
              required: false  
              type: number | Function (encodingValue)  
              description: Returns the x0 value of the tick in pixels  
        - y0:  
           required: true  
           type: string | Object  
           description: If y0 field is present, then a vertical tick is drawn   
           - field:  
              required: true  
              type: string  
              description: Name of y0 field  
           - value:  
              required: false  
              type: number | Function (encodingValue)  
              description: Returns the y0 value of the tick in pixels  
        - color:  
           required: false  
           type: Object  
           description: Color configuration   
           - field:    
              type: string  
              description: Sets the color encoding field of the ticks  
           - value:  
              required: false  
              type: string | Function (encodingValue)  
              description: Returns the color value of the plot element  

7.  ArcLayer (mark type: arc)

>
     - transition:    
        type: Object { transitionConfig }  
     - interaction:  
        type: Object { interactionConfig }  
     - encoding:  
        required: true  
        type: Object  
        - x:  
           required: true  
           type: string | Object  
           description: Derives the center x position of the arc  
           - field:  
              required: true  
              type: string  
              description: Name of x field  
        - y:  
           required: true  
           type: string | Object  
           description: Derives the center y position of the arc  
           - field:  
              required: true  
              type: string  
              description: Name of y field  
        - angle:  
           required: true  
           type: string | Object  
           description: Angle encoding information   
           - field:   
              required: true  
              type: string  
              description: Name of field. Data of the field will be used to calculate the angle of each arcs in radians. 
                           If field is not provided, then angle is taken from encoding.angle.value  
           - value:  
              required: false  
              type: encodingValue  
              default: 360  
              description: Returns the angle of each arcs in radians  
        - radius:  
           required: true  
           type: number | Object  
           description: Radius encoding information   
           - field:   
              required: true  
              type: string  
              description: Name of the field  
           - value:  
              required: false  
              type: encodingValue  
              description: Returns the radius value in pixels  
        - color:  
           required: false  
           type: Object  
           description: Color configuration   
           - field:    
              required: false  
              type: string  
              description: Sets the color encoding field of the arcs  
           - value:  
              required: false  
              type: string | Function (encodingValue)  
              description: Returns the color value of each arc element  
        - detail:  
           required: false  
           type: Array<string>  
           description: Array of detail fields   
        - text:  
           required: false  
           type: Object { textEncoding }  
           description: Text encoding configuration   

Common configurations for all layer types,

- **transitionConfig**

>
     - effect:    
        required: false  
        type: string  
        default: cubic  
        description: Easing effect of transition. Supported easing effects are linear, cubic, bounce, elastic  
     - duration:    
        required: false  
        type: number  
        default: 1000  
        description: Duration of transition  
     - disabled:    
        required: false  
        type: boolean  
        default: false  
        description: When true, disables the layer transition  

* **textEncoding**

>
     - field:  
        type: string  
        description: Sets the text encoding field of the texts  
     - formatter:    
        required: false  
        type: Function  
        default: 1000  
        description: Returns the formatted value of the text  
     - labelPlacement:   
        type: Object  
        description: Position of labels with respect to mark  
        - anchor:  
           type: Array<string>  
           description: Ordered list of possible locations of the labels. For example, ['top-outside', 'center']
                        will try to place the labels first at top-outside position then center else none.
                        Supported values are: outside-top, outside-right, outside-bottom, outside-left, inside-top,
                        inside-right, inside-bottom, inside-left

* **interactionConfig**

>
     - highlight:  
        type: Object  
        - target:  
           type: Object  
           description: Configures interactions for target components when behavioural action highlight is triggered on the layer  
           - layer:  
              type: Object  
              - highlight:  
                - sideEffects:  
                   type: Object   
                   - plot-highlighter:  
                      type: Object { plotHighlighterConfig }  
                      description: Side Effect configuration  
        - sideEffects:  
           type: Object  
           description: Applies side effects on layers  
           - plot-highlighter:  
              type: Object { plotHighlighterConfig }   
              description: Side Effect configuration  
     - select:  
        type: Object  
        - target:  
           type: Object  
           description: Configures interactions for target components when behavioural action select is triggered on the layer  
           - layer:  
              type: Object  
              - highlight:  
                - sideEffects:  
                   type: Object   
                   - plot-highlighter:  
                      type: Object { plotHighlighterConfig }  
                      description: Side Effect configuration  
        - sideEffects:  
           type: Object  
           description: Applies side effects on layers  
           - plot-highlighter:  
              type: Object { plotHighlighterConfig }   
              description: Side Effect configuration  
     - brush:  
        type: Object  
        - target:  
           type: Object  
           description: Configures interactions for target components when behavioural action brush is triggered on the layer  
           - layer:  
              type: Object  
              - highlight:  
                - sideEffects:  
                   type: Object   
                   - plot-highlighter:  
                      type: Object { plotHighlighterConfig }  
                      description: Side Effect configuration  
        - sideEffects:  
           type: Object  
           description: Applies side effects on layers  
           - plot-highlighter:  
              type: Object { plotHighlighterConfig }   
              description: Side Effect configuration  

* **plotHighlighterConfig**

>
     - enabled:  
        type: boolean  
        description: Enables or disables the side effect  
     - rules:  
        type: Array<Object>  
        description: Array of rules  
        - target:  
           type: string  
           description: Sets the target set where the styles will be applied. Supported values are entrySet and exitSet  
        - style:  
           type: Object  
           description: Styles which will be applied on the dom elements  
           - stroke:  
              type: string  
              description: Sets the stroke color of the element. Hex colors are supported  
           - stroke-width:  
              type: string  
              description: Sets the stroke width of the element. For example, 1px or 2px  
           - strokePosition:  
              type: string  
              description: Sets the stroke position of the element. Supported values are inside, center and outside.
                           This is supported only in bar and point layer  
           - fill:  
              type: string  
              description: Sets the fill color of the element. Hex colors are supported  
           - opacity:  
              type: number  
              description: Changes the opacity of the element  

* **encodingValue**  
This is a function which takes value of encoding and returns a new value. For example, if you want to shift the x position of the text by 10 pixels.

Syntax
```javascript
 value: (d, i, dataArr, layerInst)
```

>
     - d:  
        required: true  
        type: dataObject  
        description: Data object of the plot element  
     - i: 
        required: true   
        type: number  
        description: Index of the plot element  
     - dataArr: 
        required: true   
        type: Array  
        description: Array of all the data objects  
     - layerInst: 
        required: true   
        type: BaseLayer  
        description: Instance of the layer  

* **dataObject**  
It is an object which may have the following properties.

>
     - x:  
        type: number  
        description: x-coordinate of the plot element  
     - y:  
        type: number  
        description: y-coordinate of the plot element  
     - width:  
        type: number  
        description: width of the plot element. Present in bar layer only  
     - height:  
        type: number  
        description: height of the plot element. Present in bar layer only  
     - angle:  
        type: number  
        description: Angle value of the plot element in radians. Present in arc layer and other layers which supports 
                     polar coordinates like tick and text  
     - color:  
        type: string  
        description: Color string of the plot element  
     - shape:  
        type: string  
        description: Shape of plot element. Present in point layer only  
     - size:  
        type: number  
        description: Size value of plot element. Present in point layer only  

Usage
```javascript
 canvas.layers([{
   // Bar layer definition
   mark: 'text',
   encoding: {
     x: {
      value: (d, i, dataArr, layerInst) => {
        return d.x + 10;
      })
     }
   }
 }]);
```

#    
 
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

  >
     - layerName:  
        required: true  
        type: string  
        description: Name of the composite layer  
     - definition:  
        required: true  
        type: Array<Object>  
        description: Definitions of the layers  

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

  > 
     - templateString  
        required: true  
        type: Array<string>  
        description: Template strings  

  * Usage

  ```javascript
    canvas.title(html`<span style=font-size:20px;>TITLE</span>`); // Set sanitized html string as title
  ```

#  

  ### share
  Creates a new composed variable instance from multiple variables. This is required when we need to map multiple fields in a single axis. For example, we want to show minimum temperature and maximum temperature on y-axis, then we have to create a shared field.

  * Syntax

  ```javascript
   share(...measures)
  ```

  > 
     - measures  
        required: true  
        type: string  
        description: Measure names  

  * Usage

  ```javascript
   const { share } = muze.Operators;
   const sharedField = share('maxTemp', 'minTemp'); // Return a variable instance from maxTemp and minTemp variables
   canvas.rows([sharedField])
    .columns(['date'])
    .mount('#chart');
  ```
</details>

<details>
  <summary><b>Configuration</b></summary><br>

 <blockquote>
  <details>
    <summary><b><i>Headers</i></b></summary>

  ### rows

  > 
     - headers   
        type: Object { show: show, position: position, fields: fields }  
        description: Configuration of the row header. Here row header means the name of the row fields  

  > 
     - show   
        type: string  
        description: Shows or hides the label  
     - position   
        type: string  
        description: Whether to show the header on top or bottom. Supported values: 'top', 'bottom'  
     - fields   
        type: Object  
        description: Field level row header configuration. All parameters which are supported in root row headers config 
                     are supported in field level config 

  * Usage

  ```javascript
   canvas.config({
     rows: {
       headers: {
          show: true,
          position: "bottom",
       },
     },
   });
  ```
 
  #

  ### columns

  > 
     - headers   
        type: Object { show: show, position: position, fields: fields, formatter: formatter, align: align }  
        description: Configuration of the column header. Here column header means the name of the column fields  

  > 
     - show   
        type: string  
        description: Shows or hides the label  
     - position   
        type: string  
        description: Whether to show the header on top or bottom. Supported values: 'top', 'bottom'  
     - fields   
        type: Object  
        description: Field level column header configuration. All parameters which are supported in root column headers config 
                     are supported in field level config  
     - formatter   
        type: Function (fields)  
        description: Formats the column header  
     - align   
        type: string  
        description: Aligns the column header. Supported values are left, right, center 

  > 
     - fields   
        type: Array<string>  
        description: Array of field names   

  * Usage

  ```javascript
   canvas.config({
     columns: {
       headers: {
         show: false,
       },
     },
   });
  ```
     
  </details>

  <details>
    <summary><b><i>Totals</i></b></summary>
  </details>

 </blockquote>  
</details>

<details>
  <summary><b>Action Model</b></summary><br>

ActionModel is responsible for registering physical, behavioural actions, side effects and the mapping between them.

To get access to ActionModel,
```javascript
 const ActionModel = muze.ActionModel;
 ActionModel.registerPhysicalBehaviouralMap({..}); 
```

#
  
  ### for
  Takes an array of canvas instances on which further actions will be performed like registering actions, side effects or enabling interactivity between them.

  * Syntax

  ```javascript
   for(...canvases)
  ```

  > 
     - canvases  
        required: true  
        type: Canvas  
        description: Instance of canvas on which actions will be performed  

  * Usage

  ```javascript
   const ActionModel = muze.ActionModel;
   // for method attaches the canvases in action model where registration of actions and side effects is done
   ActionModel.for(canvases)
     .registerSideEffects(...sideEffects); 
  ```

#
  
  ### enableCrossInteractivity
  By default cross interactivity is disabled between multiple canvases. This method enables cross interaction between the canvases so that any action happening in one canvas gets dispatched on other canvases as well. An optional object can also be passed which is used to configure the cross interactions between canvases.

  * Syntax

  ```javascript
   enableCrossInteractivity(crossInteractionConfig?: object)
  ```

  * Usage

  ```javascript
   const ActionModel = muze.ActionModel;
   ActionModel.for(canvas1, canvas2).enableCrossInteractivity();
  ```

#
  
  ### registerPhysicalActions
  Registers physical actions on the canvases. It takes an object with key as the name of action and value having the definition of the action.

  * Syntax

  ```javascript
   registerPhysicalActions(physicalAction)
  ```

  > 
     - physicalAction  
        required: true  
        type: Object { <ACTION_NAME>: PhysicalActionType}  
        description: Names of physical actions and their definitions  

  > 
     - <ACTION_NAME>   
        type: PhysicalActionType  
        description: Function which attaches some event listeners on the target dom element  

  > 
     - PhysicalActionType  
        type: Function (firebolt)  
        returns: PhysicalActionFn  

  > Returns a function which attaches event listeners on dom elements and triggers a physical action with a payload and name of the physical action  

  > 
     - firebolt  
        type: UnitFirebolt  
        description: Instance of firebolt of visual unit  

  > 
     - PhysicalActionFn  
        type: Function (targetElement)  

  > 
     - targetElement  
        type: D3Selection  
        description: d3 selection of visual unit root container  

  * Usage

  ```javascript
   const utils = muze.utils;
   const hoverAction = (firebolt) => (targetElement) => {
     targetElement.on('mousemove', function (args) {
       const context = firebolt.context;
       const event = utils.getEvent();
       // Get the x and y position relative to the dom container of the visual unit
       // where the dom event has occured.
       const pos = utils.getClientPoint(context.getDrawingContext().svgContainer, event);
       // Get the data of the plot nearest to the x and y position
       const payload = firebolt.getPayloadFromEvent(ACTION_NAMES.HOVER, pos, {
         data: args,
         event,
       });
       // Trigger a physical action with it's name and payload
       firebolt.triggerPhysicalAction('hover', payload);
     });
   };
   ActionModel.for(canvas)
     .registerPhysicalActions({
         hover: hoverAction
     });
  ```

#
  
  ### registerPhysicalBehaviouralMap
  Registers the mapping of physical and behavioural actions. This mapping is used to establish which behavioural actions should be dispatched on trigger of any physical actions.

  * Syntax

  ```javascript
   registerPhysicalBehaviouralMap(map)
  ```

  > 
     - map  
        required: true
        type: Object  
        description: An object having keys as name of the physical action and value as an object which specifies the name of the behaviours  

  * Usage

  ```javascript
   ActionModel.registerPhysicalBehaviouralMap({
     ctrlClick: {
       behaviours: ['select']
       touch: false // An optional attribute which tells if it is needed to be registered
         // on touch devices or not. By default it is true
     }
   });
  ```

#
  
  ### registerBehaviouralActions
  Registers behavioural actions on the canvases. It takes definitions of the behavioural actions and registers them on the canvases. Every behavioural action must inherit the GenericBehaviour or VolatileBehaviour or PersistentBehaviour class.

  * Syntax

  ```javascript
   registerBehaviouralActions(...actions)
  ```

  > 
     - actions  
        required: true
        type: GenericBehaviour  
        description: Behaviour class definition  

  > GenericBehaviour
>   This is an abstract class which takes payload and creates the entry and exit set. Any new behaviour class should inherit this class or VolatileBehaviour or PersistentBehaviour class. 

  * Usage

  ```javascript
   ActionModel.for(canvas).registerBehaviouralActions(
    class SingleSelectBehaviour extends GenericBehaviour {
       static formalName() {
         return "singleSelect";
       }
       setSelectionSet(addSet, selectionSet) {
         if (addSet === null || !addSet.length) {
            selectionSet.reset();
         } else {
            selectionSet.reset();
            selectionSet.add(addSet);
         }
       }
   });
  ```

#
  
  ### registerSideEffects
  Registers the side effects on the registered canvases. It takes definitions of side effects and registers them on the canvases.

  * Syntax

  ```javascript
   registerSideEffects(...sideEffects)
  ```

  * Usage

  ```javascript
   const canvas = env.canvas();
   muze.ActionModel.for(canvas).registerSideEffects(
      class StrokeSideEffect extends SurrogateSideEffect {
         static formalName() {
            return "stroke-effect";
         }
         apply(selectionSet) {
            const { completeSet, mergedExit, mergedEnter } = selectionSet;
            const context = this.firebolt.context;
            const layers = context.layers();
            layers.forEach((layer) => {
              const enterElements = layer.getPlotElementsFromSet(
                 mergedEnter.uids
              );
              const exitElements = layer.getPlotElementsFromSet(
                 mergedExit.uids
              );
            });
         }
         static target() {
            return "visual-unit";
         }
      }
   );
  ```

#
  
  ### dissociateBehaviour
  Breaks the link between behavioural actions and physical actions. It takes an array of behavioural action and it's physical action.

  * Syntax

  ```javascript
   dissociateBehaviour(...maps)
  ```

  * Usage

  ```javascript
   ActionModel.for(canvas).dissociateBehaviour(
     ["select", "click"],
     ["highlight", "hover"]
   );
  ```
</details>

<details>
  <summary><b>Firebolt</b></summary><br>

Firebolt is responsible for dispatching behavioural actions when physical actions trigger like mouseclick, mouseover, etc. It also stores the entry and exit set of every behavioural action.

#
  
  ### dispatchBehaviour
  Dispatches a behavioural action with a payload. It takes the name of the behavioural action and a payload object which contains the criteria and an optional array of side effects which determines what side effects are going to be shown in the canvas. Dispatching a behavioural action also triggers propagation in the DataModel graph.

  * Syntax

  ```javascript
   dispatchBehaviour(behaviour, payload)
  ```

  >
     - behaviour:
        required: true
        type: string
        description: Name of the behavioural action  
     - payload:
        required: true
        type: Object { criteria: criteria, sideEffects: sideEffects }
        description: Contains information about the identifiers which will be propagated and what side effects will be shown in canvas

  >
     - criteria:
        required: true
        type: Object | Array
        description: Contains values of dimensions and range of measures    
     - sideEffects:
        required: false
        type: Array
        description: Side effects that will be shown in canvas  

  * Usage

  ```javascript
   // Get the firebolt instance of the canvas
   const firebolt = canvas.firebolt();
   // Dispatch a select behaviour
   firebolt.dispatchBehaviour('brush', {
     // Selects all the rows with Acceleration having range between 12 and 14
     criteria: {
       range: {
         Acceleration: [12, 14]
       }
     }
   });

   // Or it can also be passed an array of side effects in the payload
   // Dispatch a select behaviour with only tooltip as side effect
   firebolt.dispatchBehaviour('select', {
     criteria: {
       dimensions: {
         Cylinders: ['5']
       }
     },
     sideEffects: ['tooltip']
   });
  ```

  > dispatchBehaviour returns an instance of firebolt
</details>
