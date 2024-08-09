This project has different features of the project working on different threads. For example:

```
 @FXML
    private void viewCatalog() {
        new Thread(SongMenu::browseCatalog).start();
    }
```

```
 @FXML
    private void musicPlaylist() {
        MusicPlaylistApp musicPlaylistApp = new MusicPlaylistApp();
        new Thread(musicPlaylistApp::start).start();
    }
```

These instances can be found in [GameController.java](https://github.com/vunsh/CISC191-FinalProjectTemplate/blob/main/UI/src/main/java/edu/sdccd/cisc191/template/GameController.java)