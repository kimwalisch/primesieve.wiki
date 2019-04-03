# Introduction

primesieve is a program and [C/C++ library](https://github.com/kimwalisch/primesieve#c-api)
that generates primes using a highly optimized
[sieve of Eratosthenes](https://en.wikipedia.org/wiki/Sieve_of_Eratosthenes)
implementation. primesieve can generate primes and
[prime k-tuplets](https://en.wikipedia.org/wiki/Prime_k-tuple) up to 2^64.

primesieve generates primes about **50 times faster** (single-threaded)
than an ordinary C/C++ sieve of Eratosthenes implementation and about
**10,000 times faster** than trial-division. primesieve outperforms the
author's older [ecprime](http://primzahlen.de/referenten/Kim_Walisch/index2.htm)
(fastest open source prime number generator from 2002 to 2010) by about
40 percent and also substantially outperforms
[primegen](https://cr.yp.to/primegen.html) the fastest
[sieve of Atkin](https://en.wikipedia.org/wiki/Sieve_of_Atkin) implementation on the web.

# Benchmarks

<table>
<tr align="center">
    <td><b>x</b></td>
    <td><b>Prime Count</b></td>
    <td>
        <b>Intel Core i7-6700</b><br/>
        <b><sup>(4 x 3.4 GHz, 256 KiB L2 cache)</sup></b>
    </td>
    <td>
      <b>AMD Ryzen 7 1700</b><br/>
      <b><sup>(8 x 3.0 GHz, 512 KiB L2 cache)</sup></b>
    </td>
    <td>
      <b>IBM POWER8</b><br/>
      <b><sup>(22 x 3.0 GHz, 512 KiB L2 cache)</sup></b>
    </td>
</tr>
<tr align="right">
    <td>10<sup>8</sup></td>
    <td>5,761,455</td>
    <td>0.01s</td>
    <td>0.01s</td>
    <td>0.01s</td>
</tr>
<tr align="right">
    <td>10<sup>9</sup></td>
    <td>50,847,534</td>
    <td>0.04s</td>
    <td>0.03s</td>
    <td>0.07s</td>
</tr>
<tr align="right">
    <td>2<sup>32</sup></td>
    <td>203,280,221</td>
    <td>0.17s</td>
    <td>0.11s</td>
    <td>0.15s</td>
  </tr>
<tr align="right">
<td>10<sup>10</sup></td>
    <td>455,052,511</td>
    <td>0.40s</td>
    <td>0.27s</td>
    <td>0.24s</td>
</tr>
<tr align="right">
    <td>10<sup>11</sup></td>
    <td>4,118,054,813</td>
    <td>4.56s</td>
    <td>3.00s</td>
    <td>1.72s</td>
</tr>
<tr align="right">
    <td>10<sup>12</sup></td>
    <td>37,607,912,018</td>
    <td>55.14s</td>
    <td>35.20s</td>
    <td>19.34s</td>
</tr>
<tr align="right">
    <td>10<sup>13</sup></td>
    <td>346,065,536,839</td>
    <td>672.24s</td>
    <td>413.91s</td>
    <td>225.92s</td>
</tr>
</table>

The above benchmarks were run on Linux and primesieve was compiled using
GCC 6.3. For each benchmark primesieve used all available CPU cores and
the sieve size was set to half the CPU's L2 cache size.

# CPU scaling

primesieve scales linearly up to a very large number of CPU cores. The
benchmark below was run on a system with 8 physical CPU cores, at each
start offset the primes inside an interval of size 10^11
were counted using different numbers of threads.

<img src="https://kimwalisch.github.io/primesieve/images/primesieve_cpu_scaling.png" alt="primesieve CPU scaling"/>

# Algorithms

primesieve generates primes using the segmented
<a href="https://en.wikipedia.org/wiki/Sieve_of_Eratosthenes">sieve of
Eratosthenes</a> with
<a href="https://en.wikipedia.org/wiki/Wheel_factorization">wheel
factorization</a>, this algorithm has a complexity of
<img src="https://kimwalisch.github.io/primesieve/images/Onloglogn.svg" alt="O(n log log n)" height="20" align="absmiddle"/>
operations and uses
<img src="https://kimwalisch.github.io/primesieve/images/Osqrtn.svg" alt="O(sqrt(n))" height="20" align="absmiddle"/>
space.

Segmentation is currently the best known practical improvement to
the sieve of Eratosthenes. Instead of sieving the interval
[2, n] at once one subdivides the sieve interval into a
number of equal sized segments that are then sieved consecutively.
Segmentation drops the memory requirement of the sieve of Eratosthenes from
<img src="https://kimwalisch.github.io/primesieve/images/On.svg" alt="O(n)" height="20" align="absmiddle"/> to
<img src="https://kimwalisch.github.io/primesieve/images/Osqrtn.svg" alt="O(sqrt(n))" height="20" align="absmiddle"/>.
The segment size is usually chosen to fit into the CPU's fast L1 or L2
cache memory which significantly speeds up sieving. A segmented
version of the sieve of Eratosthenes was first published by Singleton
in 1969 <a href="#references">[1]</a>. Here is a
<a href="segmented_sieve.html">simple implementation of the segmented
sieve of Eratosthenes</a>.

Wheel factorization is used to skip multiples of small primes. If a
k-th wheel is added to the sieve of Eratosthenes then only those
multiples are crossed off that are coprime to the first k
primes, i.e. multiples that are divisible by any of the first k
primes are skipped. The 1st wheel considers only odd numbers, the 2nd
wheel (modulo 6) skips multiples of 2 and 3, the 3rd wheel (modulo 30)
skips multiples of 2, 3, 5 and so on. Pritchard has shown in
<a href="#references">[2]</a> that the running time of the sieve of
Eratosthenes can be reduced by a factor of
<img src="https://kimwalisch.github.io/primesieve/images/loglogn.svg" alt="log log n" height="20" align="absmiddle"/>
if the wheel size is
<img src="https://kimwalisch.github.io/primesieve/images/propsqrtn.svg" alt="sqrt(n)" height="20" align="absmiddle"/>
but for cache reasons the sieve of Eratosthenes usually performs best
with a modulo 30 or 210 wheel. Sorenson explains wheels in
<a href="#references">[3]</a>.

Additionally primesieve uses Tomás Oliveira e Silva's
<a href="http://www.ieeta.pt/~tos/software/prime_sieve.html">cache-friendly bucket list algorithm</a>
if needed <a href="#references">[4]</a>. This algorithm is relatively
new, it has been devised by Tomás Oliveira e Silva in 2001 in order to
speed up the segmented sieve of Eratosthenes for prime numbers past 32
bits. The idea is to store the sieving primes into lists of buckets
with each list being associated with a segment. A list of sieving
primes related to a specific segment contains only those primes that
have multiple occurrence(s) in that segment. Whilst sieving a segment
only the primes of the related list are used for sieving and each
prime is reassigned to the list responsible for its next multiple when
processed. The benefit of this approach is that it is now possible to
use segments (i.e. sieve arrays) smaller than
<img src="https://kimwalisch.github.io/primesieve/images/sqrtn.svg" alt="sqrt(n)" height="20" align="absmiddle"/>
without deteriorating efficiency, this is important as only small
segments that fit into the CPU's L1 or L2 cache provide fast memory
access.

# Implementation

primesieve is written entirely in C++ and does not depend on
external libraries. It's speed is mainly due to the segmentation of
the sieve of Eratosthenes which prevents cache misses when crossing
off multiples in the sieve array and the use of a bit array instead of
a boolean sieve array. primesieve reuses and improves ideas from other
great sieve of Eratosthenes implementations, namely Achim
Flammenkamp's
<a href="https://wwwhomes.uni-bielefeld.de/achim/prime_sieve.html">prime_sieve.c</a>,
Tomás Oliveira e Silva's
<a href="http://sweet.ua.pt/tos/software/prime_sieve.html#s">A1 implementation</a>
and the author's older
<a href="http://primzahlen.de/referenten/Kim_Walisch/index2.htm">ecprime</a>
all written in the late '90s and '00s. Furthermore primesieve contains
new optimizations to increase
<a href="https://en.wikipedia.org/wiki/Superscalar">instruction-level parallelism</a>
and more efficiently uses the larger number of registers in today's
CPUs.

### Optimizations used in primesieve

 * Uses a bit array with 8 flags each 30 numbers for sieving
 * Pre-sieves multiples of small primes ≤ 19
 * Compresses the sieving primes in order to improve cache efficiency <a href="#references">[5]</a>
 * Starts crossing off multiples at the square
 * Uses a modulo 210 wheel that skips multiples of 2, 3, 5 and 7
 * Uses specialized algorithms for small, medium and big sieving primes
 * Uses a custom memory pool (for big sieving primes)
 * Processes multiple sieving primes per loop iteration to increase instruction-level parallelism
 * Multi-threaded using C++11 ```std::async```

### Highly optimized inner loop

primesieve's inner sieving loop has been optimized using
<a href="https://github.com/kimwalisch/primesieve/blob/master/src/EratSmall.cpp#L132">extreme loop unrolling</a>,
on average crossing off a multiple uses just 1.375 instructions on
x64 CPUs. Below is the assembly GCC generates for primesieve's inner
sieving loop, each andb instruction unsets a bit (crosses off a
multiple) in the sieve array.

```asm
; primesieve inner sieving loop
; Uses only 11 instructions (x86-64) to cross-off the next 8 multiples
.L99:
    andb    $-3, (%rax)
    andb    $-9, (%rax,%r14)
    andb    $127, (%rax,%r12)
    andb    $-33, (%rax,%rbp)
    andb    $-2, (%rax,%r10)
    andb    $-65, (%rax,%rbx)
    andb    $-5, (%rax,%r9)
    andb    $-17, (%rax,%r11)
    addq    %r13, %rax
    cmpq    %rdi, %rax
    jb  .L99
```

# References

1. R. C. Singleton, "An efficient prime number generator", Communications of the ACM 12, 563-564, 1969.
2. Paul Pritchard, "Fast compact prime number sieves (among others)", Journal of Algorithms 4 (1983), 332-344.
3. Jonathan Sorenson, <a href="ftp://ftp.cs.wisc.edu/pub/techreports/1991/TR1028.pdf">"An analysis of two prime number sieves"</a>, Computer Science Technical Report Vol. 1028, 1991.
4. Tomás Oliveira e Silva, <a href="http://www.ieeta.pt/~tos/software/prime_sieve.html">"Fast implementation of the segmented sieve of Eratosthenes"</a>, 2002.
5. Actually not the sieving primes are compressed but their sieve and wheel indexes.

