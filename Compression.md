Lossy compression methods include DCT (Discrete Cosine Transform), Vector Quantisation, and Transform Coding while Lossless compression methods include RLE (Run Length Encoding), string-table compression, LZW (Lempel Ziff Welch), and zlib. In this project, we focus only on lossless algorithms.

## Guiding questions
- How exactly are we going to do? Need more concrete plan like a _**detailed**_ (_emphasis_) flowchart
- What algorithms are we going to perform testing?
- 

## Embedded compression algorithms

### 1. SVD and PRD
WIP

### 2. Lempel-ziv
This algorithm compresses repetitive sequences of data very well. Since the codewords are 12 bits, any single encoded character will expand the data size rather than reduce it.

Advantages of LZW over Huffman: 

* LZW requires no prior information about the input data stream.
* LZW can compress the input stream in one single pass.
* Another advantage of LZW is its simplicity, allowing fast execution.
* High Compression Ratio: LZW can achieve high compression ratios, particularly for text-based data, which can significantly reduce file sizes and storage requirements.
  
* Fast Decompression: LZW decompression is typically faster than other compression algorithms, making it a good choice for applications where decompression speed is critical.
  
* Universal Adoption: LZW is widely used and supported across a variety of software applications and operating systems, making it a popular choice for compression and decompression.
  
* Dynamic Compression: LZW uses a dynamic compression algorithm, meaning it adapts to the data being compressed, which allows it to achieve high compression ratios even for data with repetitive patterns.

Disadvantages:
* Patent Issues: LZW compression was patented in the 1980s, and for many years its use was subject to licensing fees, which limited its adoption in some applications.

* Memory Requirements: LZW compression requires significant memory to maintain the compression dictionary, which can be a problem for applications with limited memory resources.

* Compression Speed: LZW compression can be slower than some other compression algorithms, particularly for large files, due to the need to constantly update the dictionary.

* Limited Applicability: LZW compression is particularly effective for text-based data, but may not be as effective for other types of data, such as images or video, which have different compression requirements.

### Implementation:  

#### Python [LZW (Lempel–Ziv–Welch) 
* Compression technique Geeks for Geeks](https://www.geeksforgeeks.org/lzw-lempel-ziv-welch-compression-technique/)

There are 3 main python implementations
* Python multi-threadable | Iotic Labs | https://pypi.python.org/pypi/py-lz4framed
* Python standard handlers | Jonathan Underwood | https://pypi.python.org/pypi/lz4 ✅
* Python | Christopher Jackson | https://github.com/darkdragn/lz4tools

#### C language

* Which one of the method to use?
There exists Block, Frame and Streaming formats.

* The raw LZ4 block compression format is detailed within lz4_Block_format.
**Arbitrarily long files or data streams are compressed using multiple blocks, for streaming requirements.** These blocks are organized into a frame, defined into lz4_Frame_format. Interoperable versions of LZ4 must also respect the frame format.

### 3. Brotli 
WIP

### 4. zstd
Link: https://github.com/facebook/zstd#the-case-for-small-data-compression

### 5. [miniz](https://github.com/richgel999/miniz)
What is it? Single C source file zlib-replacement library, originally from code.google.com/p/miniz


## Benchmarks
The benchmark uses lzbench, compiled with GCC v8.2.0 on Linux 64-bits (Ubuntu 4.18.0-17). The reference system uses a Core i7-1260p CPU @ 4GHz.

|  Compressor             | Ratio   | Compression | Decompression |
|  ----------             | -----   | ----------- | ------------- |
|  memcpy                 |  1.000  | 13700 MB/s  |  13700 MB/s   |
|**LZ4 default (v1.9.0)** |**2.101**| **780 MB/s**| **4970 MB/s** |
|  LZO 2.09               |  2.108  |   670 MB/s  |    860 MB/s   |
|  QuickLZ 1.5.0          |  2.238  |   575 MB/s  |    780 MB/s   |
|  Snappy 1.1.4           |  2.091  |   565 MB/s  |   1950 MB/s   |
| [Zstandard] 1.4.0 -1    |  2.883  |   515 MB/s  |   1380 MB/s   |
|  LZF v3.6               |  2.073  |   415 MB/s  |    910 MB/s   |
| [zlib] deflate 1.2.11 -1|  2.730  |   100 MB/s  |    415 MB/s   |
|**LZ4 HC -9 (v1.9.0)**   |**2.721**|    41 MB/s  | **4900 MB/s** |
| [zlib] deflate 1.2.11 -6|  3.099  |    36 MB/s  |    445 MB/s   |

| No. | Compressor                                   | Compression ratio (CR) | Compression speed (Mb/s) | Total Time taken for compression | Storage disk | Assigned to      |
| --- | -------------------------------------------- | ---------------------- | ------------------------ | -------------------------------- | ------------ | ---------------- |
| 1   | SVD and PRD                                  |                        |                          |                                  |              | @thekhanventures |
| 2   | Lempel-ziv                                   |                        |                          |                                  |              | @shankar-shiv    |
| 3   | Brotli                                       |                        |                          |                                  |              | @shankar-shiv    |
| 4   | zstd                                         |                        |                          |                                  |              | @shankar-shiv    |
| 5   | [miniz](https://github.com/richgel999/miniz) |                        |                          |                                  |              | @shankar-shiv    |

Measure python execution times using, https://stackoverflow.com/questions/1557571/how-do-i-get-time-of-a-python-programs-execution and in C

## Other Frameworks
- TFlite
- TinyML https://neuton.ai/frmwrk
- https://github.com/facebook/zstd
- https://github.com/tensorflow/compression
