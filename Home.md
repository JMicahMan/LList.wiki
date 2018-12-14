| Juan Manzanares |
| :---          	|
| s188041       	|
| Code Design and Data Structure  |

## I. Requirements

1. Description of Problem

	- **Name**: Linked List

	- **Problem Statement**: Create a linked list class
	- **Problem Specifications**: The class must implement a Linked List and support the following methods

       - pushfront(value) - add a new value to the front of the list
       - pushBack(value) - add a new value to the end of the list
       - insert(iterator, value) - add a new value one-past the specified iterator location
       - begin() - return an iterator to the first element
       - end() - return an iterator to a null element
       - first() - return the first elements by value, assert if no elements
       - last() - return the last elements by value, asset if no elements
       - count() - return how many elements exists in the list
       - erase(iterator) - remove an element by its iterator
       - remove(value) - remove all elements with matching value
       - popBack() - remove the last element
       - popFront() - remove the first element
       - empty() - return a Boolean, true if the list is empty, false otherwise
       - clear() - remove all elements from the list

2. Input Information
- N/A

3. Output Information
- List will be printed if print function is used
   
4. User Interface Information
	-N/A

## II. Design

1. _System Architecture_

| 
|:-----------
| **nodeType<T>**
        +info:T
        +*nextLink:nodeType<T>

  **linkedListIterator<T>**

        +linkedListIterator()
        +linkedListIterator(nodeType<T>*)
        +operator*():T
        +operator++():linkedListIterator<T>
        +operator==(const linkedListIterator<T>&)const:bool
        +operator!=(const linkedListIterator<T>&)const:bool
        
        -*current:nodeTypr<T>

| **linkedListType<T>**

        #count:int
        #first:nodeType<T>*
        #last:nodeType<T>*
        +operator=(const linkedListType<T>&):const linkedListBase<T>&
        +initializeList():void
        +isEmptyList()const:bool
        +print()const:void
        +length()const:int
        +search(const T&)=0:bool
        +insertFirst(const T&)=0:void
        +insertLast(const T&)=0:void
        +deleteNode(const T&)=0:void
        +destroyList():void
        +front()const:T
        +back()const:T
        +begin():linkedListIterator<T>
        +end():linkedListIterator<T>
        +linkedListType()
        +linkedListType(const linkedListIterator<T>&)

        -copyList(const linkedListType<T>&):void

  **LlistExtender**
  
        + search(const Type&)const override:bool
        + insertFirst(const Type&) override:void
        + insertLast(const Type&) override:void
        + deleteNode(const Type&) override:void    



|
|:------------
|
|

2. _User Interface GIF_

- N/A

1. _Object Information_
 	- Class
    	-  **Name**:nodeType
        	-  Description: holds data for the nodes throughout the list
        	- Base Class: N/A
        	- **Attributes**:
            	- Name:info
                	- Description:holds the numerical data that goes inside each node
                	- Type:T
                	- Range of Acceptable Values:T values
            - **Attributes**:
                  - Name:nextLink
                	- Description:points to a nodeType<T>
                	- Type: nodeType
                	- Range of Acceptable Values: nodeType values         



    - Class
    	-  **Name**:linkedListIterator
        	-  Description: iterator for a linked list
        	- Base Class: N/A
        	- **Attributes**:
            	- Name:current
                	- Description:current node in the list 
                	- Type:nodeType<T>*
                	- Range of Acceptable Values:any values within nodes in the list
        	- **Operations**:
            	- Prototype:linkedListIterator();
                	- Description:Constructor
                	- Pre-Condition:N/A
                	- Post-Condition:current becomes nullptr
                	- Visibility:Public
            - **Operations**:
            	- Prototype:linkedListIterator(nodeType<T>)
                	- Description:Constructor with an argument list
                	- Pre-Condition:N/A
                	- Post-Condition:current becomes the argument
                	- Visibility:Public    
            - **Operations**:
            	- Prototype:operator*(nodeType<T>)
                	- Description::Overloaded dereference operator
                	- Pre-Condition:N/A
                	- Post-Condition:returns current
                	- Visibility:Public  
            - **Operations**:
            	- Prototype:operator++()
                	- Description::Overloaded increment operator
                	- Pre-Condition:N/A
                	- Post-Condition:moves current to next node
                	- Visibility:Public
            - **Operations**:
            	- Prototype:operator==(const linkedListIterator<T>&)
                	- Description::Overload equality operator
                	- Pre-Condition:N/A
                	- Post-Condition:True or false wether the currents on two list are the same
                	- Visibility:Public
        	- **Operations**:
            	- Prototype:operator!=(const linkedListIterator<T>&)
                	- Description::Overload inequality operator
                	- Pre-Condition:N/A
                	- Post-Condition:True or false wether the currents on two list are the same
                	- Visibility:Public

    	-  **Name**:linkedListType
        	-  Description: The main linked list class
        	- Base Class: N/A
        	- **Attributes**:
            	- Name:count
                	- Description:the number of nodes in the list
                	- Type:int
                	- Range of Acceptable Values:int values
            - **Attributes**:
            	- Name:first
                	- Description:the first node in list
                	- Type:nodeType<T>
                	- Range of Acceptable Values:nodeType values
            - **Attributes**:
            	- Name:last
                	- Description:the last node in list
                	- Type:nodeType<T>
                	- Range of Acceptable Values:nodeType values

        -  **Name**:linkedListExtender
        	-  Description:class where all the virtual functions from linked list are
        	- Base Class: linkedListType
        	
        

            	               	 
