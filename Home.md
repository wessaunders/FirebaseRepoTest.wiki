###Examples and general questions about how to use the repository abstraction layer###
For every example listed below, a reference to a concrete repository object is required.  To avoid repetition, it is assumed that these declarations have been made outside of the examples.

## Adding records ##
* **How do I add a record without any child node levels?**  
Let's assume we want to add a record with a relatively flat layout.  This layout simply has a root node called **_Car_**, and under the root node are each of the individual entries, each with a unique key and other related data.  A graphical representation of this would look something like this: 

```
Car  
 |    
 |---Record #1  
 |  
 |---Record #2  
```

To add a new Car, create a new Car object from a POJO definition (you do have a Car object, right?) and populate it with required values.  Assuming our Car object was defined with Color, Make, and Model properties, we would have something like this: 
```
Car newCar = new Car();
newCar.Color = "Red";
newCar.Make = "Ferrari";
newCar.Model = "Testarossa";
```

Once our Car has been defined, simply pass it to the add method of the concrete repository object.  Assuming we have a variable reference to our concrete repository instance named **_autos_**, this would be:
```
autos.add(newCar);
```

* **How do I add a record that has child nodes?**  
Now let's assume we want to add a record with a more complicated layout.  This layout has a root node called **_Vehicle_**, and has several second level nodes such as **_Car_**, **_Truck_**, and **_Van_**.  Additionally, under the second level **_Car_** node are several third level nodes, such as **_SportsCar_**, **_FourDoorSedan_**, **_TwoDoorCoupe_**.  Under these third level nodes are each of the individual entries, each with a unique key and other related data.  A graphical representation of this would look something like this: 
```
Vehicle  
 |  
 |------Truck------Van------Car  
 |                           |   
 |                           |------SportsCar------------FourDoorSedan------------TwoDoorCoupe  
 |                                      |                      |                        |      
 |                                      |--Record #1           |--Record #2             |--Record #4  
 |                                                             |--Record #3  
 |  
 |---Truck---Van---Car  
 |  
```

This time, we have a Vehicle object:
```
Vehicle newVehicle = new Vehicle();
newVehicle.Color = "Yellow";
newVehicle.Make = "Lamborghini";
newVehicle.Model = "Diablo";
```

Assuming we have a variable reference to our concrete repository instance named **_autos_**, the following would add our vehicle to the database at the SportsCar level:
```
autos.add(newVehicle, new String() {"Car", "SportsCar"});
```

_Notice we didn't need to provide the name of the root node.  This is because the database abstraction layer takes care of that automatically.  It uses the name of the class of the object that is being added to the database as the root node, which in this example is **Vehicle**.  Since that was already taken care of, all that was needed was to provide the child node names._

## Searching for records ##
## Removing records ##
