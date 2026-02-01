# Java IO vs NIO — Ввод-вывод на практике

## METADATA
- **Topic:** Java IO streams, NIO channels/buffers, file operations, selectors
- **Material Type:** Java Core / IO
- **Tags:** `#java #io #nio #streams #channels #buffers #selector #file #network`
- **Interview Relevance:** High

---

## ОСНОВНИЙ КОНСПЕКТ

### Ключові відмінності IO vs NIO

| Аспект | Java IO | Java NIO |
|--------|---------|----------|
| **Модель** | Stream-oriented | Buffer-oriented |
| **Blocking** | Завжди blocking | Non-blocking можливий |
| **Абстракція** | InputStream/OutputStream | Channel + Buffer |
| **Multiplexing** | Thread per connection | Selector (1 thread → N channels) |
| **Direction** | Unidirectional | Bidirectional (Channel) |

### Stream-oriented vs Buffer-oriented

**IO (Stream):**
```java
InputStream is = new FileInputStream("file.txt");
int b;
while ((b = is.read()) != -1) {  // byte-by-byte, blocking
    process(b);
}
```
- Дані "течуть" послідовно
- Немає random access
- Читання/запис блокують потік

**NIO (Buffer):**
```java
FileChannel channel = FileChannel.open(path, READ);
ByteBuffer buffer = ByteBuffer.allocate(1024);

while (channel.read(buffer) > 0) {  // read INTO buffer
    buffer.flip();  // switch to read mode
    while (buffer.hasRemaining()) {
        process(buffer.get());
    }
    buffer.clear();  // prepare for next read
}
```
- Дані в буфері — можна переміщатись
- `position`, `limit`, `capacity` — керування вручну
- Гнучкість за рахунок складності

### ByteBuffer lifecycle

```
allocate()     position=0, limit=capacity
     │
write to buffer (or channel.read)
     │
     ▼         position moves →
flip()         limit=position, position=0
     │
read from buffer (or channel.write)
     │
     ▼         position moves →
clear()        position=0, limit=capacity
   OR
compact()      shift unread to start
```

### FileChannel — можливості

```java
// Random access
channel.position(100);  // seek
channel.read(buffer, 500);  // read from position 500

// File locking
FileLock lock = channel.lock();  // exclusive
FileLock lock = channel.tryLock(0, 100, true);  // shared, region

// Memory-mapped I/O
MappedByteBuffer mmap = channel.map(READ_WRITE, 0, channel.size());
mmap.get(0);  // direct memory access
```

### Zero-copy з transferTo/transferFrom

```java
// Копіювання файлу без буфера в userspace
try (FileChannel src = FileChannel.open(srcPath, READ);
     FileChannel dst = FileChannel.open(dstPath, WRITE, CREATE)) {
    src.transferTo(0, src.size(), dst);  // OS-level copy
}
```

**Під капотом:**
- Linux: `sendfile()` syscall
- Дані не копіюються в JVM heap
- Значно швидше для великих файлів / мережевої передачі

### Selector — multiplexed I/O

```java
Selector selector = Selector.open();
ServerSocketChannel server = ServerSocketChannel.open();
server.configureBlocking(false);
server.register(selector, SelectionKey.OP_ACCEPT);

while (true) {
    selector.select();  // blocks until events
    Set<SelectionKey> keys = selector.selectedKeys();
    for (SelectionKey key : keys) {
        if (key.isAcceptable()) handleAccept(key);
        if (key.isReadable()) handleRead(key);
        if (key.isWritable()) handleWrite(key);
    }
    keys.clear();
}
```

**SelectionKey operations:**
- `OP_ACCEPT` — new connection (server)
- `OP_CONNECT` — connection established (client)
- `OP_READ` — data available
- `OP_WRITE` — channel ready for write

**Важливо:** `FileChannel` НЕ підтримує Selector — файловий I/O завжди blocking

### NIO.2 (Java 7+) — Files API

