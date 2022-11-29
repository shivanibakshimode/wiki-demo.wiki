# env

***

**canvas**
----
  Returns an instance which can be used to create a visualization. All canvases created from the same environment will get all the configurations passed in that environment.

* **Syntax**

  ```javascript
   canvas()
  ```

* **Usage**

  ```javascript
    (async () => {
     const env = await muze(); // Creates an environment
     const canvas = env.canvas(); // Returns an instance of canvas
    })();
  ```

**data**
----
  Gets or sets a DataModel instance in the environment.

* **Syntax**

  When used as a setter,
  ```javascript
   data(data)
  ```

  When used as a getter,
  ```javascript
   data()
  ```

* **Usage**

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
    const returnDm = env.data(); // Gets the datamodel instance from the environment.
  ```

**width**
----
  Gets or sets the width of the chart. If width is not passed, then the width of the mountPoint is used.

* **Syntax**

  ```javascript
   canvas()
  ```

* **Usage**

  ```javascript
    (async () => {
     const env = await muze(); // Creates an environment
     const canvas = env.canvas(); // Returns an instance of canvas
    })();
  ```
