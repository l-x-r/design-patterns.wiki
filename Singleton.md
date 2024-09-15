# 单例设计模式（Singleton Design Pattern）

## 目的
1. 保证一个类只有一个实例
2. 为该实例提供一个全局访问节点

## 如何实现一个单例
1. 构造器需要私有化, 防止其他对象使用单例类的`new`运算符。
2. 暴露一个公共的获取单例对象的接口
3. 是否支持懒加载（延迟加载）
4. 是否线程安全

```mermaid
---
title: Singleton
---
classDiagram
    class Singleton
    Singleton <-- Singleton
    Singleton : -instance
    Singleton : -Singleton()
    Singleton : +getInstance()
```

