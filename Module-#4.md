Module #4 is covered by the implementation of [MusicPlaylist](https://github.com/vunsh/CISC191-FinalProjectTemplate/blob/main/Common/src/main/java/edu/sdccd/cisc191/template/MusicPlaylistApp.java). When the contents of this LinkedList are changed, they are saved into a file. This file persists across instances of the application. 

```
 private void savePlaylist() {
        try (ObjectOutputStream out = new ObjectOutputStream(new FileOutputStream(FILE_NAME))) {
            out.writeObject(playlist);
        } catch (IOException e) {
            System.err.println("Error saving playlist: " + e.getMessage());
        }
    }
```