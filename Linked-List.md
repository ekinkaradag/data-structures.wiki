## Content
- [Implementation](#Implementation)
- [Methods](#Methods)
  - [`size()`](#size)
  - [`isEmpty()`](#isEmpty)
  - [`insertToStart(element)`](#insertToStart)
  - [`insertToEnd(element)`](#insertToEnd)
  - [`remove(index, element)`](#remove)
  - [`find(element)`](#find)
  - [`getElementByIndex(index)`](#getElementByIndex)
  - [`reverse()`](#reverse)
  - [`hardCopyUsing(obj, printProcess)`](#hardCopyUsing)
  - [`printToConsole()`](#printToConsole)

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
It takes an element, makes a [`SingleLinkNode`](https://github.com/ekinkaradag/data-structures/wiki/Single-Link-Node) out of it and inserts the [`SingleLinkNode`](https://github.com/ekinkaradag/data-structures/wiki/Single-Link-Node) at the beginning of the linked list.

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
It takes an element, makes a [`SingleLinkNode`](https://github.com/ekinkaradag/data-structures/wiki/Single-Link-Node) out of it and inserts the [`SingleLinkNode`](https://github.com/ekinkaradag/data-structures/wiki/Single-Link-Node) at the end of the linked list.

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

### <a name="find"></a>`find(element)`
It finds the specified element's first occurrence in the linked list and returns its index.

**Example:**
```python
customList = LinkedList(["Orange", "Banana", "Apple", "Banana"])

# Find "Banana" which the Linked List has 2 of them.
index = customList.find("Banana")
print(index)

# Find another element which is unique
index = customList.find("Apple")
print(index)
```

**Output:**
```
1
2
```
---
<br>

### <a name="getElementByIndex"></a>`getElementByIndex(index)`
It returns the element of the linked list by passing the specified index as an argument.

**Example:**
```python
customList = LinkedList(["Orange", "Banana", "Apple", "Banana"])

# Get the element which is located at index 0
element = customList.getElementByIndex(0)
print(element)

# Get the element which is located at index 3
element = customList.getElementByIndex(3)
print(element)
```

**Output:**
```
Orange
Banana
```
---
<br>

### <a name="reverse"></a>`reverse()`
It reverses  the linked list's order.

**Example:**
```python
customList = LinkedList([1, 2, 3])
customList.printToConsole()  #Print out the linked list in its current order
print("---")
customList.reverse()         # Reverse the linked list
customList.printToConsole()  #Print out the linked list in its current order
```

**Output:**
```
1
2
3
---
3
2
1
```
---
<br>

### <a name="hardCopyUsing"></a>`hardCopyUsing(obj, printProcess=False)`
It removes all the existing content from the current linked list and copies the contents of another linked list which is passed as an argument (`obj`).

printProcess argument is `False` by default. If you pass this argument as `True`, it prints out every element copied to the list in real-time to the console. It is only recommended to pass this argument as `True` in debugging scenarios.

**Example:**
```python
customList_one = LinkedList([1, 2, 3])
customList_two = LinkedList(["Orange", "Banana", "Apple", "Banana"])

print("Copying process:")
customList_one.hardCopyUsing(customList_two, printProcess=True) # Prints out the process as well
print("---\ncustomList_one:")
customList_one.printToConsole()
print("---\ncustomList_two:")
customList_two.printToConsole()
```

**Output:**
```
Copying process:
Orange
Banana
Apple
Banana
---
customList_one:
Orange
Banana
Apple
Banana
---
customList_two:
Orange
Banana
Apple
Banana
```
---
<br>

### <a name="printToConsole"></a>`printToConsole()`
It prints out the current linked list to the console in its current order.

**Example:**
```python
customList = LinkedList(["Orange", "Banana", "Apple", "Banana"])

customList.printToConsole()
```

**Output:**
```
Orange
Banana
Apple
Banana
```

