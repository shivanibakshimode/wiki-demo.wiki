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

- Syntax

```javascript
canvas();
```

- Usage

```javascript
const canvas = env.canvas(); // Return a canvas instance
```

#

### data

Gets or sets a DataModel instance in the environment

- Syntax

When used as a setter,

```javascript
data(data);
```

>

     - data
        required: true
        type: DataModel

When used as a getter,

```javascript
data();
```

- Usage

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

- Syntax

When used as a setter,

```javascript
width(width);
```

>

     - width
        required: true
        type: number

When used as a getter,

```javascript
width();
```

- Usage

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

- Syntax

When used as a setter,

```javascript
height(height);
```

>

     - height
        required: true
        type: number

When used as a getter,

```javascript
height();
```

- Usage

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

- Syntax

When used as a setter,

```javascript
minUnitWidth(mintUnitWidth);
```

>

     - minUnitWidth
        required: true
        type: number
        default: 150
        description: Minimum width of each visual unit

When used as a getter,

```javascript
minUnitWidth();
```

- Usage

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

- Syntax

When used as a setter,

```javascript
minUnitHeight(minUnitHeight);
```

>

     - minUnitHeight
        required: true
        type: number
        default: 150
        description: Minimum height of each visual unit

When used as a getter,

```javascript
minUnitHeight();
```

- Usage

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

- Syntax

When used as a setter,

```javascript
config(config);
```

When used as a getter,

```javascript
config();
```

- Usage

When used as a setter,

```javascript
// Set the config for the environment
env.config({
  showHeaders: true,
  axes: {
    x: {
      show: false,
    },
  },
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

- Syntax

When used as a setter,

```javascript
rows(fieldsArr);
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
        - field
           required: true
           type: string
           description: Name of the field
        - as
           required: false
           type: string
           description: Determines the scale type to be used for this field. Supported values are discrete and continuous

When used as a getter,

```javascript
rows();
```

- Usage

When used as a setter,

```javascript
canvas.rows(["Acceleration"]); // Set rows of type Array<string>
// or
canvas.rows([{ field: "Quantity", as: "continuous" }]); // Set rows of type Array<fieldInf>
```

> Alternatively, a nested array can also be passed in arguments which will contain two arrays. First array of fields will be used for creating the left facets and axis and the second array will be used for creating the right facets and axis.
>
> ```javascript
> canvas.rows([["Horsepower"], ["Acceleration"]]); // Dual y-axis with horsepower in the left and acceleration in the right
> ```

When used as a getter,

```javascript
const rows = canvas.rows(); // Get rows
```

#

### columns

Gets or sets an array of fields which will be used to create the top and bottom facets and axis.

- Syntax

When used as a setter,

```javascript
columns(fieldsArr);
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
        - field
           required: true
           type: string
           description: Name of the field
        - as
           required: false
           type: string
           description: Determines the scale type to be used for this field. Supported values are discrete and continuous

When used as a getter,

```javascript
columns();
```

- Usage

When used as a setter,

```javascript
canvas.columns(["Horsepower"]); // Set columns of type Array<string>
// or
canvas.columns([{ field: "Region", as: "discrete" }]); // Set columns of type Array<fieldInf>
```

> Alternatively, a nested array can also be passed in arguments which will contain two arrays. First array of fields will be used for creating the left facets and axis and the second array will be used for creating the right facets and axis.
>
> ```javascript
> canvas.columns([["Year"], ["Year"]]); // Set year field in the top and bottom axis
> ```

When used as a getter,

```javascript
const columns = canvas.columns(); // Get columns
```

#

### color

Gets or sets a field in the canvas which will be used to derive the color of the data plots with respect to the value. Setting color automatically creates a legend in the chart.

- Syntax

When used as a setter,

```javascript
color(colorField);
```

>

     - colorField
        required: true
        type: string
        description: Name of the field used to derive the color of the data plots

When used as a getter,

```javascript
color();
```

When passed an object instead of the name of the color field. You can set additional properties like range, step in this object.

```javascript
color(colorConfig);
```

>

     - colorConfig
        required: true
        type: Object { field: field, as: as, range: range, step: step, stops: stops, domain: domain }
        description: Object containing the name of the color field and other configurations
        - field
           required: true
           type: string
           description: Name of the color field
        - as
           required: false
           type: string
           description: Determines the scale type. Can be discrete/continuous
        - range
           required: false
           type: Array<string> | string
           description: An array of color strings or name of the color scheme present in Muze
        - step
           required: false
           type: boolean
           default: false
           description: Creates a step legend
        - stops
           required: false
           type: number
           default: 5
           description: Number of stops. This is only valid when step is true
        - domain
           required: false
           type: Array<number>
           description: If specified, it overrides the default color domain which is calculated from the original values in the datamodel

- Usage

When used as a setter,

```javascript
canvas.color("Origin"); // Set canvas color
```

When used as a getter,

```javascript
const color = canvas.color(); // Get canvas color
```

When passed an object,

```javascript
// Set canvas color by passing an object with field and step
canvas.color({
  field: "Acceleration",
  step: true,
});
```

#

### size

Gets or sets a field in the canvas which will be used to derive the size of the plots with respect to the data value. Setting a size field automatically creates a size legend in canvas.

- Syntax

When used as a setter,

```javascript
size(sizeField);
```

>

     - sizeField
        required: true
        type: string
        description: Name of size field

When used as a getter,

```javascript
size();
```

When passed an object containing the name of the field and other configurations like stops and step,

```javascript
size(sizeConfig);
```

>

     - sizeConfig
        required: true
        type: Object { field: field, as: as, range: range, domain: domain }
        description: Size field configuration
        - field
           required: true
           type: string
           description: Name of the size field
        - as
           required: false
           type: string
           description: Determines the scale type. Can be discrete/continuous
        - range
           required: false
           type: Array<number>
           description: An array of size values
        - domain
           required: false
           type: Array<number>
           description: If specified, it overrides the default size domain which is calculated from the original values in the datamodel

- Usage

When used as a setter,

```javascript
canvas.size("Origin"); // Set canvas size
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

- Syntax

When used as a setter,

```javascript
shape(shapeField);
```

>

     - shapeField
        required: true
        type: string
        description: Name of the shape field

When used as a getter,

```javascript
shape();
```

- Usage

When used as a setter,

```javascript
canvas.shape("Origin"); // Set the canvas shape
```

When used as a getter,

```javascript
const shape = canvas.shape(); // Get the canvas shape
```

#

### detail

Gets or sets an array of fields which increases the level of detail in the chart. For example, if we plot a measure in x-axis vs a measure in y-axis, then only one point will be shown in the chart as there are no dimensional values. Adding dimensions in the detail fields will increase the granularity of the data which will be displayed in the chart whereas adding measures in detail field will not affect the granularity of the data but they will be shown in the tooltip of the chart.

- Syntax

When used as a setter,

```javascript
detail(fieldArr);
```

>

     - fieldArr
        required: true
        type: Array<string>
        description: Array of field names

When used as a getter,

```javascript
detail();
```

- Usage

When used as a setter,

```javascript
canvas.detail(["Acceleration"]); // Set detail
```

When used as a getter,

```javascript
const detail = canvas.detail(); // Get array of detail fields present in the canvas
```

#

### layers

Gets or sets an array of layer definitions in the canvas which will be used to create various layers in the canvas. If an empty array is passed in arguments, then it disposes the previous layers and renders a default layer based on the type of fields provided in rows and columns.

- Syntax

When used as a setter,

```javascript
layers(layerDefinitions);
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
        - mark
           required: true
           type: string
           description: Mark type of layer
        - encoding
           required: false
           type: Object
           description: Encoding configuration of layer
        - className
           required: false
           type: string
           description: Custom class name which will be applied to the dom element of layer
        - transform
           required: false
           type: Object { type: type }
           default: {
             type: 'identity'
           }
           description: Transform configuration of layer. Depending on the transform type, a grouped or stacked chart is created
           - type
              required: false
              type: string
              description: Type of transform

When used as a getter,

```javascript
layers();
```

- Usage

When used as a setter,

```javascript
// Set layers
canvas.layers([
  {
    mark: "bar",
    encoding: {
      y: "Acceleration",
    },
  },
  {
    mark: "line",
    encoding: {
      y: "Horsepower",
    },
  },
]);
```

When used as a getter,

```javascript
const layers = canvas.layers(); // Get an array of layer definitions
```

#

### mount

Gets or sets the mount point where the canvas will be rendered. Mount point can be a dom node or a css selector like `#chart-container` or `.chart-container`.