## III Implementation Documentation

**nodeType.h**
```c++
#pragma once
#include <iostream>

template <typename T>
struct nodeType
{
	T info;
	nodeType <T> *nextLink;
};
```

**linkedListIterator**
```c++
#pragma once
#include "nodeType.h"

template <typename T>
class linkedListIterator
{
private:
	nodeType <T> *current;

public:
	linkedListIterator();

	linkedListIterator(nodeType<T>*);

	T operator*();

	linkedListIterator<T> operator++();

	bool operator==(const linkedListIterator<T>&) const;

	bool operator!=(const linkedListIterator<T>&) const;

};

template<typename T>
linkedListIterator<T>::linkedListIterator()
{
	current = nullptr;
}

template<typename T>
linkedListIterator<T>::linkedListIterator(nodeType<T>* node)
{
	current = node;
}

template<typename T>
T linkedListIterator<T>::operator*()
{
	return this->current->info;
}

template<typename T>
linkedListIterator<T> linkedListIterator<T>::operator++()
{
	this->current = this->current->nextLink;
	return *this;
}

template<typename T>
bool linkedListIterator<T>::operator==(const linkedListIterator<T>& other) const
{
	return this->current == other.current;
}

template<typename T>
bool linkedListIterator<T>::operator!=(const linkedListIterator<T>& other) const
{
	return this->current != other.current;

}

```

