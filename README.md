# Student Hash Table — Java

An educational hash-table implementation storing student IDs and names. It hashes each ID to a bucket and uses a linked chain to resolve collisions.

## Operations

- `insert(studentId, fullName)`: insert a new entry or update the matching ID.
- `search(studentId)`: look up a name or return “Student not found”.
- `delete(studentId)`: unlink a matching entry.

`StudentHashTable.java` contains the operations, `StudentEntry.java` defines chain entries, and `Main.java` demonstrates adding, looking up and removing sample records. Capacity is fixed; this is an in-memory learning exercise.

## Run

With a JDK, from the repository root:

```bash
javac -d out src/main/java/com/codewithlfn/*.java
java -cp out com.codewithlfn.Main
```

The Gradle wrapper is included (`./gradlew build` or `gradlew.bat build` on Windows). The build configures JUnit Jupiter; no test sources were identified.
