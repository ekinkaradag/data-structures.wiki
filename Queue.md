## Content
- [Implementation](#Implementation)
- [Methods](#Methods)
  - [`size()`](#size)
  - [`isEmpty()`](#isEmpty)
  - [`enQueue(element)`](#enQueue)
  - [`deQueue()`](#deQueue)
  - [`front()`](#front)
  - [`rear()`](#rear)
  - [`find(element)`](#find)
  - [`printToConsole()`](#printToConsole)

## <a name="Implementation"></a>Implementation
First of all, import the `Queue` class. If the `Lib` folder is in the same location as the python script you are writing:
```python
from Lib.Queue import Queue
```

<br>

Then initiate your `Queue` with a variable:
```python
que = Queue()
```

Or, if you want to initiate your `Queue` with an already existing `list`:
```python
que = Queue([1, 2, 3])
```

## <a name="Methods"></a>Methods
### <a name="size"></a>`size()`
It returns the number of nodes that are in the queue.

**Example:**
```python
que = Queue()

# Add elements to the Queue
que.enQueue(1)
que.enQueue(2)
que.enQueue(3)
print(que.size())     # It will print 3
```

**Output:**
```
3
```
---
<br>

### <a name="isEmpty"></a>`isEmpty()`
It returns a boolean value, whether the queue is empty or not.

**Example:**
```python
que = Queue()
print(que.isEmpty())     # It will print True

# Add an element to the Queue
que.enQueue(1)
print(que.isEmpty())     # It will print False
```

**Output:**
```
True
False
```
---
<br>

### <a name="enQueue"></a>`enQueue(element)`
It takes an element, makes a [`DoubleLinkNode`](https://github.com/ekinkaradag/data-structures/wiki/Double-Link-Node) out of it and inserts the [`DoubleLinkNode`](https://github.com/ekinkaradag/data-structures/wiki/Double-Link-Node) at the end of the queue.

*Since `Queue` is a data structure with First In First Out (FIFO) order, you can only insert an element at the end of the queue.*

**Example:**
```python
que = Queue()

# Add elements to the Queue
que.enQueue("first")
que.enQueue("second")
que.enQueue("third")
que.printToConsole()
```

**Output:**
```
first
second
third
```
---
<br>

### <a name="deQueue"></a>`deQueue()`
It removes the element from the beginning of the queue and returns its content.

*Since `Queue` is a data structure with First In First Out (FIFO) order, you can only remove an element from the beginning of the queue.*

**Example:**
```python
que = Queue()

# Add elements to the Queue
que.enQueue("first")    #First element to enter the queue
que.enQueue("second")
que.enQueue("third")
print(que.deQueue())
print("---\nRemaining Queue:")
que.printToConsole()
```

**Output:**
```
first
---
Remaining Queue:
second
third
```
---
<br>

### <a name="front"></a>`front()`
It returns the value from the first element of the queue.

*If you were to use [`deQueue()`](#deQueue), this is the element which is going to be removed.*

**Example 1:**
```python
que = Queue(["Apple", "Orange", "Banana"])

print("First element is " + que.front())
print(que.deQueue() + " is just removed")
print("---\nRemaining Queue:")
que.printToConsole()
```

**Output 1:**
```
First element is Apple
Apple is just removed
---
Remaining Queue:
Orange
Banana
```
---
<br>

### <a name="rear"></a>`rear()`
It returns the value of the last element of the queue.

**Example:**
```python
que = Queue(["Apple", "Orange", "Banana"])

print(que.rear())
```

**Output:**
```
Banana
```
---
<br>

### <a name="find"></a>`find(element)`
It finds the first existing element in the queue and returns its index

**Example:**
```python
que = Queue(["Orange", "Banana", "Apple", "Banana"])

# Get the index of the first occurence of "Banana"
index = que.find("Banana")
print(index)
```

**Output:**
```
1
```
---
<br>

### <a name="printToConsole"></a>`printToConsole()`
It prints out the current queue to the console in its current order.

**Example:**
```python
que = Queue(["Orange", "Banana", "Apple", "Banana"])

que.printToConsole()
```

**Output:**
```
Orange
Banana
Apple
Banana
```