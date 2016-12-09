ButtonGroup is a set of buttons sharing the single theme of functionality. Visually, All buttons are fused altogether to give an impression of a unit or group. 

## Using ButtonGroup 

### Fast Track

```java
ButtonGroup bg = new ButtonGroup();
bg.addButtons(new Button("AAAAA"),new Button("BBB"),new Button("C"));
```
####  Result
![button group demo](http://i.giphy.com/l0MYBtV07EK4N9T9K.gif)

#### Example Code

[https://github.com/theBeacon/javafx-plus-demo/tree/master/src/main/java/javafx/plus/demo/buttongroup](http://bit.ly/2h3YScQ)

### Deep Dive

#### Orientation
ButtonGroup can be laid horizontally or vertically. By default, orientation is set to `ButtonGroup.Orientation.HORIZONTAL`. 
Whenever there is a switch between orientation all the child moved to selected orientation.

```java
buttonGroup.setOrientation(ButtonGroup.Orientation.HORIZONTAL); // for horizontal 
buttonGroup.setOrientation(ButtonGroup.Orientation.VERTICAL); // for vertical
```
