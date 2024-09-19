# 创建型模式
创建型模式提供了创建对象的机制，能够提升已有代码的灵活性和可复用性。

## 工厂设计模式（Factory Design Pattern）

### 简单工厂（Simple Factory）
简单工厂叫作静态工厂方法模式（Static Factory Method Pattern）。

### 工厂方法（Factory Method）
工厂方法是一种创建型设计模式，其在父类中提供一个创建对象的方法，允许子类决定实例化对象的类型。

1. Product (interface)
2. Concrete Products
3. Creator
创建者类包含与产品相关的核心业务
4. Concrete Creators


```mermaid
---
title: Factory Method
---
classDiagram
    class Product
    <<interface>> Product

    class ConcreteProductA
    class ConcreteProductB

    Product <|.. ConcreteProductA
    Product <|.. ConcreteProductB

    class Creator
    <<Abstract>> Creator
    Creator: +factoryMethod() Product
    Creator: +otherOperation()

    class ConcreteCreatorA{
      +factoryMethod() Product
    }
    class ConcreteCreatorB{
      +factoryMethod() Product
    }

    Creator <|-- ConcreteCreatorA
    Creator <|-- ConcreteCreatorB
 
    Product <.. Creator


    ConcreteProductA <.. ConcreteCreatorA
    ConcreteProductB <.. ConcreteCreatorB
```


## 单例设计模式（Singleton Design Pattern）

### 目的
1. 保证一个类只有一个实例
2. 为该实例提供一个全局访问节点

### 如何实现一个单例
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

