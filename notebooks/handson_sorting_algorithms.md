(handson-sortingalgos)=
# Sorting algorithms

Sorting objects is a common task in software development.
Even if most of the algorithms are already implemented, either as
built-in resource in the language or inside a public package, it is
interesting to look at their differences and how they work.

There exist many different
[sorting algorithms](https://en.wikipedia.org/wiki/Sorting_algorithm),
each having its advantages, depending on the context:

- Average, worst and best time complexities.
- Stability.
- Memory usage.
- Parallelization.
- ...

## Tests

Write the tests first:

- Use simple cases for your tests: two small strings to sort, then
  three, etc.
- Test on longer strings.
- Test with special characters: space, punctuations, apostrophe, ...
- Do not forget to test borderline cases like an empty list and a
  single string.

## Objective

Implement one of the following algorithms for sorting a list of
character strings:

- The [Bubble sort](https://en.wikipedia.org/wiki/Bubble_sort) uses
  an exchange method: at each pass we exchange two adjacent elements
  if they are not in the right order.
- The [Heap sort](https://en.wikipedia.org/wiki/Heapsort) uses a
  selection method: at each turn, the highest element is selected.
- The [Insertion sort](https://en.wikipedia.org/wiki/Insertion_sort)
  uses an insertion method: at each turn an element is inserted at
  its right place.
- The [Merge sort](https://en.wikipedia.org/wiki/Merge_sort) uses a
  recursive merging method, in which sorted sub-lists are merged
  together. It makes a copy of the original array in order to speed
  up the algorithm.
- The [In-place merge sort](https://en.wikipedia.org/wiki/Merge_sort#In-place_merge_sort)
  uses a recursive merging method, in which sorted sub-lists are
  merged together. No copy is used, elements of the array are moved
  [in-place](https://en.wikipedia.org/wiki/In-place_algorithm).
- The [Quick sort](https://en.wikipedia.org/wiki/Quicksort) uses a
  recursive partitioning method, in which a pivot value is chosen
  and values are divided in two blocks: the values smaller than the
  pivot and the values greater than the pivot.

Here is a list of words to sort
[words_to_sort.txt](media/words_to_sort.txt), with the expected
result [sorted_words.txt](media/sorted_words.txt).
