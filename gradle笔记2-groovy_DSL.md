---
title: 'gradle笔记1-理解build.gradle基本语法'
date: 2016-10-10
tags: 
  - java
  - code
--- 

前面说了会有一篇gradle tips的笔记，不过发现已经有人做了非常详细了。链接在最后。
####DSL语法
gradle使用的基于groovy中的DSL语法，所谓的dsl，就是基于groovy发明的新的“编程语言”，gradle dsl是groovy的超集，就是你可以完全使用groovy的语法，但是你还是会看到很多不是groovy语法，这时不要困惑，这些语法不过是gradle利用groovy提供的元编程能力提供的新语法。
以新建task的语法为例，在Project API中有四个重载形式：
```
Task task(String name, Closure configureClosure);
Task task(Map<String, ?> args, String name, Closure configureClosure);
Task task(Map<String, ?> args, String name) throws InvalidUserDataException;
Task task(String name) throws InvalidUserDataException;
```
但是你会看到这样的调用方式：
```
task intro(dependsOn: hello) {
   doLast { println "I'm Gradle" }  
}
```
这是dsl，具体的解析方式在[TaskDefinitionScriptTransformer](https://github.com/gradle/gradle/blob/master/subprojects/core/src/main/java/org/gradle/groovy/scripts/internal/TaskDefinitionScriptTransformer.java)

具体见我在sf的提问[gradle task method syntax in build.gradle](http://stackoverflow.com/questions/38627258/gradle-task-method-syntax-in-build-gradle/38629336?noredirect=1#comment64685234_38629336)


#### more tips
[gradle-tips](https://github.com/shekhargulati/gradle-tips/blob/master/README.md)