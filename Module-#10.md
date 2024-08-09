The Stream API is a little complicated to me, but I was able to convert one of my for loops in my [MidiInterpreter class](https://github.com/vunsh/CISC191-FinalProjectTemplate/blob/main/Common/src/main/java/edu/sdccd/cisc191/template/MidiInterpreter.java) to use it.

```
        // Calculate dynamic ranges
        OptionalInt minNote = notes.stream().mapToInt(v -> v).min();
        OptionalInt maxNote = notes.stream().mapToInt(v -> v).max();

```

