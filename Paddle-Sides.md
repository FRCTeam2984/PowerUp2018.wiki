The driver-station, on the beginning of autonomous mode, has the information for which paddle is on each side of the stadium that you own.

To get this information, after autonomous mode has started, run this:
`new GameData()`
You also need to have a try/catch block to catch for the error
`IncorrectGameData`
Where you should run afterwards
```java
catch(IncorrectGameData e) {
    System.out.println(e.getErrorData());
}
```
To get the sides, an array of enumerations of type PaddleSide:
```java
public enum PaddleSide {
	RIGHT, LEFT
}
```
exists as a member of the new GameData that you just made.
```java
if( gd.GetPaddleSide(0) == PaddleSide.LEFT ) {
    // Run some code for when we own the paddle on the left side
}
```
The code above represents a configuration where you check if you 
own the paddle on the left side of the field closest to where
you deploy the robot.