# Insertion Sort
``` InsertionSort(int[] arr)
  
 -1-   FOR i = 1 to arr.length
    
 -2-     int j <-- i - 1
 -3-     int temp <-- arr[i]
      
 -4-    WHILE j >= 0 AND temp < arr[j]
 -5-       arr[j + 1] <-- arr[j]
 -6-       j <-- j - 1
        
 -7-     arr[j + 1] <-- temp 
```

## Overview
The insertion sort algorithm starts at the beginning of an array, and makes its way to the back. For each element that it visits, it sawps that element as far toward the front as it can. It stops swapping once the element in front of the active element is indeed smaller than that active element. 

## Line 1
The pseudo code indicates that every element in the array will get the opportunity to be the active element, with the exception of the first element. This is because there is no element in front of the first one, so no scooting would occur if i=0. 

## Line 2
This line sets j equal to the element directly in front of the active element

## Line 3
This line stores the element in front of the active element. This allows the swap to occur. The element in the target destination must be saved so that it can replace the value of the active element after it's been copied to its destination. 

## Line 4 (SWAPPING PHASE)
This line sets the condition for swapping. It ensures the primary swap condition is met (that the active element is indeed less than the one in front of it) and that the active element is not actually at the front of the line.

## Line 5
Takes the element in front of the active element and puts it in the active elements previous position.

## Line 6
Refocuses to the element in front of the new target location

## Line 7
Saves a new temp variable to swap. 

