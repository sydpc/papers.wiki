## Abstract
A finite-state machine (FSM) is an important abstraction for solving several problems, including
regular-expression matching, tokenizing text, and Huffman decoding.

FSM computations typically involve data-dependent iterations with unpredictable memory-access
patterns making them difficult to parallelize.

This paper describes a parallel algorithm for FSMs that breaks dependences across iterations by
efficiently enumerating transitions from all possible states on each input symbol.

This allows the algorithm to utilize various sources of data parallelism available on modern
hardware, including vector instructions and multiple processors/cores.

For instance, on benchmarks from three FSM applications: regular expressions, Huffman decoding, and
HTML tokenization, the parallel algorithm achieves up to a 3× speedup over optimized sequential baselines on a single core, and linear speedups up to 21× on 8 cores.

## Link
https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/asplos302-mytkowicz.pdf