- Syntax

When used as a setter,

```javascript
mount(domElement);
```

>

     - domElement
        required: true
        type: HTMLElement | CSSSelector
        description: Raw dom node or an id or class of the dom node

When used as a getter,

```javascript
mount();
```

- Usage

When used as a setter,

```javascript
canvas.mount("#chart");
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

- Syntax

When used as a setter,

```javascript
config(config);
```

> For detailed list of attributes of all configurations, see [Configuration](/shivanibakshimode/wiki-demo/wiki/api)

When used as a getter,

```javascript
config();
```

- Usage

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

- Syntax

When used as a setter,

```javascript
title(titleString, options);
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
title();
```

- Usage

When used as a setter,

```javascript
canvas.title("Chart title");
// or use html
canvas.title(html`<span style="color:blue;">Chart</span>Title<span></span>`);
```

When used as a getter,

```javascript
const title = canvas.title(); // Get title of the chart
```

#

### subtitle

Gets or sets the subtitle of the canvas.

- Syntax

When used as a setter,

```javascript
subtitle(subtitleString, options);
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
subtitle();
```

- Usage

When used as a setter,

```javascript
canvas.subtitle("Chart subtitle");
// or use html
canvas.subtitle(
  html`<span style="color:blue;">Chart</span>SubTitle<span></span>`
);
```

When used as a getter,

```javascript
const subtitle = canvas.subtitle(); // Get subtitle of the chart
```

#

### firebolt

Returns the firebolt instance of canvas.

- Syntax

```javascript
firebolt();
```

> For more details on firebolt, see [Firebolt](/shivanibakshimode/wiki-demo/wiki/api)

- Usage

```javascript
const firebolt = canvas.firebolt(); // Get firebolt instance
```

#

### transform

Sets data transformation methods for layers. It takes an object where each key is a unique name which can be referred in the layer definition's source property and the value is a function which takes a datamodel, applies some operations and returns a transformed datamodel. Layers can use the transformed datamodel to create a visualization.

- Syntax

```javascript
transform(transformObj);
```

>

     - transformObj
        required: true
        type: Object
        description: Data transform configuration

- Usage

```javascript
canvas
  .transform({
    // Create a named data source which can be used by layers
    // 'ds' passed in transform function is a DataStore instance created by Muze internally
    // It is a wrapper over DataModel with some additional utility functions
    weightChangeModel: (ds) => ds.groupBy([]),
  })
  .layers([
    {
      mark: "bar",
    },
    {
      mark: "text",
      // Set the name of the data source defined in transform in source property to
      // be used by this layer.
      source: "weightChangeModel",
    },
  ]);
```

#

### dispose

Disposes the canvas instance.

- Syntax

```javascript
dispose();
```

- Usage

```javascript
canvas.dispose();
```

</details>

<details>
  <summary><b>Layers</b></summary><br>

Layers can be configured using the following api,

```javascript
canvas.layers(layersArray);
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
        - backgroundColor:
           required: false
           type: string // Field name
           description: Background color configuration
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

- **textEncoding**

>

     - field
        type: string
        description: Sets the text encoding field of the texts
     - formatter
        required: false
        type: Function
        description: Returns the formatted value of the text
         - dataInfo:
            type: Object
            description: It contains the data info as follows: { formattedValue, rawValue, getRowData }
               formattedValue: The default formatted value.
               rawValue: The raw value of the text encoding field.
               getRowData: A function which returns the current data row in an object,
         - contextInfo
            type: Object
            description: It contains the context related info as follows: { context, dataPoint, dataPointIdx }
               context: The corressponding layer instance.
               dataPoint: The current point object.
               dataPointIdx: The index of the current point object.
     - labelPlacement
        type: Object
        description: Position of labels with respect to mark
        - anchor
           type: Array<string>
           description: Ordered list of possible locations of the labels. For example, ['top-outside', 'center']
                        will try to place the labels first at top-outside position then center else none.
                        Supported values are: outside-top, outside-right, outside-bottom, outside-left, inside-top,
                        inside-right, inside-bottom, inside-left
     - filter
        type: Function (filterFnType)
        description: Enables users to decide what text labels to show or what text labels to hide.
                     After this filter is called, the Voronoi algorithm is also applied
     - removeCollision
        type: boolean
        description: If removeCollision is true, then the voronoi or thinning will be applied otherwise it will not be applied

> If the filter function is used and if the removeCollision is true, the filter function will be applied first and then the voronoi will be applied on filtered texts but if removeCollision is false, then the filtered text labels will be finalized.

- **filterFnType**

>

     - dataInfo
        type: Object { rowData: rowData, rowId: rowId }
        description: It contains data-related info
        - rowData
           description: Contains all the field row data
        - rowId
           description: The row id
     - contextInfo
        type: Object { context: context, dm: dm }
        description: It contains context related info
        - context
           description: The layer instance
        - dm
           description: The layer data. Please dispose any created child datamodel from it

- **interactionConfig**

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

- **plotHighlighterConfig**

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

- **encodingValue**  
  This is a function which takes value of encoding and returns a new value. For example, if you want to shift the x position of the text by 10 pixels.

Syntax

```javascript
value: dataInfo, contextInfo;
```

>

      - dataInfo:
        required: true
        type: dataInfo*
        description: Contains the data information of the mark
            It contains the data info as follows: { translatedValue, datum, datumIdx, groupData, groupIdx, layerData }
            translatedValue: The calculated value by Muze e.g. pixel or color value.
            datum: An object containing all the encoding's raw values.
            datumIdx: The index of datum in the group data array.
            groupData: The group data array.
            groupIdx: The group index in layer data.
            layerData: The layer data array.
      - contextInfo:
        required: true
        type: contextInfo*
        description: It contains the context-related info as follows: { context: layerInst, encoding: encodingName };
            context: The corressponding layer instance.
            encoding: The target encoding name e.g. color, x, y, etc.

Usage

```javascript
 canvas.layers([{
   // Bar layer definition
   mark: 'text',
   encoding: {
     x: {
      value: (dataInfo, contextInfo) => {
        return dataInfo.translatedValue + 20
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

- Syntax

```javascript
composeLayers(layerName, definition);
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

- Usage

```javascript
const layerFactory = muze.layerFactory;
layerFactory.composeLayers("tickPoint", [
  {
    name: "errorTick",
    mark: "tick",
    encoding: {
      y0: "tickPoint.encoding.lowerLimit",
      y: "tickPoint.encoding.upperLimit",
      x: "tickPoint.encoding.x",
      color: {
        value: () => "#4c8579",
      },
    },
    transform: {
      type: "identity",
    },
  },
  {
    name: "errorPoint",
    mark: "point",
    encoding: {
      y: "tickPoint.encoding.center",
      x: "tickPoint.encoding.x",
      color: {
        value: () => "red",
      },
    },
    transform: {
      type: "identity",
    },
  },
]);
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

- Syntax

```javascript
html`templateString`;
```

>

     - templateString
        required: true
        type: Array<string>
        description: Template strings

- Usage

```javascript
canvas.title(html`<span style="font-size:20px;">TITLE</span>`); // Set sanitized html string as title
```

#

### share

Creates a new composed variable instance from multiple variables. This is required when we need to map multiple fields in a single axis. For example, we want to show minimum temperature and maximum temperature on y-axis, then we have to create a shared field.

- Syntax

```javascript
share(...measures);
```

>

     - measures
        required: true
        type: string
        description: Measure names

- Usage

```javascript
const { share } = muze.Operators;
const sharedField = share("maxTemp", "minTemp"); // Return a variable instance from maxTemp and minTemp variables
canvas.rows([sharedField]).columns(["date"]).mount("#chart");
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

- Usage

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
            - dataInfo
               type: Object
               description: It contains the data info as following structure:
                  { fieldNames }
                  - fieldNames: An array of field names.
            - contextInfo
               type: Object
               description: It contains the context related info as following structure:
                  context: The corressponding column matrix instance.
        - align
           type: string
           description: Aligns the column header. Supported values are left, right, center

- Usage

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

### row or column totals

>

