#### Appendable接口中定义了3个方法，如果想要实现向对象中不断append char或者序列的时候可以实现该接口重写方法。StringBuffer是其中的一个例子。


- java.lang.Appendable接口方法
- Appendable append(char c)                                   向此 Appendable 添加指定字符。
- Appendable append(CharSequence csq)           向此 Appendable 添加指定的字符序列。
- Appendable append(CharSequence csq, int start, int end)          向此 Appendable 添加指定字符序列的子序列。