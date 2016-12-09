BreadCrumb is a collection of links which depicts user's navigation trail.

## Using BreadCrumb

BreadCrumb needs to be wrapped in some container for the sizing purpose. A breadcrumb button action (event handling) is the responsibility of client code; by default, whenever a button is added to breadcrumb, an event handler ("Removes the button from breadcrumb whenever it is clicked"), got attached to it.  

### Fast Track

in fxml 
```html
<AnchorPane prefHeight="400.0" prefWidth="600.0" xmlns="http://javafx.com/javafx/8" xmlns:fx="http://javafx.com/fxml/1">
   <children>
      <BreadCrumb AnchorPane.leftAnchor="0.0" AnchorPane.rightAnchor="0.0" AnchorPane.topAnchor="0.0" />
   </children>
</AnchorPane>
```
in controller code
```java 
breadCrumb.addButtons(new Button("A"),new Button("B"),new Button("C"));
````

#### Result
here is what above code produces
![breadcrumb](http://i.giphy.com/l2JhrPb0gpB4G28cE.gif)

#### Example code

[https://github.com/theBeacon/javafx-plus-demo/tree/master/src/main/java/javafx/plus/demo/breadcrumb](http://bit.ly/2gVvKo4)

### Deep Dive

#### Separator Factory aka Template for separator
Each breadcrumb uses a separator factory which **produces** separator (label or image) node two adjacent buttons. There are two separator factories shipped with code :

1. ImageSeparatorFactory : inserts a image between buttons. [(javadoc)](http://bit.ly/2gzRFQC)
2. LabelSeparatorFactory : inserts a label between buttons. [(javadoc)](http://bit.ly/2henqme)

By default, the code uses ImageSeparatorFactory which inserts _arrow shaped image_ between two buttons.

**Separator Factory can be set to produce any node/shape but if it is set then it must produce node/shape on each call of its.**

If there is no need of separator, separatorFactory must be set `null`.

## Styling BreadCrumb

![bread crumb styling](http://i.imgur.com/7Ez1utn.png)