**linkedList.h**
```c++
#pragma once
#include <iostream>
#include "nodeType.h"
#include "LlistIterator.h"


template <typename T>
class linkedListType
{

protected:
	int count;

	nodeType <T> *first;

	nodeType <T> *last;

public:
	const linkedListType<T>& operator = (const linkedListType<T>& other);

	void initializeList();

	bool isEmptyList() const;

	void print() const;

	int length() const;
	
	virtual bool search(const T&)const = 0;
	virtual void insertFirst(const T&) = 0;
	virtual void insertLast(const T&) = 0;
	virtual void deleteNode(const T&) = 0;

	void destroyList();
	
	T front() const;

	T back() const;


	linkedListIterator<T> begin();

	linkedListIterator<T> end();

	linkedListType();

	linkedListType(const linkedListIterator<T>&);




private:
	void copyList(const linkedListType<T>&);

};

template<typename T>
const linkedListType<T>& linkedListType<T>::operator=(const linkedListType<T>& other)
{
	copyList(other);
	return *this;
}

template<typename T>
void linkedListType<T>::initializeList()
{
	first = nullptr;
	last = nullptr;
	count = 0;
}


template<typename T>
bool linkedListType<T>::isEmptyList() const
{

	if (count == 0)
		return true;
	else
		return false;
}

template<typename T>
void linkedListType<T>::print() const
{
	nodeType <T> *current = first;
	while (current != last->nextLink)
	{
		std::cout << current->info << std::endl;
		current = current->nextLink;
	}
}

template<typename T>
int linkedListType<T>::length() const
{
	return count;
}


template<typename T>
void linkedListType<T>::destroyList()
{
	if (isEmptyList() == false)
	{
		for (int i = 0; i<count; i++)
		{
			deleteNode(first->info);
		}
	}
}

template<typename T>
T linkedListType<T>::front() const
{
	return first->info;
}

template<typename T>
T linkedListType<T>::back() const
{
	return last->info;
}

template<typename T>
linkedListIterator<T> linkedListType<T>::begin()
{
	return linkedListIterator<T>(first);
}

template<typename T>
linkedListIterator<T> linkedListType<T>::end()
{
	return linkedListIterator<T>(last);
}

template<typename T>
linkedListType<T>::linkedListType()
{
	initializeList();
}

template<typename T>
linkedListType<T>::linkedListType(const linkedListIterator<T>& other)
{
	initializeList();
	copyList(other);
}

template<typename T>
void linkedListType<T>::copyList(const linkedListType<T>& other)
{
	destroyList();
	nodeType <T> *temp = other.first;
	while (temp != other.last->nextLink)
	{
		insertLast(temp->info);
		temp = temp->nextLink;
	}
}

```
**LlistExtender.h**
```c++
#pragma once
#include "linkedList.h"


template <class Type>
class linkedListExtender : public linkedListType<Type>
{
public:
	bool search(const Type&) const override;
	void insertFirst(const Type&) override;
	void insertLast(const Type&) override;
	void deleteNode(const Type&) override;
};

template<class Type>
bool linkedListExtender<Type>::search(const Type & other) const
{
	nodeType<Type> *temp = this->first;

	while (temp != this->last && temp->info != other)
	{
		temp = temp->nextLink;
		if (temp->info == other)
		{
			return true;
		}
		
	}
		return false;
}

template<class Type>
void linkedListExtender<Type>::insertFirst(const Type & other)
{
	if (this->isEmptyList() == true)
	{
		nodeType<Type> *temp = nullptr;
		temp = new nodeType<Type>;
		temp->info = other;
		this->first = temp;
		this->last = temp;
		this->count++;
	}
	
	else
	{
		nodeType<Type> *temp = nullptr;
		temp = new nodeType<Type>;
		temp->info = other;
		temp->nextLink = this->first;
		this->first = temp;
		this->count++;
	}
}

template<class Type>
void linkedListExtender<Type>::insertLast(const Type & other)
{
	if (this->isEmptyList() == true)
	{
		nodeType<Type> *temp = nullptr;
		temp = new nodeType<Type>;
		temp->info = other;
		this->first = temp;
		this->last = temp;
		this->count++;
	}

	else
	{
		nodeType<Type> *temp = nullptr;
		temp = new nodeType<Type>;
		temp->info = other;
		this->last -> nextLink = temp;
		this->last = temp;
		this->count++;
	}

}

template<class Type>
 void linkedListExtender<Type>::deleteNode(const Type & other)
{

	 nodeType<Type> *temp = this->first;
	 nodeType<Type> *parent = this->first;
	 
	 if (this->first->info == other)
	 {
		 this->first = temp->nextLink;
		 delete temp;
	 }

	 else if (this->last->info == other)
	 {
		 while (temp != this->last)
		 {
			 parent = temp;
			 temp = temp->nextLink;
		 }

		 this->last = parent;
		 delete temp;
	 }
	 else
	 {
		 while (temp != this->last && temp->info != other)
		 {
			 parent = temp;
			 temp = temp->nextLink;
			 if (temp->info == other)
			 {
				 parent->nextLink = temp->nextLink;

				 delete temp;
				 return;
			 }

		 }
	 }
}

```
**Source.cpp**
```c++

#include "LlistExtender.h"
#include "LlistIterator.h"


int main()
{

	linkedListExtender<int> testList;

	// expected first 10, nextLink 19, nextLink 15, nextLink 11, nextLink 7
	testList.insertFirst(7);
	testList.insertFirst(11);
	testList.insertFirst(15);
	testList.insertFirst(19);
	testList.insertFirst(10);

	// resualts first 10, nextLink 19, nextLink 15, nextLink 11, nextLink 7


	// expected first 10, nextLink 19, nextLink 15, nextLink 11, nextLink 7, nextLink 14
	testList.insertLast(14);

	// resualt first 10, nextLink 19, nextLink 15, nextLink 11, nextLink 7, nextLink 14

	// expected deletes 15 and list remains readable

	testList.deleteNode(15);
	
	// resualt deletes 15 and list remains readable

	// expected search finds 11 and returns true

	testList.search(11);

	// resualt search finds 11 and returns true




	//expected create a new list with the same values as the assined list


	linkedListExtender<int> testList2;


	testList2 = testList;

	//resualt create a new list with the same values as the assined list

	//expected print 10, 19, 11, 7, and 14 to console

	testList2.print();

	//resualt print 10, 19, 11, 7, and 14 to console


	//expecded will return the length of the list

	testList2.length();

	//resualt will return the length of the list

	//expected destroy testList2

	//testList2.destroyList();

	//resualt destroy testList2

	//expected return first

	testList2.front();

	//resualt return first

	//expected return last

	testList2.back();

	//resualt return last

	//expected return the iterator pointing to first

	testList2.begin();

	//resualt return the iterator pointing to first

	//expected return the iterator pointing to last

	testList2.end();

	//resualt return the iterator pointing to last

	//expected return the info inside current

	linkedListIterator<int> testIterator = testList2.begin();

	*testIterator;

	//resualt return the info inside current

	//expected move current over to next node

	++testIterator;

	//resualt move current over to next node

	//expect return false
	linkedListIterator<int> testIterator2 = testList2.begin();

	testIterator == testIterator2;

	//resualt return false

	//expect return true

	testIterator != testIterator2;

	//resualt return true

	//done testing
	system("pause");
	return 0;

```

