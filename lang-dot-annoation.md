- #### @Documented 表示使用该注解的元素应被javadoc或类似工具文档化.如果一个类型声明添加了 Documented 注解，那么它的注解会成为被注解元素的公共API的一部分。
```java
@Documented
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.ANNOTATION_TYPE)
public @interface Documented {
}
```

- #### @Inherited 表示一个注解类型会被自动继承。只能用在类上。被该注解标注的注解类 子类继承时，将继承父类的注解。

```java
@Documented
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.ANNOTATION_TYPE)
public @interface Inherited {
}
```

- #### @Repeatable 表示课重复的注解，比如再角色系统中，一个方法可以被多个角色使用。
```java
@Repeatable(value = Roles.class)
	public static @interface Role {
		String name() default "doctor";
	}
 
	@Target(ElementType.TYPE)
	@Retention(RetentionPolicy.RUNTIME)
	public static @interface Roles {
		Role[] value();
	}
	
	@Role(name = "doctor")
	@Role(name = "who")
	public static class RepeatAnn{
		
	}
	
	@Roles({@Role(name="doctor"),
			@Role(name="who")})
	public static class Annotations{
		
	}

```