- rows/columns

  - totals
    type: Object { grandTotals: grandTotals, data: data }
    description: Totals Configuration
    - grandTotals
      required: false
      type: Object { enabled: enabled, text: text }
      - enabled
        type: boolean
        description: Enables the row/column grand totals
      - text
        type: string
        description: Row grand total label
      - splitTotal:
        type: Object
        description: When field is supplied in split totals, separate grand totals are rendered for each unique value of the field.
        - field
          type: string
          description: Name of the field by which the totals will be split.
        - text
          type: string
          description: Split total text that will be shown in the chart.
    - data
      required: false
      type: Object
      - dataModel
        type: dataModel
      - totalString
        type: string

- Usage

```javascript
canvas.config({
  rows: {
    totals: {
      grandTotals: {
        enabled: true,
      },
    },
  },
});
```

  </details>

  <details>
    <summary><b><i>Border</i></b></summary>

>

     - border
        required: false
        type: Object { style: style, color: color, width: width, showRowBorders: showRowBorders, showColBorders: showColBorders, showValueBorders: showValueBorders }
        description: Configures various aspects of chart border
        - style
           required: false
           type: string
           default: 'solid' ## other options { 'dashed', 'none' }
           description: Specifies border style
        - color
           required: false
           type: string
           default: '##5f5f5f'
           description: Specifies border color
        - width
           required: false
           type: number
           default: 1
           description: Specifies border width
        - showRowBorders
           required: false
           type: Object { borderParamValues }
           default: default of borderParamValues
           description: Specifies border row-matrix borders
           - borderParamValues
        - showColBorders
           required: false
           type: Object { borderParamValues }
           default: default of borderParamValues
           description: Specifies border column-matrix borders
           - borderParamValues
         - showValueBorders
           required: false
           type: Object { borderParamValues }
           default: default of borderParamValues
           description: Specifies border value-matrix borders
           - borderParamValues

borderParamValues

>

     - top
        required: false
        type: boolean
        default: true
        description: Specifies border top for subsequent matrix borders
     - bottom
        required: false
        type: boolean
        default: true
        description: Specifies border bottom for subsequent matrix borders
     - left
        required: false
        type: boolean
        default: true
        description: Specifies border left for subsequent matrix borders
     - right
        required: false
        type: boolean
        default: true
        description: Specifies border right for subsequent matrix borders

- Usage

```javascript
canvas.config({
  border: {
    showValueBorders: {
      left: false,
      bottom: false,
    },
  },
});
```

  </details>

  <details>
    <summary><b><i>Legend</i></b></summary>

>

     - legend
        required: false
        type: Object { position: position, color: color, shape: shape, size: size, backgroundColor: backgroundColor }
        description: Configures various aspects of legend
        - position
           required: false
           type: string
           default: 'right' ## other options : { 'top', 'left', 'bottom' }
           description: Specifies the position where legend will be rendered
        - color/shape/size // Configuration can be specified for color or shape or size
           required: false
           type: individualLegendConfig
           default: default of individualLegendConfig
           description: Specific configuration which applies to a particular type of legend only
        - backgroundColor
           required: false
           type: individualLegendConfig
           description: Specific configuration which applies to a legend with background color

individualLegendConfig

>

     - show
        required: false
        type: boolean
        default: true
        description: Configures whether to show or hide the legend
     - title
        required: false
        type: Object { show: show, text: text }
        description: Configuration to show/hide legend title
        - show
           required: false
           type: boolean
           default: true
           description: Configures whether to show or hide the legend title
        - text
           required: false
           type: string
           description: Title text for this legend
     - interaction
        type: interactionConfig
        description: Interaction configuration of legend
     - border
        required: false
        type: number
        default: 2
        description: The border width of the legend
     - borderColor
        required: false
        type: string
        default: "rgba(0,0,0,0)"
        description: The border color of the legend
     - padding
        required: false
        type: number
        default: 2
        description: The padding between every row of the legend
     - item
        - text
           - formatter
              required: false
              type: Function
              default: (dataInfo, contextInfo ) => val;
              description: A function which returns the formatted value that shows in the legend
               - dataInfo
                  type: Object
                  description: It contains the data info as following structure: { formattedValue, rawValue }
                     formattedValue: The default formatted value for current item.
                     rawValue: The raw value for current item stored in DataModel.
                     It will contain the raw range for step leged in array format i.e. [firstValue, secondValue].
               - contextInfo
                  type: Object
                  description: It contains the context related info as following structure:
                     { context, itemMeta, itemIndex, allItems, dataModel }
                     context: The corressponding legend instance.
                     itemMeta: The meta information of current item (if any).
                     itemIndex: The index of current item.
                     allItems: All items of the legend.
                     dataModel: A datamodel containing the legend data.
     - marker
        - text
           - formatter
               required: false
               type: Function
               default: (dataInfo, contextInfo) => val;
               description: A function which formats the value of the marker text passed in argument and returns it.
                           This is only available for gradient legend
                  - dataInfo
                     type: Object
                     description: It contains the data info as following structure: { formattedValue, rawValue }
                        formattedValue: The default formatted value for current marker label.
                        rawValue: The raw value for current marker label stored in DataModel.
                  - contextInfo
                     type: Object
                     description: It contains the context related info as following structure: { context, domain, dataModel }
                        context: The corressponding legend instance.
                        domain: The domain of the gradient legend.
                        dataModel: A datamodel containing the legend data.
     - domainRangeMap
        required: false
        description: A list of key-value pairs specifying the domain value and its associated legend item's color
        - <DOMAIN_VALUE>
            required: false
            type: string | undefined
            default: undefined
            description: A hexadecimal color code which controls the color used to represent the legend item for <DOMAIN_VALUE>
     - position
        required: false
        type: top | right | bottom | left
        default: right
        description: Configures where the legend should be placed around the visualization
     - fields
        required: false
        description: Field specific configuration for the field items shown in the legend
        - <FIELD_NAME>
           required: false
           description: Configuration specific to the <FIELD_NAME> field's legend item
           - title
              required: false
              type: Object { show: show, text: text }
              description: The title used to display the <FIELD_NAME> in the legend
              - show
                 required: false
                 type: boolean
                 default: true
                 description: Configures whether to show or hide the legend title
              - text
                 required: false
                 type: string
                 description: Title text for this legend
           - position
              required: false
              type: top | right | bottom | left
              default: right
              description: The position in which the <FIELD_NAME> field's legend will be displayed
           - show
              required: false
              type: boolean
              default: false
              description: Controls whether the legend for <FIELD_NAME> will be shown or not
           - item 
              - text
                 required: false
                 description: Controls the display of the text for the <FIELD_NAME> legend
                 - formatter
                   required: false
                   type: Function
                   default: (value, domain, dataModelInstance) => val;
                   description: A function which is invoked for each domain value of the <FIELD_NAME> field. Its return value controls the text
                                displayed for each domain value's legend item. The function is provided with a domain value, an array of all the
                                domain values of the <FIELD_NAME> field and the associated DataModel instance
           - repeatRange
              required: false
              type: boolean
              default: false
              description: Specifies whether to repeat or linearly distribute the color range over the legend items
           - splitBy
              required: false
              type: Object { field: field, values: values }
              description: This field creates separate legends
              - field
                 type: string
                 description: Name of the field to be split by
              - values
                 type: Object
                 description: Configuration for the separate color legends
           - ordering
              required: false
              description: Specifies how the legend items should be ordered for the <FIELD_NAME> field's legend
              - type
                 required: false
                 type: natural | alphabetical | field | custom
                 default: natural
                 description: Specifies what kind of comparison should be used to order the legend items
              - direction
                 required: false
                 type: asc | desc
                 default: asc
                 description: Specifies whether the legend items should be arranged in ascending or descending order after comparison
              - field
                 required: false
                 description: Only used when the ordering type is "field". Allows specifying the field and aggregation function which should
                              be used to order the legend items of the <FIELD_NAME> field's legend
                 - name
                    required: true
                    type: string
                    description: The name of the field whose values will be used when ordering the legend items for <FIELD_NAME>
                 - aggregation
                    required: true
                    type: sum | min | max | avg | count | std
                    description: The name of the aggregation function which will be used when ordering the legend items for <FIELD_NAME>
              - custom
                 required: false
                 type: string[]
                 default: []
                 description: Only used when the ordering type is "custom". Allows specifying an array of domain values which will
                              be used when ordering the legend items of <FIELD_NAME>

