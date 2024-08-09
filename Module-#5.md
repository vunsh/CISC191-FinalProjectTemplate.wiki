I didn't have a use case for collections or hashmaps in this project, however I do plan on expanding my implementation to be able to handle multiple tracks in the midi files. For this, I created a hashmap containing midi data that can be broken up in the future, and it is stored separately from the value returned in the MidiInterpreter function. 

```
 // Add the NoteEvent to the HashMap
 noteEventsMap.computeIfAbsent(note, k -> new ArrayList<>()).add(noteEvent);
```