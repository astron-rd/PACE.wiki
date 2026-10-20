# Intro

Rust is a systems programming language that offers high performance combined with a powerful high-level typing and ownership system which lets you confidently write reliable and efficient software.

Rust is an interesting language for the PACE project because of the following properties:
- Native compiled binaries that offer performance rivalling C and C++.
- Memory safety semantics that grant C++-like memory flexibility without using a garbage collector.
- Iterator semantics that make it easy to write astronomy code without getting lost in `for` loops.
- Trivial parallelization using said iterators.
- Memory and data-race safe parallelization if parallel iterators are not applicable.
- Excellent build system and library ecosystem.
- Easy FFI integration with C and C++ code.
- Trivial library management using cargo.

## Parallelization

Rust contains many different concepts to organize parallelism both in the standard library and through (library) crates. Below we briefly discuss some of the most powerful concepts followed by a brief section on some current crates.

### Thread scope

Within Rust the lifetime of objects as well as exclusive ownership need to be guaranteed. This allows Rust to perform memory safety without a garbage collector. However, the semantics of moving objects into threads complicates returning that object to the caller once the thread has joined. Similarly, providing a reference to an object for a thread might result in the reference outlasting the lifetime of the object.

To address this thread scopes are introduced. Both in several crates as well as in the standard library. With these scopes the lifetime of threads is guaranteed and so objects can be used within them safely. The lifetime of all threads spawned within the scope is guaranteed to be over when the scope closes. Should the threads fail to join the scope will block indefinitely.

```Rust
fn processor(work: &mut [_]) {
  thread::scope(|s| {
    for item in work.into_iter() {
      s.spawn(move || {
        process(item);
      }
    }
  }
}
```

### Chunk

Rust has many built in functions to operate on slices that work equally well for Arrays and Vectors. The most important return an iterator of sub-slices with the last chunk being smaller if the work is not dividable. These functions are `chunks` and `chunks_mut`. Additionally methods like `chunks_exact` and `rchunks` exist.

These mechanism of work division in Rust are highly favorable to distribute the work across threads and nodes (sharding).

```Rust
fn processor(work: &mut [_]) {
  let n_workers = num_cpus::get()
  let chunks: Vec<&mut [_]> = work.chunks_mut(n_workers).collect();
  thread::scope(|s| {
    for chunk in chunks.into_iter() {
      s.spawn(move || {
        process(chunk);
      }
    }
  }
}
```

Work distributed in chunks can better utilize CPU L1 and L2 caches by tuning the chunk size to the CPU heuristics. Additionally, it allows to support tiling implementations of dense computations.

### Channels

High level communication primitive, acts like Queue but includes termination signaling, thread-safety and avoids need for timers in loops.

### Iterators

Native powerful iterator functions, easily extended using traits, allows for parallel iterators