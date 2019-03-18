---
title: 'Java-HashMap笔记'
date: 2016-10-10
tags: 
  - java
  - code
--- 

#### 看到几篇不错的博客，关于hashmap的原理：

[Java 8：HashMap的性能提升](http://www.importnew.com/14417.html)

[Java HashMap工作原理及实现](http://yikun.github.io/2015/04/01/Java-HashMap%E5%B7%A5%E4%BD%9C%E5%8E%9F%E7%90%86%E5%8F%8A%E5%AE%9E%E7%8E%B0/)

#### 关键词

```
   static final int hash(Object key) {
        int h;
        return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);//为了降低碰撞几率
    }
```

bucket的含义： 就是table，一个数组，每个数组是一个链表或者红黑树（java8）;链表的元素是Node：  
`static class Node<K,V> implements Map.Entry<K,V> `

capacity的含义：  
简单的说，Capacity就是bucket的大小，Load factor就是bucket填满程度的最大比例。如果对迭代性能要求很高的话不要把capacity设置过大，也不要把load factor设置过小。当bucket中的entries的数目大于capacity*load factor时就需要调整bucket的大小为当前的2倍。

resize的技巧：   
bucket的扩展是2的次幂扩展的，所以扩展后的元素的index要么是原来位置，要么是原来位置+原来的容量大小值（16 ，32，64，，，），取决于hash值的再高一位，因为(n-1)&hash,n-1在扩展后多了一个1，hash对应的位将会决定index结果对应位是1还是0；


#### hashmap的特点：  
基于Map接口实现、允许null键/值、非同步、不保证有序(比如插入的顺序)、也不保证序不随时间变化。
