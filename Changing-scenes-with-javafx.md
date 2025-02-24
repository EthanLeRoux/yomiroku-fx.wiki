# Changing scenes with javafx

## Code to change scene

 <code> public void switchScene(ActionEvent event) throws IOException {
        root = FXMLLoader.load(getClass().getResource("/com/yomiroku/yomiroku/newbookentry-view.fxml"));
        stage = (Stage)((Node)event.getSource()).getScene().getWindow();
        stage.setScene(new Scene(root));
        stage.show();
    }
</code>

## Explanation
### Stage
Top level container/ The window for the javafx application.
### Scene
Contains/holds all the fx components(**Nodes**) that you create and use.
### Node
The components that will be held inside the Scene(Layouts, Labels, controls, etc)
### Parent
Holds all the nodes that will have other nodes nested inside it. E.g: A Parent can contain an AnchorPane, which could contain other components, such as labels, other panes, buttons, etc.
### FXMLLoader.load()
Loads an fxml file that contains objects, and in our case it contains our fx components(which are objects), that are represented with fxml.
### Object.getClass()
Returns an object of type Class of the Object that called it, allows us to use FXMLLoader's methods in the load method
### .getResource(file path)
Will return a url of the fxml file you specified
###event.getSource()
gets the button (or other node) that triggered the event
### .getScene()
gets the scene of the button that triggered the scene change
### getWindow()
gets the window that the current scene is inside of
(Since stage is the window(sort of...?) we then cast it to a stage object)
### stage.setscene()
changes the scene to the one u specified
### stage.show()
shows the new scene, completing the scene scene