---
title: 'spring-@modelAttribute总结'
date: 2016-10-10
tags: 
  - java
  - code
--- 

#### @modelAttribute
this annotated method will executed before any handler method. and the return value/object will expose to the Request Scope. this mean you can access the return value in all handler methods in this controller, via a parameter in handler method-- Model model. the model will be copied to HttpServletRequest before render the view page.

@SessionAttribute is same as the above one,except the scope is session.

[understanding-spring-mvc-model-and-session-attributes](http://www.intertech.com/Blog/understanding-spring-mvc-model-and-session-attributes/)
