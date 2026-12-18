*This project has been created as part of the 42 curriculum by agalvan-.*

<div align="center">
<pre>
██╗      ██╗ ██████╗  ███████╗ ████████╗
██║      ██║ ██╔══██╗ ██╔════╝ ╚══██╔══╝
██║      ██║ ██████╔╝ █████╗      ██║
██║      ██║ ██╔══██╗ ██╔══╝      ██║
███████╗ ██║ ██████╔╝ ██║         ██║
╚══════╝ ╚═╝ ╚═════╝  ╚═╝         ╚═╝
</pre>
</div>

<p align="center">
  <b>Strings</b> &middot; <b>Memory</b> &middot; <b>Linked Lists</b> &middot; <b>ft_printf</b> &middot; <b>Static Library</b>
  <br>
  <sub>The C standard library, rebuilt from scratch &mdash; the utility belt every later 42 project links against.</sub>
</p>

<p align="center">
  <img alt="Language: C" src="https://img.shields.io/badge/language-C-00599C?style=flat-square">
  <img alt="Build: make" src="https://img.shields.io/badge/build-make-00C853?style=flat-square">
  <img alt="42" src="https://img.shields.io/badge/42-libft-000000?style=flat-square">
  <img alt="Output" src="https://img.shields.io/badge/output-libft.a-blue?style=flat-square">
</p>

# libft

> *A from-scratch reimplementation of the core C library &mdash; character, memory, string, conversion, output and linked-list functions, plus a home-grown `ft_printf` &mdash; archived as `libft.a`.*

## Table of Contents