> Along with other fields, splitBy can be used with two unique field names, namely, MeasureNames and MeasureValues which can be specified as follows:
>
> ```javascript
>  legend: {
>   color: {
>     fields: {
>       MeasureValues: {
>        splitBy: {
>         field: 'MeasureNames',
>         // Configure the separate color legends.
>         values: {
>          Sales: {
>           range: 'category10'
>          },
>          Quantity: {
>           show: false,
>           range: 'category10'
>          },
>         }
>        }
>       }
>     }
>   }
>  }
> ```

interactionConfig

>

     - <SOURCE_BEHAVIOUR_NAME>
        type: Object { target: target, sideEffects: sideEffects }
        - target
           type: Object { layer: layer }
           description: Configures interactions for target components when behavioural action <SOURCE_BEHAVIOUR_NAME>
                        is triggered on the legend
           - layer
              type: Object { <TARGET_BEHAVIOUR_NAME>: <TARGET_BEHAVIOUR_NAME> }
              - <TARGET_BEHAVIOUR_NAME>
                 - sideEffects
                    type: Object { plot-highlighter: plot-highlighter }
                    - plot-highlighter
                       type: plotHighlighterConfig
                       description: Side Effect configuration
        - sideEffects
           type: Object { legend-highlighter: legend-highlighter }
           description: Applies side effects on legend when <SOURCE_BEHAVIOUR_NAME> is triggered in legend
           - legend-highlighter
              type: legendHighlighterConfig
              description: Side Effect configuration

legendHighlighterConfig

>

     - enabled
        type: boolean
        description: Enables or disables the side effect
     - rules
        type: Array<Object>
        description: Array of rules
        - target
           type: string
           description: Sets the target set where the styles will be applied. Supported values are entrySet and exitSet
        - className
           type: string
           description: Sets a classname on legend items

- Usage

```javascript
canvas.config({
  legend: {
    position: "right",
    color: {
      item: {
        text: {
          formatter: (dataInfo) => {
            return `${dataInfo.formattedValue}formatted text`;
          }
        },
      },
    },
  },
});
```

  </details>

  <details>
    <summary><b><i>Facets</i></b></summary>
 
  ### rows / columns

>

     - facets
        type: Object
        description: Row/column facet configuration
        - show
           type: boolean
           description: Whether to show row facets or not
        - formatter
           type: Function
           description: Formats the facet values
            - dataInfo
               type: Object
               description: It contains the data info as follows: { formattedValue, rawValue }
                  formattedValue: The default formatted value for current facet label.
                  rawValue: The raw value for current facet label stored in DataModel.
            - contextInfo
               type: Object
               description: It contains the context related info as follows: { fieldName, dateTimeFormatter, dataModel }
                  fieldName: The corressponding facet field name.
                  dateTimeFormatter(timestamp, format): A helper function to format temporal data
                     which accepts a timestamp and a format string and it returns the formatted value.
                  dataModel: The corressponding datamodel.
        - className
           type: string
           description: Class name to be set on the facet value dom element
        - labels
           type: Object
           description: Label configuration
           - align
              type: string
              description: Specifies the text alignment of the facet value
        - fields
           type: Object
           description: Field level facet config. Object having key as the  name of the field and value as the facet configuration of that
                        field. All configuration parameters which are supported in root row facet config are supported in field level config
           - ordering: facetOrderConfig

facetOrderConfig

>

     - type
        type: string
        description: Type of sorting. Supported values are natural, alphabetical, field, custom and nested
     - direction
        type: string
        description: Determines the direction in which facet values will be sorted. Supported values are asc, desc
     - field
        type: Object
        description: Sorts the field with respect to another field
        - name
           type: string
           description: Name of the field
        - aggregation
           type: string
           description: Aggregation function. sum | avg | max | min
     - values
        type: Array<string | number>
        description: Custom order of facet values
     - nested
        required: false
        description: Sorts the facets of the field with respect to another field by applying the sort to each facet independent of other
                     facets at the same level
        - filters
           required: false
           type: Array<FieldInfo>
           default: []
           description: An ordered list of facet field names and values to narrow down the exact unit to which the sorting will be applied
           - FieldInfo
               type: Object
               - field:
                  type: string
                  description: name of the field
               - value:
                  type: string
                  description: value of the field
        - field
           required: true
           description: The field by which to sort and the aggregation function to apply onto it
           - name
              required: true
              type: string
              description: Name of the field
           - aggregation
              required: true
              type: sum | min | max | avg | count | std
              description: The aggregation function to be applied to the field

- Usage

```javascript
canvas.config({
  rows: {
    facets: {
      show: true,
      labels: {
        align: "left",
      },
      className: "abc-rows",
    },
  },
});
```

  </details>

  <details>
    <summary><b><i>GridLine</i></b></summary>

>

     - gridlines
        required: false
        type: Object
        description: Configuration of horizontal and vertical gridlines
        - x
           required: false
           type: Object
           description: Configuration to show vertical grid lines
           - show
              required: false
              type: boolean
              default: false
              description: If value is false, it will hide the x-gridlines
        - y
           required: false
           type: Object
           description: Configuration to show horizontal grid lines
           - show
              required: false
              type: boolean
              default: true
              description: If value is false, it will hide the y-gridlines
        - color
           required: false
           type: string
           default: '#f3f3f3'
           description: One can change the default gridline color
        - show
           required: false
           type: boolean
           default: true
           description: Shows or hides all gridlines on the canvas
        - zeroLineColor
            required: false
            type: string
            default: '#b6b6b6'
            description: Color of the grid line having zero value in continuous axis.

- Usage

```javascript
canvas.config({
  gridLines: {
    x: {
      show: true,
    },
  },
});
```

  </details>

  <details>
    <summary><b><i>GridBand</i></b></summary>
   
  > 
     - gridBands   
        required: false  
        type: Object  
        description: Axis-wise gridband configuration  
        - x  
           required: false  
           type: Object  
           description: Configuration to show vertical grid bands  
           - show  
              required: false  
              type: boolean  
              default: false  
              description: If value is false, it will hide the x-gridbands  
        - y  
           required: false  
           type: Object  
           description: Configuration to show horizontal grid bands  
           - show  
              required: false  
              type: boolean  
              default: true  
              description: If value is false, it will hide the y-gridbands  
  
  * Usage

```javascript
canvas.config({
  gridBands: {
    x: {
      show: true,
    },
  },
});
```

  </details>

  <details>
    <summary><b><i>Interactions</i></b></summary>
  
  > 
     - interaction   
        type: Object  
        description: Configuration of interaction side-effects and behaviours  
        - tooltip  
           type: tooltipConfig  
           description: Tooltip Configuration

tooltipConfig

>

     - mode
        required: false
        type: string
        default: consolidated // Supports consolidated, fragmented
        description: Whether data should be shown in a consolidated or fragmented form.
                     If mode is fragmented, then separate tooltips are shown for each plot element
     - fields
        required: false
        type: Array
        description: Array of fields which will be shown in tooltip
     - formatter
        required: false
        type: Function
        description: Returns a formatted content which will be shown in tooltip
         - dataInfo
            It contains the data info as follows: { dataModel }
               dataModel: A DataModel instance representing the current tooltip data.
                         It contains all fields data, including those fields which are not being used in the chart.
         - contextInfo
            It contains the context related info as follows: { context, metaInfo }
                  context
                     type: Object
                     description: Contains payload and data information = {
                        data: DataStore,
                        layers: [LayerInstance, ...],
                        payload,
                        retinalFields,
                        selectionSet,
                        targetLayer: Target Layer instance
                     }
                  metaInfo
                     type: Object

  </details>
  
  <details>
    <summary><b><i>Axis</i></b></summary>

