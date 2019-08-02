###等待两个异步任务结束

```java
CompletableFuture<Void> future1 = CompletableFuture.runAsync(() -> {

            try {
                System.out.println("f1 开始");
                Thread.sleep(4000L);
                System.out.println("f1 睡完");
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        });
        CompletableFuture<Void> futur2 = CompletableFuture.runAsync(() -> {

            try {
                System.out.println("f2 开始");
                Thread.sleep(2000L);
                System.out.println("f2 睡完");
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        });

        CompletableFuture.allOf(futur2,future1).join();
```

```java
f1 开始
f2 开始
f2 睡完
f1 睡完
```

### 具有返回值的异步任务

```java
Person person = new Person();
        CompletableFuture<Person> personCompletableFuture1 =
            CompletableFuture.completedFuture(person).thenApplyAsync(person1 -> {
                try {
                    System.out.println("f1 开始");
                    Thread.sleep(2000L);
                    System.out.println("f1 睡完");
                    person1.setAge(20);
                } catch (InterruptedException e) {

                }
                return person;
            });

        CompletableFuture<Person> personCompletableFuture2 =
            CompletableFuture.completedFuture(person).thenApplyAsync(person1 -> {
                try {
                    System.out.println("f2 开始");
                    Thread.sleep(4000L);
                    System.out.println("f2 睡完");
                    person1.setName("df");
                } catch (InterruptedException e) {

                }
                return person;
            });

        CompletableFuture.allOf(personCompletableFuture1,personCompletableFuture2).join();
        System.out.println(person.toString());
```

```java
f1 开始
f2 开始
f1 睡完
f2 睡完
```