- [Description](#description)
- [How It Fits Together](#how-it-fits-together)
- [Character Classification Functions](#character-classification-functions)
- [Memory Functions](#memory-functions)
- [String Functions](#string-functions)
- [Conversion Functions](#conversion-functions)
- [Output Functions](#output-functions)
- [ft_printf](#ft_printf)
- [Linked List Functions](#linked-list-functions)
- [Instructions](#instructions)
- [Resources](#resources)
- [AI Usage](#ai-usage)

## Description

**libft** is the first project in the **42 curriculum**. The goal is to re-implement a set of standard C library functions from scratch, without calling the originals. The result is a **static library** (`libft.a`, built from 45 source files) that later 42 projects link into as a personal utility belt &mdash; this same library, extended, is what powers projects such as Push_swap and Minishell.

Building it forces a deep understanding of how foundational C functions work under the hood &mdash; **memory layout**, **pointer arithmetic**, **null-termination**, ownership of heap allocations and safe iteration &mdash; before any higher-level project relies on them. A single `make` builds everything: the mandatory functions, the linked-list functions and `ft_printf` are all part of the default target, with no separate bonus step.

## How It Fits Together

```mermaid
flowchart LR
    subgraph SRC["45 ft_*.c source files"]
        A["Character<br/>ft_isalpha, ft_toupper, …"]
        B["Memory<br/>ft_memcpy, ft_calloc, …"]
        C["Strings<br/>ft_split, ft_strjoin, …"]
        D["Conversion &amp; output<br/>ft_atoi, ft_putnbr_fd, …"]
        E["ft_printf<br/>%c %s %p %d %i %u %x %X %%"]
        F["Linked lists<br/>t_list, ft_lstmap, …"]
    end
    SRC -->|"cc -Wall -Wextra -Werror -g"| O["*.o object files"]
    O -->|"ar rcs"| LIB["libft.a"]
    H["libft.h<br/>49 prototypes + t_list"] --> APP["Your program<br/>#include &quot;libft.h&quot;"]
    LIB -->|"cc main.c -L. -lft"| APP
```

The public interface is a single header, `libft.h`, declaring every prototype plus the `t_list` node type. Functions that allocate (`ft_strdup`, `ft_split`, `ft_strjoin`, the list builders, …) return heap memory the caller owns and must free; functions that can fail return `NULL`.

## Character Classification Functions

These mirror the standard `<ctype.h>` predicates. Each takes a single `int` and returns non-zero (true) or zero (false).

| Function | Description |
| --- | --- |
| `ft_isalpha` | True if the character is alphabetic (a–z, A–Z) |
| `ft_isdigit` | True if the character is a decimal digit (0–9) |
| `ft_isalnum` | True if the character is alphanumeric |
| `ft_isascii` | True if the value falls within the 7-bit ASCII range (0–127) |
| `ft_isprint` | True if the character is printable (includes space, excludes control codes) |
| `ft_toupper` | Converts a lowercase letter to uppercase; other characters unchanged |
| `ft_tolower` | Converts an uppercase letter to lowercase; other characters unchanged |

```c
ft_isalpha('A');   // → 1
ft_isdigit('9');   // → 1
ft_isalnum('!');   // → 0
ft_toupper('g');   // → 'G'
```

## Memory Functions

These operate on **raw bytes** rather than C strings, so they work on any data type and do **not** stop at a null byte.

| Function | Description |
| --- | --- |
| `ft_memset` | Fills `n` bytes of a memory area with a constant byte value |
| `ft_bzero` | Sets `n` bytes of a memory area to zero |
| `ft_memcpy` | Copies `n` bytes from source to destination; regions must not overlap |
| `ft_memmove` | Copies `n` bytes handling overlapping regions safely |
| `ft_memchr` | Scans `n` bytes for the first occurrence of a byte value |
| `ft_memcmp` | Compares `n` bytes of two memory areas |
| `ft_calloc` | Allocates memory for `count` elements of `size` bytes each, zeroed out |

```c
char buf[5];
ft_memset(buf, 'A', 4);
buf[4] = '\0';
// buf → "AAAA"
```

## String Functions

The bulk of libft lives here: the `<string.h>` core plus the allocating helpers 42 adds on top.

| Function | Description |
| --- | --- |
| `ft_strlen` | Number of characters before the terminating null byte |
| `ft_strlcpy` | Copies up to `dstsize - 1` characters and null-terminates; returns source length |
| `ft_strlcat` | Appends `src` to `dst` up to `dstsize`; returns combined length |
| `ft_strchr` / `ft_strrchr` | First / last occurrence of a character in a string |
| `ft_strncmp` | Compares up to `n` characters of two strings |
| `ft_strnstr` | First occurrence of `needle` within the first `len` bytes of `haystack` |
| `ft_strdup` | Allocates and returns a duplicate of the given string |
| `ft_substr` | Allocates a substring starting at index `start` with length `len` |
| `ft_strjoin` | Allocates the concatenation of `s1` and `s2` |
| `ft_strtrim` | Allocates a copy of `s1` with leading/trailing characters from `set` removed |
| `ft_split` | Splits a string by a delimiter into a null-terminated array of strings |
| `ft_strmapi` | Builds a new string by applying `f(index, char)` to each character |
| `ft_striteri` | Applies `f(index, &char)` to each character of a string in place |

```c
char *joined = ft_strjoin("Hello, ", "world!");
// joined → "Hello, world!"

char **words = ft_split("the quick brown fox", ' ');
// words → ["the", "quick", "brown", "fox", NULL]
```

## Conversion Functions

| Function | Description |
| --- | --- |
| `ft_atoi` | Converts the initial portion of a string to an `int`, skipping leading whitespace and handling an optional sign |
| `ft_itoa` | Allocates the string representation of an integer (handles negatives) |

```c
ft_atoi("  -42abc");  // → -42
char *s = ft_itoa(-1234);
// s → "-1234"
```

## Output Functions

These write directly to a given **file descriptor**, so they serve `stdout` (fd 1), `stderr` (fd 2) or any open file.

| Function | Description |
| --- | --- |
| `ft_putchar_fd` | Writes a single character to `fd` |
| `ft_putstr_fd` | Writes a string to `fd` |
| `ft_putendl_fd` | Writes a string followed by a newline to `fd` |
| `ft_putnbr_fd` | Writes the decimal representation of an integer to `fd` |

```c
ft_putstr_fd("Error: invalid input\n", 2);  // writes to stderr
ft_putnbr_fd(42, 1);                        // writes "42" to stdout
```

## ft_printf

`ft_printf` (in `ft_printf.c`, helpers in `ft_functions.c`) is a variadic, `write`-based reimplementation of `printf` that returns the number of characters printed. It supports exactly these conversions:

| Specifier | Argument | Printed as |
| --- | --- | --- |
| `%c` | `int` | Single character |
| `%s` | `char *` | String (`(null)` for `NULL`) |
| `%p` | `void *` | `0x…` hexadecimal address (`(nil)` for `NULL`) |
| `%d` / `%i` | `int` | Signed decimal |
| `%u` | `unsigned int` | Unsigned decimal |
| `%x` / `%X` | `unsigned int` | Hexadecimal, lower / upper case |
| `%%` | — | A literal `%` |

```c
ft_printf("%s has %d points (%x)\n", "agalvan-", 42, 42);
// → agalvan- has 42 points (2a)
```

## Linked List Functions

A **singly linked list** whose nodes hold an untyped `void *content`, so the same list code stores any data type:

```c
typedef struct s_list
{
    void            *content;
    struct s_list   *next;
}   t_list;
```

| Function | Description |
| --- | --- |
| `ft_lstnew` | Allocates a new node with the given content; `next` is `NULL` |
| `ft_lstadd_front` | Inserts a node at the beginning of the list — $O(1)$ |
| `ft_lstadd_back` | Appends a node to the end of the list |
| `ft_lstsize` | Counts the number of nodes |
| `ft_lstlast` | Returns a pointer to the last node |
| `ft_lstdelone` | Frees a single node using a provided delete function; does **not** free `next` |
| `ft_lstclear` | Frees all nodes and sets the list pointer to `NULL` |
| `ft_lstiter` | Applies a function to the content of each node |
| `ft_lstmap` | Builds a new list by applying a function to each content; frees everything on failure |

```c
t_list *list = ft_lstnew("first");
ft_lstadd_back(&list, ft_lstnew("second"));
// list → ["first"] → ["second"] → NULL
ft_lstclear(&list, &free);
// list → NULL
```

## Instructions

### Requirements

- A C compiler (`cc`) and GNU `make`
- A Unix-like environment (Linux or macOS)

### Build and use

```console
$ make
$ ls libft.a
libft.a
$ cc -Wall -Wextra -Werror main.c -L. -lft -o my_program
$ ./my_program
```

Include the header in your source files:

```c
#include "libft.h"
```

### Makefile targets

| Target | Action |
| --- | --- |
| `make` / `make all` | Compiles all 45 sources (`-Wall -Wextra -Werror -g`) and archives them into `libft.a` with `ar rcs` |
| `make clean` | Removes all `.o` object files |
| `make fclean` | Removes object files and `libft.a` |
| `make re` | Runs `fclean` then `all` (full rebuild) |

## Resources

- [The C Standard Library — cppreference.com](https://en.cppreference.com/w/c) — authoritative reference for every function libft reimplements.
- [Beej's Guide to C Programming](https://beej.us/guide/bgc/) — walkthrough of C, memory and pointers.
- [GNU Make Manual](https://www.gnu.org/software/make/manual/make.html) — documentation for writing and understanding Makefiles.
- [42 Norminette](https://github.com/42School/norminette) — the coding-style checker the code is written against.
- [Valgrind](https://valgrind.org/) — memory error detector; run tests through it to catch leaks in the allocating functions (`ft_strdup`, `ft_split`, the list functions, …).

## AI Usage

AI was used to restructure and expand this README (banner, diagrams and the `ft_printf` section, which the previous version did not document).