>

     - axes
        required: false
        type: Object
        description: Configures various aspects of axis
        - x/y (for both x or y)
           required: false
           type: Object
           description: Configures a certain axis (x or y)
           - name
              required: false
              type: string
              description: Custom axis name
           - show
              required: false
              type: boolean
              default: true
              description: Show/hide the axis
           - showAxisName
              required: false
              type: boolean
              default: true
              description: Show/hide the axis name
           - axisNamePadding
              required: false
              type: number
              default: 7
              description: Padding between the axis name and the ticks
           - padding
              required: false
              type: number
              default: 0.3
              description: Padding between the ticks of the axis between 0-1
           - showInnerTicks
              required: false
              type: boolean
              default: true
              description: Show/hide the ticks
           - numberOfTicks
              required: false
              type: number
              description: Number of ticks for an axis, number passed is a hint, not an upper bound on the number of returned ticks
           - tickFormat
              required: false
              type: Function
              default: (dataInfo, contextInfo) => `$${dataInfo.formattedValue}`
              description: Format each tick label for an axis.
               - dataInfo
                  type: Object
                  description: It contains the data info as follows: { formattedValue, rawValue }
                        formattedValue: The default formatted value for current tick.
                        rawValue: The raw value for current tick stored in DataModel.
               - contextInfo
                  type: Object
                  description: It contains the context related info as follows: { context, tickIndex, allRawTicks }
                        context: The corressponding axis instance.
                        tickIndex: The index of the current tick.
                        allRawTicks: All the tick values in raw format.

           - tickInterval
               type: Object { step: step, multiplier: multiplier }
               description: Custom tick interval
               - step
                  type: string
                  description: The base interval. Example: "year", "month", "day", "week", etc
               - multiplier
                  type: number
                  description: The multiplier of the base interval. Example: every 3 days
           - labels
              required: false
              type: Object
              default: { rotation: 0 }
              description: Axis label configuration
              - rotation
                 type: boolean
                 description: Rotation angle of axis labels (-180 to 180)
           - alignZeroLine
              type: boolean
              default: true
              description: When dual axis is rendered, muze aligns the zero line of both the axis
           - domain
              type: Array<Number | null>
              description: Sets the minimum and maximum domain value for the axis. When null is present, muze sets the minimum/maximum
                           domain value from the data
           - interpolator
              type: string
              description: Scale type of the axis. Only works for continuous axis. Supported values are linear, log and pow
           - fields
              type: Object
              description: Field level axis configuration
              - <FIELD_NAME>
                 type: string
                 description: All configuration parameters from root axis config are supported here
                 - ordering: axisOrderConfig
           - compact
              type: boolean
              description: Option to allow users to see more of a visualization without scrolling by squeezing
                           the dimensions of the axes in faceted and non-faceted scenarios

axisOrderConfig

>

     - type
        type: string
        description: Type of sorting. Supported values are natural, alphabetical, field, custom
     - direction
        type: string
        description: Determines the direction in which domain will be sorted. Supported values are asc, desc
     - field
        type: Object
        description: Sorts the field with respect to another field
        - name
           type: string
           description: Name of the field
        - aggregation
           type: string
           description: Aggregation function. sum | avg | max | min
     - values
        type: Array<string | number>
        description: Custom domain order

- Usage

```javascript
// tickFormat
canvas.config({
  axes: {
    x: {
      tickFormat: (dataInfo) => {
        const m = moment(new Date(dataInfo.rawValue));
        return m.format("MMM Mo YYYY");
      },
    },
  },
});

// tickInterval
canvas.config({
  axes: {
    x: {
      tickInterval: {
        step: "day",
        multiplier: 3,
      },
    },
  },
});
```

  </details>

  <details>
    <summary><b><i>ScrollBar</i></b></summary>

>

     - scrollBar
        required: false
        type: Object
        description: Configures various aspects of chart scrollBar
        - vertical
           required: false
           type: Object
           - align
              required: true
              type: string
              default: right ## other option: left
              description: Specifies the position of the vertical scrollbar
        - horizontal
           required: false
           type: Object
           - align
              required: true
              type: string
              default: bottom ## other option: top
              description: Specifies the position of the horizontal scrollbar
        - thickness
           required: false
           type: number
           default: 10
           description: Controls thickness of the scrollbar
        - speed
           required: false
           type: number
           default: 2
           description: Controls the speed of the scrollbar

- Usage

```javascript
canvas.config({
  scrollBar: {
    thickness: 6,
    vertical: {
      align: "left",
    },
  },
});
```

  </details>

  <details>
    <summary><b><i>Sorting Direct Manipulation</i></b></summary>

>

- axes
  - x/y:
    - enableDirectSort
      type: boolean
      description: This enables or disables direct sort manipulation for axis
- rows
  - headers:
    - enableDirectSort
      type: boolean
      description: This enables or disables direct sort manipulation for axis

**Sorting by row header values**

- Syntax

```javascript
 canvas.config({
   rows: {
     headers: {
       interaction: {
         directSortSelect: {
           sideEffects: {
             'toggle-sort-dropdown': {
                hook: (target, action) => void
             }
           }
         }
       }
     }
   }
 });
```

The hook function will be called when the user clicks on any of the options in the sorting context menu. It consists of the following parameters:

1.  target
    ```javascript
    type target = {
      field: string, // Field name of the row header
      value: string, // Field value. In case of row header field name and value will be same
    };
    ```
2.  action  
    It can contain one of the following three values: `sortAscending`, `sortDescending` and `clearSort`

- Usage

```javascript
canvas
  .columns([["Category", "Sub-Category"]])
  .rows([["Ship Mode", "Segment"]])
  .layers([
    {
      mark: "text",
      encoding: {
        text: "Sales",
      },
    },
  ])
  .config({
    rows: {
      headers: {
        show: true,
        interaction: {
          directSortSelect: {
            sideEffects: {
              "toggle-sort-dropdown": {
                hook: (target, action) => {
                  // Update the canvas with the new sorting configuration
                  canvas.config({
                    rows: {
                      facets: {
                        fields: {
                          [target.value]: {
                            ordering:
                              action === "clearSort"
                                ? null
                                : {
                                    type: "alphabetical",
                                    direction:
                                      action === "sortAscending"
                                        ? "asc"
                                        : "desc",
                                  },
                          },
                        },
                      },
                    },
                  });
                },
              },
            },
          },
        },
      },
    },
  });
```

