BreadCrumb is a collection of links which depicts user's navigation trail.

## Using BreadCrumb

BreadCrumb needs to be wrapped in some container for sizing purpose. A breadcrumb button action (event handling) is responsibility of client code; by default, whenever a button is added to breadcrumb, a event handler ("Removes the button from breadcrumb whenever it is clicked"), got attached to it.  

### FastTrack 

```html
<AnchorPane prefHeight="400.0" prefWidth="600.0" xmlns="http://javafx.com/javafx/8" xmlns:fx="http://javafx.com/fxml/1">
   <children>
      <BreadCrumb AnchorPane.leftAnchor="0.0" AnchorPane.rightAnchor="0.0" AnchorPane.topAnchor="0.0" />
   </children>
</AnchorPane>
```

```java 
breadCrumb.addButtons(new Button("A"),new Button("B"),new Button("C"));
````

#### Result
here is what above code produces

![breadcrumb](http://i.giphy.com/l2JhrPb0gpB4G28cE.gif)


## Styling BreadCrumb

![bread crumb styling](http://i.imgur.com/7Ez1utn.png)

