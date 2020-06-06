# Cpplinq Tutorial

- [Introduction](#introduction)
- [Supported Clauses](#supported-clauses)
  - [select](#select)
  - [where](#where)
  - [orderBy](#orderby)
  - [take](#take)
  - [skip](#skip)
  - [count](#count)
  - [first](#first)
  - [last](#last)
  - [sum](#sum)
  - [average](#average)
  - [join (support inner join for at most 4 tables)](#join-support-inner-join-for-at-most-4-tables)

## Introduction
cpplinq is a tool aiming to simulate .NET Framework LINQ with C++.

With cpplinq, you will be able to use SQL-like grammar to do some search in C-style arrays, 
most STL sequential lists like ``std::vector`` and ``std::list``, 
or any other container that has ``begin()`` and ``end()`` functions that return an iterator
which provides ``operator++``, ``operator--``, ``operator==``, ``operator!=`` and ``operator*``.

## Supported Clauses
### select
The ``select`` clause is used to generate a result list by selecting values from each item.

For example:

```cpp
Struct Record
{
    int x;
    int y;
};

Record records[] = { { 1, 10 }, { 2, 12 }, { 3, 11 }, { 4, 13 } };
auto result = FROM (records)
    SELECT(o.x * 3.0, o.y * o.y);
```
``result`` would then be an ``std::vector<std::tuple<double, int>>`` with value ``{ { 3.0, 100 }, { 6.0, 144 }, { 9.0, 121 }, { 12.0, 169 } }``.

### where
The ``where`` clause is used to filter list items with a given condition.

For example:

```cpp
struct Record
{
    int x;
    int y;
};

std::vector<Record> records = { { 1, 10 }, { 2, 12 }, { 3, 11 }, { 4, 13 } };
auto result = FROM (records)
    WHERE (o.x % 2 == 0)
    SELECT (o.y);
```
```result``` would be an ```std::vector<std::tuple<int>>``` whose value is ```{ { 12 }, { 169 } }```.

### orderBy
The ``orederBy`` clause is used to order the given list.
By default, it would order the list with ascending order.
You can either specify the order as descending by adding a ``DESCEND`` parameter.

For example:

```cpp
std::vector<int> numbers = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
    
auto result1 = FROM (numbers)
    WHERE (o % 2 == 0)
    ORDERBY (o)
    SELECT (o);

auto result2 = FROM (numbers)
    WHERE (o % 2 == 0)
    ORDERBY (o, DESCEND)
    SELECT (o);
```
``result1`` would be an ``std::vector<std::tuple<int>>`` with value ``{ { 2 }, { 4 }, { 6 }, { 8 }, { 10 } }``,
while value of ``result2`` would be ``{ { 10 }, { 8 }, { 6 }, { 4 }, { 2 } }``.

### take
```cpp
```
### skip
```cpp
```
### count
```cpp
```
### first
```cpp
```
### last
```cpp
```
### sum
```cpp
```
### average
```cpp
```
### join (support inner join for at most 4 tables)
```cpp
```