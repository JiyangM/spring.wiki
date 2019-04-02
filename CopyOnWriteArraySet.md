##### CopyOnWriteArraySet内部实现原理同CopyOnWriteArrayList相同，通过ReentrantLock实现。
修改数据时需要重新拷贝，读取数据不加锁，直接读取元数据，保证了最终数据的一致性，不能保证实时一致性。