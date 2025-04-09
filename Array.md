# What's Array?

array is a collection of values with the similar type in a contiguous memory location.
there are two types of array: dynamic and static.

![Array Example](https://raw.githubusercontent.com/SergeantMahdi/Data_Structure_CPP/cc3eafc2ddb6fa62c2c8f4de2f607fdcf237496a/media/array/Array.svg)

## What's Static Array?
Static arrays has a fixed size which means you have to specify the number of elements at compile time and once you set the size of the array, it can't be changed.

### What Are The Advantages Of Using Static Array:
* Faster than dynamic array.
* Values will be stored in the stack memory

### What Are The Disadvantages Of Using Static Array:
* The size of array must be specified at complie time.

```C++

int main() {
	int array[5];
        // Or you can use std::array<type, size> which gives you more helpful methods

        for (int i = 0; i < 5; i++) {
                array[i] = i + 1;
        }

	for (int i = 0; i < 5; i++) {
		std::cout << "[" << &array[i] << "]: " << array[i] << std::endl;
	}
} 

```

## What's Dynamic Array?
Dynamic array is a data structure allows us to add and remove data into an array without having a fixed size.
A good example of this data structure is **Vector**. You want to use Dynamic array usually when you don't know how many the added values would be.

![Dynamic array](https://raw.githubusercontent.com/SergeantMahdi/Data_Structure_CPP/e7a43cda791410ef829c69265b3ece4b261570ca/media/array/DynamicArray.svg)

### What Are The Advantages Of Using Dynamic Array:
* You don't need to specify the number of elements.

### What Are The Disadvantages Of Using Dynamic Array:
* It's slower than static array due to heap allocation.

```C++
int main() {
	std::vector<int> dynamicArray;

	int amountOfData = 1000;

	for (int i = 0; i < amountOfData; i++) {
		dynamicArray.push_back(i);
	}

       	for (int i = 0; i < amountOfData; i++) {
		std::cout << "[" << &dynamicArray[i] << "]: " << dynamicArray[i] << std::endl;
	}

} 

```
>[!TIP]
> ``` std::array<Type, Size> ``` is a static array
>
> ``` std::vector<Type> ``` is a dynamic array

## My Custom Vector Class

in this repository you see how vector works:

[My Custom Vector Class](https://github.com/SergeantMahdi/Data_Structure_CPP/tree/main/DataStructure/source/Vector)