There has been a minor change in the ABI (Application binary interface) of libprimesieve-8.0 compared to libprimesieve-7.x. This ABI break was necessary to fix undefined behavior present in libprimesieve-7.x (in ```primesieve::iterator```). The API remains backwards compatible. If your program uses libprimesieve, simply recompiling your program against the latest libprimesieve-8.0 should be enough. If on the other hand you have written libprimesieve bindings for another programming language you need to migrate your code to the new ABI.

# C ABI changes

Below are the ABI changes of the ```primesieve_iterator``` struct (header: ```primesieve/include/iterator.h```) compared to libprimesieve-7.x.

```diff
--- a/include/primesieve/iterator.h
+++ b/include/primesieve/iterator.h
@@ -39,12 +39,9 @@ typedef struct
   size_t i;
   size_t last_idx;
   uint64_t start;
-  uint64_t stop;
   uint64_t stop_hint;
-  uint64_t dist;
   uint64_t* primes;
-  void* vector;
-  void* primeGenerator;
+  void* memory;
   int is_error;
 } primesieve_iterator;
```

If you want your code to support both libprimesieve-7.x and libprimesieve-8.x you can use something like this:

```C
#include <primesieve.h>

#if PRIMESIEVE_VERSION_MAJOR >= 8
    typedef struct
    {
        size_t i;
        size_t last_idx;
        uint64_t start;
        uint64_t stop_hint;
        uint64_t* primes;
        void* memory;
        int is_error;
    } primesieve_iterator; 
#else
    typedef struct
    {
        size_t i;
        size_t last_idx;
        uint64_t start;
        uint64_t stop;
        uint64_t stop_hint;
        uint64_t dist;
        uint64_t* primes;
        void* vector;
        void* primeGenerator;
        int is_error;
    } primesieve_iterator;
#endif
```

# C++ ABI changes

Below are the ABI changes of the ```primesieve::iterator``` struct (header: ```primesieve/include/iterator.hpp```) compared to libprimesieve-7.x.

```diff
--- a/include/primesieve/iterator.hpp
+++ b/include/primesieve/iterator.hpp
@@ -14,32 +14,41 @@
-class PrimeGenerator;
-uint64_t get_max_stop();

-class iterator
+struct iterator
 {
-public:
+  iterator() noexcept;
+  iterator(uint64_t start, uint64_t stop_hint = std::numeric_limits<uint64_t>::max()) noexcept;
-  iterator(uint64_t start = 0, uint64_t stop_hint = get_max_stop());

+  void skipto(uint64_t start, uint64_t stop_hint = std::numeric_limits<uint64_t>::max()) noexcept;
-  void skipto(uint64_t start, uint64_t stop_hint = get_max_stop());

+  void clear() noexcept;
 
@@ -83,17 +94,12 @@ public:
-private:
   std::size_t i_;
   std::size_t last_idx_;
-  std::vector<uint64_t> primes_;
   uint64_t start_;
-  uint64_t stop_;
   uint64_t stop_hint_;
-  uint64_t dist_;
-  std::unique_ptr<PrimeGenerator> primeGenerator_;
-  void generate_next_primes();
-  void generate_prev_primes();
+  uint64_t* primes_;
+  void* memory_;
 };
```
