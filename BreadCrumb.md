
## Using BreadCrumb

BreadCrumb needs to be wrapper under some container for sizing.
### FastTrack 
```html
<AnchorPane prefHeight="400.0" prefWidth="600.0" xmlns="http://javafx.com/javafx/8" xmlns:fx="http://javafx.com/fxml/1">
   <children>
      <BreadCrumb AnchorPane.leftAnchor="0.0" AnchorPane.rightAnchor="0.0" AnchorPane.topAnchor="0.0" />
   </children>
</AnchorPane>
```


```java 
breadCrumb.addButton(new Button("A"),new Button("B"),new Button("C"));
````

#### Result
here is what above code produces

![breadcrumb](http://i.imgur.com/6tNpCV6.png)


## Styling BreadCrumb

![bread crumb styling](http://i.imgur.com/7Ez1utn.png)

