Unfortunately the best you can do when searching through a linked list is O(n). There was no way for me to increase the efficiency at which I searched for a specific song in the playlist for whatever purpose.

In terms of sorting, the best that can be achieved is O(n * logn), being a Merge Sort. 


```
 public void remove(T data) {
        if (head == null) return;

        if (head.data.equals(data)) {
            head = head.next;
            size--;
            return;
        }

        Node<T> current = head;
        while (current.next != null && !current.next.data.equals(data)) {
            current = current.next;
        }

        if (current.next != null) {
            current.next = current.next.next;
            size--;
        }
    }
```