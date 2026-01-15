### nologin

Stumbled about the bloat of a linked shared 'nologin' binary today.
(16kB). Linked statically, I estimate, this might be somewhere around 1MB..,

So, here's a solution, 189 Bytes, having exactly the same functionality.

The only bloat left is the elf header.

To install, copy the code below, type `base64 -d - > nologin` at the terminal,
paste the base64, hit CTRL+D, and do a `chmod a+x nologin`.


```
f0VMRgIBAQAAAAAAAAAAAAIAPgABAAAAeYAECAAAAABAAAAAAAAAAAAAAAAAAAAAAAAAAEAAOAAB
AAAAAAAAAAEAAAAFAAAAAAAAAAAAAAAAgAQIAAAAAACABAgAAAAAvQAAAAAAAAC9AAAAAAAAAAAQ
AAAAAAAAw78BAAAAvpOABAi6KQAAAIn4DwW4PAAAAA8FVGhpcyBhY2NvdW50IGlzIGN1cnJlbnRs
eSBub3QgYXZhaWxhYmxlLgoA
```

