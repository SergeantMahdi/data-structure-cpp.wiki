# What's Linked List?
It's a way to store a collection of data like numbers, where each data is part of a chain. instead of being stored one after another in the memory, each item is placed in a node located at a diffrent memory address (Unlike [Array](https://github.com/SergeantMahdi/Data_Structure_CPP/wiki/Array) it's not contiguous) <br/>
There are two types of linked list:
1. Singly Linked List

![Singly Linkedlist](https://raw.githubusercontent.com/SergeantMahdi/Data_Structure_CPP/7244791065b2e61c4fb19bd8002e4a7be643f85b/media/linkedlist/SinglyLinkedList.svg)
 
2. Doubly Linked List

![Doubly Linkedlist](https://raw.githubusercontent.com/SergeantMahdi/Data_Structure_CPP/7244791065b2e61c4fb19bd8002e4a7be643f85b/media/linkedlist/DoublyLinkedList.svg)

## What's Node?
It's an object which holds data and addresses.<br/>
There are two types of nodes:
1. Singly: this type stores two things
> Data <br/>
> Address of the next node

2. Doubly: this type stores three things
> Data <br/>
> Address of the next node <br/>
> address of the previous node

[See My Custom Node Structure](https://github.com/SergeantMahdi/Data_Structure_CPP/tree/main/DataStructure/source/Node)

![Singly Node](https://raw.githubusercontent.com/SergeantMahdi/Data_Structure_CPP/7244791065b2e61c4fb19bd8002e4a7be643f85b/media/linkedlist/Node.svg)

## Adding a New Data Into Linked List:
When you add new data to a linked list, you're creating a new node and linking it into the chain. <br/>
1. Create a new Node.
2. Set the new node’s pointer to the next node (or to null if it's going at the end) <br/>
3. Update the previous node's pointer to link to the new node.

![Adding new data into linkedlist](https://raw.githubusercontent.com/SergeantMahdi/Data_Structure_CPP/7244791065b2e61c4fb19bd8002e4a7be643f85b/media/linkedlist/AddingSignlyLinkedList.svg)


You can see how to code this process in [My Custom Linked List Class](https://github.com/SergeantMahdi/Data_Structure_CPP/blob/main/DataStructure/source/LinkedList/List.h)


## My Custom Doubly Linked List Class
This file you'll see how to code doubly linked list:

[My Custom Linked List Class](https://github.com/SergeantMahdi/Data_Structure_CPP/blob/main/DataStructure/source/LinkedList/List.h)
