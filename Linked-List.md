## Content
- [Implementation](#Implementation)
- [Methods](#Methods)
  - [`size()`](#size)
  - [`isEmpty()`](#isEmpty)
  - [`insertToStart(element)`](#insertToStart)
  - [`insertToEnd(element)`](#insertToEnd)
  - [`remove(index, element)`](#remove)
  - find(element)
  - getElementByIndex(index)
  - reverse()
  - hardCopyUsing(obj, printProcess)
  - printToConsole()

## <a name="Implementation"></a>Implementation
First of all, import the `LinkedList` class. If the `Lib` folder is in the same location as the python script you are writing:
```python
from Lib.LinkedList import LinkedList
```

<br>

Then initiate your `LinkedList` with a variable:
```python
customList = LinkedList()
```

Or, if you want to initiate your `LinkedList` with an already existing `list`:
```python
customList = LinkedList([1, 2, 3])
```

## <a name="Methods"></a>Methods
### <a name="size"></a>`size()`
It returns the number of nodes that are in the linked list.

**Example:**
```python
customList = LinkedList()

# Add elements to the Linked List
customList.insertToStart(1)
customList.insertToStart(2)
customList.insertToStart(3)
print(customList.size())     # It will print 3
```

**Output:**
```
3
```
---
<br>

### <a name="isEmpty"></a>`isEmpty()`
It returns a boolean value, whether the linked list is empty or not.

**Example:**
```python
customList = LinkedList()
print(customList.isEmpty())     # It will print True

# Add an element to the Linked List
customList.insertToStart(1)
print(customList.isEmpty())     # It will print False
```

**Output:**
```
True
False
```
---
<br>

### <a name="insertToStart"></a>`insertToStart(element)`
It takes an element, makes a [`SingleLinkNode`](https://github.com/ekinkaradag/data-structures/wiki/Single-Link-Node) out of it and inserts the [`SingleLinkNode`](https://github.com/ekinkaradag/data-structures/wiki/Single-Link-Node) at the beginning of the linked list

**Example:**
```python
customList = LinkedList()

# Add elements to the Linked List
customList.insertToStart("third")
customList.insertToStart("second")
customList.insertToStart("first")
customList.printToConsole()
```

**Output:**
```
first
second
third
```
---
<br>

### <a name="insertToEnd"></a>`insertToEnd(element)`
It takes an element, makes a [`SingleLinkNode`](https://github.com/ekinkaradag/data-structures/wiki/Single-Link-Node) out of it and inserts the [`SingleLinkNode`](https://github.com/ekinkaradag/data-structures/wiki/Single-Link-Node) at the end of the linked list

**Example:**
```python
customList = LinkedList()

# Add elements to the Linked List
customList.insertToEnd("first")
customList.insertToEnd("second")
customList.insertToEnd("third")
customList.printToConsole()
```

**Output:**
```
first
second
third
```
---
<br>

### <a name="remove"></a>`remove(index, element)`
Remove the element from the linked list either by passing the `element`'s `index`, or the `element` itself as an argument. If the `element` argument is passed and there are more than one of this `element` in the linked list, only the first occurence will be removed.

**Example 1:**
```python
customList = LinkedList([1, 2, 3, 1, 2, 3])

customList.remove(element=3)
customList.printToConsole()
```

**Output 1:**
```
1
2
1
2
3
```

**Example 2:**
```python
customList = LinkedList([1, 2, 3, 1, 2, 3])

customList.remove(index=0)
customList.printToConsole()
```

**Output 2:**
```
2
3
1
2
3
```
---
<br>