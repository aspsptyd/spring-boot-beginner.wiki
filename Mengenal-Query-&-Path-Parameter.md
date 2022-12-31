## Query Parameter
Mengembalikan nilai yang dikirimkan dan ditampilkan pada client 

```java
    /*
     * Query Parameter
     * */
    @GetMapping(path = "/say-hello")
    public String sayHellotoMe(@RequestParam("name") String name) {
        return "Welcome " + name;
    }
```

<img width="894" alt="Screen Shot 2022-12-31 at 08 34 33" src="https://user-images.githubusercontent.com/98740335/210121108-13ffe209-bd6d-48bb-a661-dab36de03996.png">

## Path Parameter
Mengembalikan nilai yang dikirimkan dan ditampilkan pada client

```java
    /*
     * Path Parameter
     * */
    @GetMapping(path = "/say-hello2/{name}")
    public String sayHellotoMe2(@PathVariable("name") String name) {
        return "Welcome " + name;
    }
```

<img width="894" alt="Screen Shot 2022-12-31 at 08 40 00" src="https://user-images.githubusercontent.com/98740335/210121239-9171ab97-c92b-4c2a-b160-0d9c8d804cd3.png">