```java
// Read/write whole file
byte[] bytes = Files.readAllBytes(path);
List<String> lines = Files.readAllLines(path, UTF_8);
Files.write(path, bytes);
Files.writeString(path, "content");  // Java 11

// Copy/move
Files.copy(src, dst, REPLACE_EXISTING);
Files.move(src, dst, ATOMIC_MOVE);

// Directory walking
Files.walk(dir).filter(Files::isRegularFile).forEach(System.out::println);

// File attributes
BasicFileAttributes attrs = Files.readAttributes(path, BasicFileAttributes.class);
```

### WatchService — file monitoring

```java
WatchService watcher = FileSystems.getDefault().newWatchService();
dir.register(watcher, ENTRY_CREATE, ENTRY_DELETE, ENTRY_MODIFY);

while (true) {
    WatchKey key = watcher.take();  // blocking
    for (WatchEvent<?> event : key.pollEvents()) {
        System.out.println(event.kind() + ": " + event.context());
    }
    key.reset();
}
```

**Обмеження:**
- Linux: inotify — може втрачати events при high load (OVERFLOW)
- NFS/network drives — може не працювати
- macOS: polling fallback (повільно)

---

## 🔹 TRADE-OFFS & SENIOR VIEW

**Коли IO:**
- Прості файлові операції
- Текстові файли з BufferedReader
- Legacy code integration
- Код має бути максимально простим

**Коли NIO:**
- Network servers з багатьма connections
- Великі файли (memory-mapped)
- Zero-copy transfer
- Потрібен random access

**Direct vs Heap ByteBuffer:**
```java
ByteBuffer heap = ByteBuffer.allocate(1024);      // in JVM heap
ByteBuffer direct = ByteBuffer.allocateDirect(1024);  // native memory
```

| Aspect | Heap Buffer | Direct Buffer |
|--------|-------------|---------------|
| Allocation | Fast | Slow |
| I/O | Extra copy | Zero-copy capable |
| GC | Normal | WeakReference cleanup |
| Use case | General | Large I/O, long-lived |

**Virtual Threads (Java 21) impact:**
- Blocking IO тепер OK — virtual thread unmounts при block
- Selector-based code менш актуальний для нових проектів
- Простота IO + scalability virtual threads = sweet spot

**Performance reality:**
- IO з BufferedInputStream часто достатньо швидкий
- NIO виграє при: великих файлах, мережі, zero-copy
- Bottleneck зазвичай диск, не Java wrappers

---

## 🔹 INTERVIEW FOCUS

**Типові питання:**
- "В чому різниця IO vs NIO?"
- "Як працює Selector?"
- "Що таке ByteBuffer? Навіщо flip()?"
- "Коли використовувати memory-mapped files?"

**Follow-up:**
- "Чому FileChannel не можна використати з Selector?"
- "Як працює zero-copy?"
- "Direct vs Heap buffer — коли що?"

**Де помиляються:**
- Думають що NIO завжди швидший
- Плутають buffer modes (read/write)
- Не знають про flip()/clear()

**Задача:**
```java
// Implement efficient file copy for large files
// What approach would you use and why?
```

---

## 🔹 AGENT NOTES

> 🧠 **Додано агентом:**
> - **AsynchronousFileChannel (NIO.2):** справжній async file I/O
>   ```java
>   channel.read(buffer, position, attachment, new CompletionHandler<>(){...});
>   ```
> - **MappedByteBuffer caveat:** unmapping happens only on GC — може тримати file lock
> - **Path vs File:** `Path` immutable, підтримує різні FileSystems (zip, memory)
> - **try-with-resources:** всі Channels, Streams — AutoCloseable
> - **BufferedReader vs Scanner:** BufferedReader швидший для line-by-line, Scanner — для parsing
> - **Apache Commons IO vs NIO.2:** після Java 7 NIO.2 покриває ~90% use cases Commons IO