![Sort by row header value](https://codaio.imgix.net/docs/yOMIfy8VBY/blobs/bl-hnOCXKEBac/4dc547b46f90c508dec5b4c673b3d0bd1e55aaaa19769b6b1a3156e501533af99230f0072b6cdf32e0d963aa6df3ab5b3479bc1ddbda8a716b721510bc60cec6b08efa12403890b965e141a5f8dcae2456f3f14bf2ab63b6ab9acbc1acac0a7fb1a5bfc6?auto=format%2Ccompress&fit=max)

#

**Sorting by the innermost pivot table values**

- Syntax

```javascript
 canvas.config({
   axes: {
     x/y: {
       interaction: {
         directSortSelect: {
           sideEffects: {
             'toggle-sort-dropdown': {
                hook: (target, action) => void
             }
           }
         }
       }
     }
   }
 });
```

The hook function consists of the following parameters:

1.  target

    ```javascript
     type target = {
        field: string, // Field name of the value where user clicked
        value: string  // Data value
        facetPath: Array<Facet> // The full facet path of the data value
     }

     type Facet = {
        field: string,
        value: string
     }
    ```

2.  action  
    It can contain one of the following three values: `sortAscending`, `sortDescending` and `clearSort`

- Usage

  - Sort by x-axis value

    ```javascript
    canvas
      .columns([["Category", "Sub-Category"]])
      .rows([["Ship Mode", "Segment"]])
      .layers([
        {
          mark: "text",
          encoding: {
            text: "Sales",
          },
        },
      ])
      .config({
        axes: {
          x: {
            interaction: {
              directSortSelect: {
                sideEffects: {
                  "toggle-sort-dropdown": {
                    hook: (target, action) => {
                      // Update the canvas with the new sorting configuration
                      canvas.config({
                        axes: {
                          y: {
                            fields: {
                              Segment: {
                                ordering:
                                  action === "clearSort"
                                    ? null
                                    : {
                                        type: "nested",
                                        direction:
                                          action === "sortAscending"
                                            ? "asc"
                                            : "desc",
                                        nested: {
                                          field: {
                                            name: "Sales",
                                          },
                                          filters: [
                                            ...target.facetPath,
                                            {
                                              field: target.field,
                                              value: target.value,
                                            },
                                          ],
                                        },
                                      },
                              },
                            },
                          },
                        },
                      });
                    },
                  },
                },
              },
            },
          },
        },
      });
    ```

![Sort by x-axis value](https://codaio.imgix.net/docs/yOMIfy8VBY/blobs/bl-6nO4OjuG5z/1aaaa24e5769d1648e23dd00472ad04778065c70534b705d4ad0d805f0c0d4380bf572aa52c6f8cf141a41881e4b05532c92b11394a14b061ab322ec8d43fe75523ba4921fb9f156216b10eed9d4a39915a3931a109830eb426387357c986e993a9837d1?auto=format%2Ccompress&fit=max)

- Sort by y-axis value

  ```javascript
  canvas
    .columns([["Category", "Sub-Category"]])
    .rows([["Ship Mode", "Segment"]])
    .layers([
      {
        mark: "text",
        encoding: {
          text: "Sales",
        },
      },
    ])
    .config({
      axes: {
        y: {
          interaction: {
            directSortSelect: {
              sideEffects: {
                "toggle-sort-dropdown": {
                  hook: (target, action) => {
                    // Update the canvas with the new sorting configuration
                    canvas.config({
                      axes: {
                        x: {
                          fields: {
                            "Sub-Category": {
                              ordering:
                                action === "clearSort"
                                  ? null
                                  : {
                                      type: "nested",
                                      direction:
                                        action === "sortAscending"
                                          ? "asc"
                                          : "desc",
                                      nested: {
                                        field: {
                                          name: "Sales",
                                        },
                                        filters: [
                                          ...target.facetPath,
                                          {
                                            field: target.field,
                                            value: target.value,
                                          },
                                        ],
                                      },
                                    },
                            },
                          },
                        },
                      },
                    });
                  },
                },
              },
            },
          },
        },
      },
    });
  ```

![Sort by y-axis value](https://codaio.imgix.net/docs/yOMIfy8VBY/blobs/bl-1jVWQNKlUd/50f4131468323aebf3c69c3ef52fb2dc01919b8f6fe74d08e8fd2d500ef17ae3abcb436f833f394113adb330217a249571151506d7d0fcaeb1a7cf8ef5be1fa5d86b323f04e90877984e4bca1830cee6cf35e63191d94e01d8eee97d88a025752a025552?auto=format%2Ccompress&fit=max)

- Sort by column grand total

  ```javascript
  canvas
    .columns([["Category", "Sub-Category"]])
    .rows([["Ship Mode", "Segment"]])
    .layers([
      {
        mark: "text",
        encoding: {
          text: "Sales",
        },
      },
    ])
    .config({
      columns: {
        totals: {
          grandTotals: {
            enabled: true,
          },
        },
      },
      axes: {
        y: {
          interaction: {
            directSortSelect: {
              sideEffects: {
                "toggle-sort-dropdown": {
                  hook: (target, action) => {
                    // Update the canvas with the new sorting configuration
                    canvas.config({
                      axes: {
                        x: {
                          fields: {
                            "Sub-Category": {
                              ordering:
                                action === "clearSort"
                                  ? null
                                  : {
                                      type: "nested",
                                      direction:
                                        action === "sortAscending"
                                          ? "asc"
                                          : "desc",
                                      nested: {
                                        field: {
                                          name: "Sales",
                                        },
                                        filters: [
                                          ...target.facetPath,
                                          {
                                            field: target.field,
                                            value: target.value,
                                          },
                                        ],
                                      },
                                    },
                            },
                          },
                        },
                      },
                    });
                  },
                },
              },
            },
          },
        },
      },
    });
  ```

![Sort by column grand total](https://codaio.imgix.net/docs/yOMIfy8VBY/blobs/bl-zJnVZvhWTz/babd65b30f90cd782419f4f4d1b44d904847ab4a8b3e351fdcdb787f55fe51c42d3980d1c8e6aa7f2db64c00d5ef1becf1cee5fba43c000f0ecbe63fd14f661baefb4cad1d5f66c4e17f84cf61b0563b2bdf78204e6074fb4e0bb233615d2112e2e5af1c?auto=format%2Ccompress&fit=max)

- Sort by row grand total

  ```javascript
  canvas
    .columns([["Category", "Sub-Category"]])
    .rows([["Ship Mode", "Segment"]])
    .layers([
      {
        mark: "text",
        encoding: {
          text: "Sales",
        },
      },
    ])
    .config({
      rows: {
        totals: {
          grandTotals: {
            enabled: true,
          },
        },
      },
      axes: {
        x: {
          interaction: {
            directSortSelect: {
              sideEffects: {
                "toggle-sort-dropdown": {
                  hook: (target, action) => {
                    // Update the canvas with the new sorting configuration
                    canvas.config({
                      axes: {
                        y: {
                          fields: {
                            Segment: {
                              ordering:
                                action === "clearSort"
                                  ? null
                                  : {
                                      type: "nested",
                                      direction:
                                        action === "sortAscending"
                                          ? "asc"
                                          : "desc",
                                      nested: {
                                        field: {
                                          name: "Sales",
                                        },
                                        filters: [
                                          ...target.facetPath,
                                          {
                                            field: target.field,
                                            value: target.value,
                                          },
                                        ],
                                      },
                                    },
                            },
                          },
                        },
                      },
                    });
                  },
                },
              },
            },
          },
        },
      },
    });
  ```

![Sort by row grand total](https://codaio.imgix.net/docs/yOMIfy8VBY/blobs/bl-AMeckgkcvu/20eb5e297eaeed21477770534bec73661028699c7b6db08cd3573ada5a80a869631ffaf901a905d88bb8bfd4d4819d6b1e1e19a0c01f8fa36e0938e93581fefd15dbb352fe475acdb735314086180ca8a6da9220dfb47cf286d82e7a61976a657e7425e6?auto=format%2Ccompress&fit=max)

> For column or row grand totals, the data value in the target array will be All string by default or the total string that is passed in the canvas config

  </details>

  <details>
    <summary><b><i>Theme</i></b></summary>

Previously, the muze used its default CSS styles always, and it was hard to use and switch between different styles. Through the theme config, different CSS styles can be used in Muze

- Syntax  
  A theme is an object which holds all the information about the theme as follows:

```javascript
  export interface Theme {
   name: string;
   className: string;
   font: {
    ...FontMetrics
    components: {
      axis?: {
       ticks?: FontMetrics; // Axis ticks
       name?: FontMetrics; // Axis name
      },
      facets?: FontMetrics; // Facet labels
      textLayer?: FontMetrics; // Labels of a text encoding
    }
   },
   loadCSS: (theme: Theme) => void;
  }

  export interface FontMetrics {
   fontSize: string;
   fontFamily: string;
   fontWeight: string;
  fontStyle: string;
 }
```

>

     - name
        type: string
        description: The theme name should be unique among the themes registered in the muze
     - className
        type: string
        description: The className is the root CSS class name that is being used in the style file to target elements and
                     it separates theme CSS and helps to avoid overlapping styles among themes
     - font
        type: Object
        description: The muze uses labelManager to calculate text dimensions and it needs the correct font info.
                     As it will be very expensive to extract font info from computed styles, hence the user
                     needs to provide the font info which is being used in the theme CSS. These font metrics
                     values should be the same as the underlying theme CSS
      - loadCSS
        type: Function
        description: The user should load the theme CSS files in this function. The CSS file could be
                     loaded by adding the <link> tag into the <head>  tag

Then, the theme can be registered and loaded through the theme config

```javascript
canvas.config({
  theme: TheThemeObject,
});
```

- Usage  
  First, create a style file for the theme. Let’s assume our theme name is 'MyTheme' and the className for this theme is 'my-theme', then we need to write the CSS styles as follows:

```javascript
 .my-theme {
   .muze-ticks {
      font-family: "Graphik", Helvetica, sans-serif !important;
      font-size: 11px !important;
      fill: #63656e !important;
      font-variant-numeric: tabular-nums;
   }

   .muze-axis-name {
      font-family: "Graphik", Helvetica, sans-serif !important;
      font-size: 11px !important;
      font-weight: 400 !important;
   }
 }
```

> If you notice, the whole styles are scoped with .my-theme class name so that, the theme styles do not collide with other theme styles.

> If the theme styles file is written in SASS or less etc formats, then it needs to be compiled down to .css file so that the browser can consume it.

Now, let’s register and load the theme into Muze:

```javascript
 // Here, the URL could be any CSS file URL. It could be a relative or absolute URL.
 const themeStylesURL = "https://exaple.com/styles.css";
 canvas.config({
  theme: {
   name: "MyTheme",
   className: "my-theme"
   font: {
    fontSize: "11px",
    fontFamily: '"Graphik", Helvetica, sans-serif',
    fontWeight: "400",
    fontStyle: "normal"
   },
   loadCSS: () => {
    const linkElement = this.document.createElement('link');
    linkElement.setAttribute('rel', 'stylesheet');
    linkElement.setAttribute('type', 'text/css');
    linkElement.setAttribute('href', themeStylesURL);
    const head = document.getElementsByTagName('head')[0];
    head.appendChild(linkElement);
   }
  }
 });
```

#

> There are some in-built themes provided by muze:
>
> 1. MuzeLight theme
> 2. ModeLight theme
>    These themes can be loaded as follows:
>
> ```javascript
> canvas.config({
>   theme: muze.Themes.ModeLight, // or muze.Themes.MuzeLight
> });
> ```
>
> If there is no theme loaded, the `muze.Themes.MuzeLight` is used by default.

  </details>

  <details>
    <summary><b><i>Pagination</i></b></summary>

>

     - pagination
        type: Object
        description: Pagination configuration
        - enabled
           type: boolean
           default: true
           description: Enables or disables the pagination
        - pageSize
           type: number
           default: 100
           description: Allows the user to change the number of row facets that are shown in a single page
        - pageNumber
           type: number
           description: Allows the user to set the initial page number. When it is set, Muze will render the view of that page first
        - unionAxisDomainPerPage
           type: boolean
           default: false
           description: When set to true, each page will have different axis domains

- Usage

```javascript
canvas.config({
  pagination: {
    pageSize: 200,
  },
});
```

Pagination APIs,

- goToPage()  
  Navigates to the page number provided by the user.

  - Syntax

  ```javascript
  canvas.goToPage(pageNumber);
  ```

  >

      - pageNumber
         type: number

  - Usage

  ```javascript
  canvas.goToPage(4); // Navigate to page number 4
  ```

- getPaginationMetaInfo()  
  Returns the meta information.

  - Syntax

  ```javascript
  canvas.getPaginationMetaInfo();
  ```

  - Usage

  ```javascript
  canvas.getPaginationMetaInfo(); // Return meta info object consisting of page count, total facet count, etc
  ```

  >

      - pageCount
         type: number
         description: Total number of pages that can be shown for the chart
      - totalFacetCount
         type: number
         description: Total number of facets that needs to be rendered for the chart
      - facetCountForCurrentPage
         type: number
         description: Number of facets that are rendered in the current page
      - currentPageNumber
         type: number
         description: Current page number
      - rowsCountForCurrentPage
         type: number
         description: Number of data rows that are rendered in the current page

- goToPreviousPage()  
  Navigates to the previous page.

  - Usage

  ```javascript
  canvas.goToPreviousPage(); // Navigate to previous page
  ```

- goToNextPage()  
  Navigates to the next page.

  - Usage

  ```javascript
  canvas.goToNextPage(); // Navigate to next page
  ```

- goToLastPage()  
  Navigates to the last page.

  - Usage

  ```javascript
  canvas.goToLastPage(); // Navigate to last page
  ```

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

- Syntax

```javascript
 for(...canvases)
```

>

     - canvases
        required: true
        type: Canvas
        description: Instance of canvas on which actions will be performed

- Usage

```javascript
const ActionModel = muze.ActionModel;
// for method attaches the canvases in action model where registration of actions and side effects is done
ActionModel.for(canvases).registerSideEffects(...sideEffects);
```

#

### enableCrossInteractivity

By default cross interactivity is disabled between multiple canvases. This method enables cross interaction between the canvases so that any action happening in one canvas gets dispatched on other canvases as well. An optional object can also be passed which is used to configure the cross interactions between canvases.

- Syntax

```javascript
 enableCrossInteractivity(crossInteractionConfig?: object)
```

>

     - <SOURCE_CANVAS>
        type: Object
        description: Configures interactions on a list of target canvases when some action happens on <SOURCE_CANVAS>. Here <SOURCE_CANVAS> is
                     the alias of the canvas. It can be retrieved by calling canvas.alias() function
        - highlight
           type: Object
           - <TARGET_CANVAS>
               type: Object
               - highlight
                  type: Object
                  - sideEffects
                     type: Array<sideEffectConfig | string>
                     description: Array of side effect configuration or names of side effects
               - filter
                  type: Object
                  - sideEffects
                     type: Array<sideEffectConfig | string>
                     description: Array of side effect configuration or names of side effects.
                                  Supported side effects for this action is filter
        - select
           type: Object
           - target
               type: Object
               - <TARGET_CANVAS>
                  type: Object
                  - highlight
                     type: Object
                     - sideEffects
                        type: Array<sideEffectConfig | string>
                        description: Array of side effect configuration or names of side effects
                  - filter
                     type: Object
                     - sideEffects
                        type: Array<sideEffectConfig | string>
                        description: Array of side effect configuration or names of side effects.
                                     Supported side effects for this action is filter
        - brush
           type: Object
           - target
               type: Object
               - <TARGET_CANVAS>
                  type: Object
                  - highlight
                     type: Object
                     - sideEffects
                        type: Array<sideEffectConfig | string>
                        description: Array of side effect configuration or names of side effects
                  - filter
                     type: Object
                     - sideEffects
                        type: Array<sideEffectConfig | string>
                        description: Array of side effect configuration or names of side effects.
                                     Supported side effects for this action is filter

- Usage

```javascript
const ActionModel = muze.ActionModel;
ActionModel.for(canvas1, canvas2).enableCrossInteractivity();
```

#

### registerPhysicalActions

Registers physical actions on the canvases. It takes an object with key as the name of action and value having the definition of the action.

- Syntax

```javascript
registerPhysicalActions(physicalAction);
```

>

     - physicalAction
        required: true
        type: Object
        description: Names of physical actions and their definitions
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
        - targetElement
           type: D3Selection
           description: d3 selection of visual unit root container

- Usage

```javascript
const utils = muze.utils;
const hoverAction = (firebolt) => (targetElement) => {
  targetElement.on("mousemove", function (args) {
    const context = firebolt.context;
    const event = utils.getEvent();
    // Get the x and y position relative to the dom container of the visual unit
    // where the dom event has occured.
    const pos = utils.getClientPoint(
      context.getDrawingContext().svgContainer,
      event
    );
    // Get the data of the plot nearest to the x and y position
    const payload = firebolt.getPayloadFromEvent(ACTION_NAMES.HOVER, pos, {
      data: args,
      event,
    });
    // Trigger a physical action with it's name and payload
    firebolt.triggerPhysicalAction("hover", payload);
  });
};
ActionModel.for(canvas).registerPhysicalActions({
  hover: hoverAction,
});
```

#

### registerPhysicalBehaviouralMap

Registers the mapping of physical and behavioural actions. This mapping is used to establish which behavioural actions should be dispatched on trigger of any physical actions.

- Syntax

```javascript
registerPhysicalBehaviouralMap(map);
```

>

     - map
        required: true
        type: Object
        description: An object having keys as name of the physical action and value as an object which specifies the name of the behaviours

- Usage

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

- Syntax

```javascript
registerBehaviouralActions(...actions);
```

>

     - actions
        required: true
        type: GenericBehaviour
        description: Behaviour class definition

> GenericBehaviour
> This is an abstract class which takes payload and creates the entry and exit set. Any new behaviour class should inherit this class or VolatileBehaviour or PersistentBehaviour class.

- Usage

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
  }
);
```

> **setSelectionSet**:
> Adds or removes identifiers in the SelectionSet instance. This is called internally by the behaviour class.
>
> - Syntax
>
> ```javascript
> setSelectionSet(uids, selectionSet);
> ```
>
> >
>
>      - uids
>         required: true
>         type: Array
>         description: Array of row identifiers which are interacted with
>      - selectionSet
>         required: true
>         type: SelectionSet
>         description: Instance of selection set

#

### registerSideEffects

Registers the side effects on the registered canvases. It takes definitions of side effects and registers them on the canvases.

- Syntax

```javascript
registerSideEffects(...sideEffects);
```

>

     - sideEffects
        required: true
        type: GenericSideEffect
        description: Side effect class

> GenericSideEffect
> This is the base class of all side effects. It contains all common methods like setting configuration, disabling, enabling side effect, etc. Every new side effect has to inherit this class or SpawnableSideEffect or SurrogateSideEffect class. All side effects are initialized by firebolt. The instance of firebolt is passed on initialization.

- Usage

```javascript
const canvas = env.canvas();
muze.ActionModel.for(canvas).registerSideEffects(
  // SurrogateSideEffect abstract class needs to be extended for modifying the styles of elements in the visualization
  class StrokeSideEffect extends SurrogateSideEffect {
    static formalName() {
      return "stroke-effect";
    }
    apply(selectionSet) {
      const { completeSet, mergedExit, mergedEnter } = selectionSet;
      const context = this.firebolt.context;
      const layers = context.layers();
      layers.forEach((layer) => {
        const enterElements = layer.getPlotElementsFromSet(mergedEnter.uids);
        const exitElements = layer.getPlotElementsFromSet(mergedExit.uids);
      });
    }
    static target() {
      return "visual-unit";
    }
  }
);
```

> **formalName**:
> Returns the unique name of the side effect which will be used in behaviour-effect map for mapping the side effect with a behavioural action.
>
> - Syntax
>
> ```javascript
> formalName();
> ```

> **target**:
> Returns the target area of the side effect. Defaults to all. Target area can be visual-unit or visual-group or all. If target area is visual-unit, then the side effect will be applied for each units. For example, if you want to add a layer, then the target must be visual-unit. If the target area is visual-group, then a common side effect will be created for all the units.
>
> - Syntax
>
> ```javascript
> target();
> ```

> **apply**:
> This method is responsible for changing the visualization or adding any new element like layers in the visualisation. This method must be implemented by any side effect classes which needs to show any effect in the visualization.
>
> - Syntax
>
> ```javascript
> apply(entryExitSet, payload, options);
> ```
>
> >
>
>      - entryExitSet
>         required: true
>         type: EntryExitSet
>         description: Entry exit set attached with the behavioural action mapped with the side effect
>      - payload
>         required: true
>         type: Object
>         description: Payload object of the behaviour mapped with the side effect
>      - options
>         required: true
>         type: Object
>         default: undefined
>         description: Options which are set in the behaviour-effect map

#

### dissociateBehaviour

Breaks the link between behavioural actions and physical actions. It takes an array of behavioural action and it's physical action.

- Syntax

```javascript
dissociateBehaviour(...maps);
```

>

     - maps
        required: true
        type: Array
        description: An array of behaviour name and physical action name

- Usage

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

- Syntax

```javascript
dispatchBehaviour(behaviour, payload);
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
        - criteria:
           required: true
           type: Object | Array
           description: Contains values of dimensions and range of measures
        - sideEffects:
           required: false
           type: Array
           description: Side effects that will be shown in canvas

- Usage

```javascript
// Get the firebolt instance of the canvas
const firebolt = canvas.firebolt();
// Dispatch a select behaviour
firebolt.dispatchBehaviour("brush", {
  // Selects all the rows with Acceleration having range between 12 and 14
  criteria: {
    range: {
      Acceleration: [12, 14],
    },
  },
});

// Or it can also be passed an array of side effects in the payload
// Dispatch a select behaviour with only tooltip as side effect
firebolt.dispatchBehaviour("select", {
  criteria: {
    dimensions: {
      Cylinders: ["5"],
    },
  },
  sideEffects: ["tooltip"],
});
```

> dispatchBehaviour returns an instance of firebolt

</details>

<details>
  <summary><b>Lifecycle API</b></summary><br>

### canvas.on(eventName, listener)

It will register a listener which will be fired whenever the event is emitted. It will take the event name and a listener. It will return the canvas itself for method chaining.

Example:

```javascript
canvas.on("layer.each.afterRendered", (evt) => {
  console.log("It will be fired whenever a layer is rendered: ", evt);
});
```

### canvas.once(eventName, listener)

It will register a listener which will only be fired once when the event is first emitted. After the event is fired for the first time, the listener will be removed from the canvas, so, it will not be fired for any further events emitted. It will return the canvas itself for method chaining.

Example:

```javascript
canvas.once("layer.all.afterRendered", (evt) => {
  console.log("It will be fired only once: ", evt);
});
```

### canvas.off(eventName, listener)

It will register a listener which will only be fired once when the event is first emitted. After the event is fired for the first time, the listener will be removed from the canvas, so, it will not be fired for any further events emitted. It will return the canvas itself for method chaining.

Example:

```javascript
const listener = (evt) => {
  console.log(evt);
};

canvas.on("layer.all.afterRendered", listener);
canvas.off("layer.all.afterRendered", listener);
```

### canvas.removeAllListeners(eventName, listener)

It will register a listener which will only be fired once when the event is first emitted. After the event is fired for the first time, the listener will be removed from the canvas, so, it will not be fired for any further events emitted. It will return the canvas itself for method chaining.

Example:

```javascript
canvas.once("layer.all.afterRendered", (evt) => {
  console.log(evt);
});
canvas.on("layer.all.afterRendered", (evt) => {
  console.log(evt);
});

canvas.removeAllListeners("layer.all.afterRendered");
```

### Event Name Structure

Each of the above APIs takes a first argument, the event name. The event name follows a convention that enables this API to scale across all of Muze components.

Syntax: `[componentPath].[modifier].[hookName]`

- componentPath
  This is the path of the component on which the user would like to add a listener.

  Example:

  - axis → attach listener on axis
  - axis:x → attach listener on the x-axis
  - axis:y → attach listener for the y-axis
  - layer:bar → attach listener on bar layers

- modifier
  This consists of two options all and each. Modifiers specify if the listener:

  - each: will be triggered for each component matching the component path.
  - all: will be triggered only once for all components in the components path.

- hookName
  It consists of a hook name to which the user would like to attach the listener.

  Available hook names are:

  - initialized: It is emitted when a component is created and initialized.
  - beforeLayout: It is emitted before the layout is calculated for a component.
  - afterLayout: It is emitted after the layout is calculated for a component.
  - beforeRendered: It is emitted before a component is rendered.
  - afterRendered: It is emitted after a component is rendered but animations are not yet completed.
  - animationEnd: It is emitted after all the animations of a component are done.
  - beforeDisposed: It is emitted before a component is destroyed.
  - afterDisposed: It is emitted after a component is destroyed.

  List of all the implemented events:

  - canvas.each.[beforeLayout, afterLayout, beforeRendered, afterRendered, animationEnd, beforeDisposed, afterDisposed]
  - canvas.all.[beforeLayout, afterLayout, beforeRendered, afterRendered, animationEnd, beforeDisposed, afterDisposed]
  - axis.each.initialized
  - axis:[x, y, color, shape, size].each.initialized
  - legend.each.initialized
  - legend:[color, shape, size].each.initialized
  - visualGroup.each.initialized
  - layer.each.initialized
  - layer:[arc, line, bar, area, tick, point, text].each.initialized
  - unit.each.initialized
  - axis.each.[afterRendered, beforeRendered, animationEnd]
  - axis:[x, y].each.[afterRendered, beforeRendered, animationEnd]
  - axis:[x, y].all.[afterRendered, beforeRendered, animationEnd]
  - unit.each.[afterRendered, beforeRendered, animationEnd]
  - unit.all.[afterRendered, beforeRendered, animationEnd]
  - layer.each.[afterRendered, beforeRendered, animationEnd]
  - layer:[arc, line, bar, area, tick, point, text].each.[afterRendered, beforeRendered, animationEnd]
  - layer.all.[afterRendered, beforeRendered, animationEnd]
  - layer:[arc, line, bar, area, tick, point, text].all.[afterRendered, beforeRendered, animationEnd]

### The Event Object

Every event listener will receive an event object which will be created by the emitter component which emits the event.

The event object will have the following properties and methods:

- event.name: The name of the event.
- event.emitter: The component which emitted this event.
- event.target: The target components for which the event is emitted.
- event.data: The data (if any), provided by the emitter component.
- event.virtualScrolling: The info about virtual scrolling.
- virtualScrolling.visibleRange: The info about current slice index range which is being rendered. This value will be different based on component type and event types.
- virtualScrolling.isRenderSkipped: Whether the rendering is skipped but still emitted the event.
- event.timestamp: The time (in milliseconds) at which the event was created.
- event.stopPropagation: Stops further propagation of event.
- event.stopImmediatePropagation: Stops further execution of any remaining listeners.
</details>
