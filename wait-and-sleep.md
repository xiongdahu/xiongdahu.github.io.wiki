---
title: 'wait-and-sleep'
date: 2016-10-10
tags: 
  - java
  - code
--- 

sleep 是线程的方法，表示暂停线程，但是不会释放锁。sleep是线程的自我管理。`Thread.sleep()/sleep(long millis)`
wait 是Object方法，该Object表示的其实是资源。在一个线程th1中，如果调用了对象的wait方法（调用wait方法必须先获得对象的锁或者monitor），那么该线程进入等待锁定池，并释放锁，直到有其他线程th2调用该对象的notify/notifyAll方法（也要先获得锁），此时如果等待池中只有刚才那个线程，那么该线程th1继续执行。注意：notify调用后不是立马释放锁，而是等待synchronized代码块执行结束才释放。

```
Object resource= ...;
synchronized (resource) {
    resource.wait();
} 

//another thread:
synchronized (resource) { resource.notify(); }
```
