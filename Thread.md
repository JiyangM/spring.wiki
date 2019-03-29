### 多线程实现方式继承Thread

```java
public class OptionT {

    public static class A extends Thread {

        @Override
        public void run() {
            System.out.println("hello");
        }
    }

    public static void main(String[] args) throws Exception {
        new OptionT.A().start();
    }
}
```