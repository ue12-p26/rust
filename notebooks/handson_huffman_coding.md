(handson-huffmancoding)=
# Huffman coding

The [Huffman coding](https://en.wikipedia.org/wiki/Huffman_coding) is
a lossless data compression algorithm that assigns variable-length
binary codes to input characters, with shorter codes assigned to more
frequent characters. This results in a more efficient representation
of the data, reducing the overall size of the encoded message. The
algorithm uses a binary tree structure, known as a *Huffman tree*, to
generate the codes based on character frequencies. See the
[Huffman coding explained](https://www.youtube.com/watch?v=co4_ahEDCho)
video explanations.

In {numref}`fig-huffman-coding-ex`, we see the binary tree (more
precisely the [Max heap](https://en.wikipedia.org/wiki/Heap_(data_structure)))
built from symbols `A`, `B`, `C`, `D`, and `E` and their weights
(number of occurences in the text).
From that we can deduce the binary codes to attribute to each symbol,
by reading the final tree from top to bottom, assigning a `0` value to
each left branch and a `1` value to each right branch. See
{numref}`tab-huffman-coding-ex` for the result.

:::{figure} media/huffman_code_alg.png
:name: fig-huffman-coding-ex
:alt: Huffman coding example
:width: 30%

Huffman coding example (Wikipedia)
:::

:::{list-table} Huffman coding example
:name: tab-huffman-coding-ex
:header-rows: 1
:align: center

* - Symbol
  - `A`
  - `B`
  - `C`
  - `D`
  - `E`
* - Encoding
  - `0`
  - `100`
  - `101`
  - `110`
  - `111`
:::

## Objective

We want to write the following command line programs:

- `huff-encode`: Encode a text file.
- `huff-decode`: Decode an encoded file.

## Input data

Here is a file usable as an input for the Huffman encoding:
[droits_de_l_homme.txt](media/droits_de_l_homme.txt).

## Encoding

The `huff-encode` program takes an input text file, computes the
encoding and writes a compressed version of the file (binary format).

The program should take the following command line arguments:

- `-i/--input <file>`: The input text file to encode.
- `-o/--output <file>`: The encoded output binary file.

The program should print the following statistics:

- Compression ratio (encoded size / original size).
- The time taken to perform the encoding.

## Decoding

The `huff-decode` program takes an encoded binary file and
reconstructs the original text file.

The program should take the following command line arguments:

- `-i/--input <file>`: The encoded input binary file to decode.
- `-o/--output <file>`: The decoded output text file.

The program should print the following statistics:

- The time taken to perform the decoding.

## Hints

- Start by calculating the frequency (number of occurences) of each
  character in the input data.
- Build the Huffman tree using a priority queue. See
  [Max heap](https://en.wikipedia.org/wiki/Heap_(data_structure)).
- Generate the binary codes for each character by traversing the
  Huffman tree.
