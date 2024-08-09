There are multiple instances in this project that satisfy the contents covered in Module 1:

[SongMenu.java](https://github.com/vunsh/CISC191-FinalProjectTemplate/blob/main/Common/src/main/java/edu/sdccd/cisc191/template/SongMenu.java) contains a 2d Array and an interactive console. 

```
private static String[][] songGrid = {
            {"Twinkle Twinkle Little Star", "Easy"},
            {"Wii Channel Music", "Medium"},
            {"Moonlight Sonata", "Hard"}
    };
```
```
while (running) {
            System.out.println("\n--- Song Catalog ---");
            System.out.println("1. Display Songs");
            System.out.println("2. Exit");

            System.out.print("Choose an option: ");
            int choice = scanner.nextInt();

            switch (choice) {
                case 1:
                    displaySongs();
                    break;
                case 2:
                    running = false;
                    break;
                default:
                    System.out.println("Invalid option. Please try again.");
            }
        }
```

[MusicPlaylistApp.java](https://github.com/vunsh/CISC191-FinalProjectTemplate/blob/main/Common/src/main/java/edu/sdccd/cisc191/template/MusicPlaylistApp.java) also contains an interactive console:
```
while (running) {
            System.out.println("\n--- Music Playlist Menu ---");
            System.out.println("1. Add a song");
            System.out.println("2. Browse playlist");
            System.out.println("3. Remove a song");
            System.out.println("4. Play next song");
            System.out.println("5. Exit");

            System.out.print("Choose an option: ");
```