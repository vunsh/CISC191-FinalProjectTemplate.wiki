I decided to add the ability to make a MusicPlaylist alongside my JavaHero game, in order to meet some of the other module requirements. The MusicPlaylistApp class involves the usage of streams and LinkedLists, utilizing [a linked list class](https://github.com/vunsh/CISC191-FinalProjectTemplate/blob/main/Common/src/main/java/edu/sdccd/cisc191/template/MyLinkedList.java) that I created. 

```
public class MyLinkedList<T> implements Serializable {
    private static final long serialVersionUID = 1L; // Add a serialVersionUID for version control

    private Node<T> head;
    private int size;

    /**
     * Constructs an empty {@code MyLinkedList}.
     */
    public MyLinkedList() {
        head = null;
        size = 0;
    }
//and so on...
```