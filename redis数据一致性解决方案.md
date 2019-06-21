方案一：

spring-data-redis 配合Spring的缓存注解 @Cacheable  @CachePut @CacheEvict，数据更新后调用接口方法进行缓存的异步更新操作。

方案二：

CacheDao 定义DataChangeObserver观察者用于清除缓存，当某些数据进行更新操作的时候，添加一个观察者实例。