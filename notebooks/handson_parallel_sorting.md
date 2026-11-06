(handson-parallelsort)=
# Parallel sorting

The [Merge sort](https://en.wikipedia.org/wiki/Merge_sort) algorithm
(in-place version or not) can be used to parallelize a sort
algorithm:

1. Split the original array to sort in $N$ sub-arrays.
2. Sort the $N$ sub-arrays in parallel using any algorithm.
3. Gather the $N$ sorted sub-arrays.
4. Use the merge sort algorithm to merge the $N$ sorted sub-arrays.

## Objective

Use any of the following parallelizing techniques:

- Raw [sockets](https://en.wikipedia.org/wiki/Network_socket)
  communications: run $N$ processes that communicate through
  sockets.
- Multiprocessing: use [MPI](https://en.wikipedia.org/wiki/Message_Passing_Interface)
  or any multiprocessing library to launch $N$ processes and make
  them communicate through messages.
- [Threading](https://en.wikipedia.org/wiki/Thread_(computing)): use
  a threading library to launch $N$ threads.

## Test data

To test the program, use this list of words to sort
[words_to_sort.txt](media/words_to_sort.txt), along with the
expected result [sorted_words.txt](media/sorted_words.txt).
