https://juejin.im/entry/58dc9af2a22b9d00585505d6

https://www.cnblogs.com/throwable/p/9139922.html

注解：

- @Builder
- @Singular (增加对集合的操作)
- @NonNull
- @Getter和@Setter
- @ToString
- @EqualsAndHashCode
- @NoArgsConstructor, @RequiredArgsConstructor，@AllArgsConstructor
- @Data (@ToString, @EqualsAndHashCode, @Getter / @Setter 和 @RequiredArgsConstructor)


###  @CleanUp

你可以使用@Cleanup来确保在代码执行路径退出当前范围之前自动清理给定的资源，一般使用在流的局部变量的关闭。可以通过value()指定关闭资源的方法名，注意，关闭资源的方法必须是无参void方法，默认的关闭资源方法名称是"close"。

```java
public class CleanupExample {
  public static void main(String[] args) throws IOException {
    @Cleanup InputStream in = new FileInputStream(args[0]);
    @Cleanup OutputStream out = new FileOutputStream(args[1]);
    byte[] b = new byte[10000];
    while (true) {
      int r = in.read(b);
      if (r == -1) break;
      out.write(b, 0, r);
    }
  }
}
```