In SensESP, a Transform is a class that takes in a value, does something to it, and then outputs the result, the "transformed" value. At least one Transform, a specialized Transform called SKOutput, is used with virtually every sensor you connect to the ESP. (It takes the final value from the sensor and sends it to the Signal K Server.) [Click here](https://github.com/SignalK/SensESP/wiki/SensESP-Overview-and-Programming-Details#transforms) for more information about Transforms.

Originally, each Transform was written as its own separate Class, with its own .h and .cpp file, and its own set of methods for configuring any configurable parameters (get_configuration(), set_configuration(), get_config_schema(), and the SCHEMA itself). For Transforms with complex algorithms doing the transforming of the input into output, this approach is still necessary. However, for simpler Transforms, in which the "transformation" is just a few simple lines of code (often only a single line), something more "quick and easy" was wanted: the LambdaTransform.

The LambdaTransform is based on a "lambda expression", a relatively recent programming method for creating functions when and where you need them. This [RIP Tutorial](https://riptutorial.com/cplusplus/example/1854/what-is-a-lambda-expression-) does an excellent job of explaining them, so it will not be repeated here. Read as much of that as you like, then return here for this tutorial, which will walk you through creating and using a lambda expression in several LambdaTransform examples.

If you're already familiar with lambda expressions, and/or if you're a relatively experienced C++ developer, you may be able to learn all you need to learn about the LambdaTransform by looking at the [lambda_transform header file](https://github.com/SignalK/SensESP/blob/master/src/transforms/lambda_transform.h) and the [lambda_transform.cpp example](https://github.com/SignalK/SensESP/blob/master/examples/lambda_transform.cpp).

If this is all new to you, let's get started!

## Example #1: The Simplest LambdaTransform Ever
This example will introduce all the parts of the LambdaTransform, but will use the simplest implementation: a function that takes no parameters. It will take a `bool` as input and transform it to an `int`: `true` will be transformed into 1, and `false` will be transformed into -1. It could be used to allow the use of a particular gauge in Instrument Panel - one that knows how to display an `int`, but doesn't know how to display a `bool`.

First, we have to write the function that's going to do the work of this Transform.

```
auto bool_to_int_function = [](bool input) ->int {
     if input == true {
       return 1;
     }
     else {
       return -1
     }
};
```
The basic format of a lambda expression is `[] () {}` - the Capture List, the Parameter List, and the Function Body, respectively. A slight variation on this basic format is to specify the return type of the function body, like this: 
```
[] () ->returnType {}
```
which is the format used by the LambdaTransform. Look at the code above:
- the Capture List is empty, and always is in the LambdaTransform.
- the Parameter List has one parameter: a `bool` called `input`.
- the returnType is `int`.
- the Function Body contains the transformation logic: the `if-else` code above.

Now we need to instantiate a LambdaTransform object that uses our `bool_to_int_function`.
```
auto bool_to_int_transform = new LambdaTransform<float, float>(bool_to_int_function);
```
Finally, we use it to transform the output of a made-up Sensor called a BooleanOutput into an integer, then send it to Signal K:
```
auto* boolean_output = new BooleanOutput(pin, read_delay, boolean_output_config_path);

boolean_output->connect_to(bool_to_int_transform)
   ->connect_to(new SKOutputInt("some.sk.path");
```
