# Low-Level Systems & Data Structures in C

Low-level C systems programming exercises and implementations covering manual memory management, pointer arithmetic, bit manipulation, POSIX file descriptors, ELF header parsing, variadic functions, and linked data structures.

## Topic Index

### Memory Management, Pointers & Recursion
| Directory | Focus Areas |
| :--- | :--- |
| [0x05-pointers_arrays_strings](0x05-pointers_arrays_strings) | Pointers, arrays, string manipulation, custom `_atoi`, pass-by-reference |
| [0x06-pointers_arrays_strings](0x06-pointers_arrays_strings) | String concatenation, comparison, reversal, buffer manipulation |
| [0x07-pointers_arrays_strings](0x07-pointers_arrays_strings) | Multi-dimensional arrays, pointer-to-pointer (`**`), custom `memset` / `memcpy` / `strchr` |
| [0x08-recursion](0x08-recursion) | Recursive string traversal, factorials, square root and primality algorithms |
| [0x0B-malloc_free](0x0B-malloc_free) | Dynamic heap allocation (`malloc` / `free`), 2D grid allocation, string splitting |
| [0x0C-more_malloc_free](0x0C-more_malloc_free) | Checked heap allocation, custom `calloc`, dynamic `realloc`, arbitrary-precision multiplication |

### Structs, Variadic Functions, Preprocessor & Build Tooling
| Directory | Focus Areas |
| :--- | :--- |
| [0x09-static_libraries](0x09-static_libraries) | Building C static libraries (`ar`, `ranlib`, `create_static_lib.sh`) |
| [0x0A-argc_argv](0x0A-argc_argv) | Command-line argument parsing and validation in C |
| [0x0D-preprocessor](0x0D-preprocessor) | Object-like and function-like C preprocessor macros |
| [0x0E-structures_typedef](0x0E-structures_typedef) | Custom `struct` design, `typedef` abstractions, heap-allocated struct destructors |
| [0x10-variadic_functions](0x10-variadic_functions) | Variable argument lists (`va_list`, `va_start`, `va_arg`, `va_end`) |

### Data Structures, Bit Manipulation & POSIX File I/O
| Directory | Focus Areas |
| :--- | :--- |
| [0x12-singly_linked_lists](0x12-singly_linked_lists) | Singly linked list construction, traversal, head/tail insertion, teardown |
| [0x13-more_singly_linked_lists](0x13-more_singly_linked_lists) | Indexed node insertion/deletion, list reversal, cycle/loop detection |
| [0x17-doubly_linked_lists](0x17-doubly_linked_lists) | Bidirectional linked list insertion, indexed lookup, deletion, summation |
| [0x14-bit_manipulation](0x14-bit_manipulation) | Bitwise masking, binary conversion, bit setting/clearing/flipping, endianness inspection |
| [0x15-file_io](0x15-file_io) | POSIX `open`/`read`/`write`/`close` file descriptors, buffered file copy (`cp`), ELF binary header parser (`100-elf_header.c`) |

### Core C Fundamentals
- [0x00-hello_world](0x00-hello_world), [0x01-variables_if_else_while](0x01-variables_if_else_while), [0x02-functions_nested_loops](0x02-functions_nested_loops), [0x03-debugging](0x03-debugging), [0x04-more_functions_nested_loops](0x04-more_functions_nested_loops)

## Compilation Standard

Most modules compile cleanly under strict C89 / GNU89 flags:

```bash
gcc -Wall -Werror -Wextra -pedantic -std=gnu89 <source_files>.c -o out
```

## License

Released under the [MIT License](LICENSE).
