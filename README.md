# libft

Static C library from 42 Abu Dhabi, written by asandy (`asandy@student.42abudhabi.ae`). It provides the usual Libft set: character checks, memory and string helpers, integer conversion, file-descriptor output, and a singly linked list.

Public prototypes and `t_list` are in `libft.h`. Each exported function is implemented in its own `ft_*.c` file. The default archive name is `libft.a`. The nine list functions are compiled only by the `bonus` target.

## Requirements

- `gcc`
- GNU Make
- `ar` (binutils)

The only standard headers used are `<unistd.h>` and `<stdlib.h>`, both included from `libft.h`.

## Build

`CC` is `gcc` and `CFLAGS` is `-Wall -Wextra -Werror`. Objects are archived with `ar -rcs`.

| Target | What it does |
| --- | --- |
| `make`, `make all` | Compile the 34 non-list sources and archive them into `libft.a`. |
| `make bonus` | Compile the nine `ft_lst*` sources and archive those objects into `libft.a`. |
| `make clean` | Delete the object files from both groups. |
| `make fclean` | Run `clean`, then delete `libft.a`. |
| `make re` | Run `fclean`, then `all`. |

`make bonus` archives only the list objects. It leaves any existing `libft.a` in place and adds to it, so run `make` first when both groups should be in the same archive. On a clean tree, `make bonus` alone creates `libft.a` containing the nine list objects. That target completes with GCC 13.3.0.

`make` does not finish with GCC 13.3.0. `-Wextra` emits `-Wtype-limits` in two files, and `-Werror` turns each warning into an error:

- `ft_memmove.c`: `i >= 0` is always true because `i` is a `size_t`. This is the error `make` stops on.
- `ft_itoa.c`: `n < -2147483648` is always false because `n` is an `int`.

The other 41 sources compile with the same flags.

## Use

```c
#include "libft.h"
```

Once `libft.a` exists, link it from this directory:

```sh
gcc -Wall -Wextra -Werror main.c -I. -L. -lft
```

Pointers returned from `malloc` belong to the caller. That includes `ft_calloc`, `ft_strdup`, `ft_substr`, `ft_strjoin`, `ft_strtrim`, `ft_itoa`, `ft_strmapi`, `ft_lstnew`, and `ft_lstmap`. `ft_split` allocates the array and each word. `ft_lstdelone` and `ft_lstclear` free list nodes and pass each node's `content` to the `del` callback.

This repository has no test suite and no example program.

## Functions

These are the functions declared in `libft.h`.

### Character checks and case

| Function | Behavior |
| --- | --- |
| `ft_isalpha` | Non-zero when `c` is an ASCII letter: `1` for `A`–`Z`, `2` for `a`–`z`. Otherwise `0`. |
| `ft_isdigit` | `1` when `c` is `0`–`9`, otherwise `0`. |
| `ft_isalnum` | `1` when `c` is a letter or a digit, otherwise `0`. |
| `ft_isascii` | `1` when `c` is in `0`–`127`, otherwise `0`. |
| `ft_isprint` | `1` when `c` is in `32`–`126`, otherwise `0`. |
| `ft_toupper` | ASCII lowercase letter shifted to uppercase. Any other value is returned unchanged. |
| `ft_tolower` | ASCII uppercase letter shifted to lowercase. Any other value is returned unchanged. |

### Memory

| Function | Behavior |
| --- | --- |
| `ft_memset` | Writes the low byte of `c` across `n` bytes at `ptr` and returns `ptr`. |
| `ft_bzero` | Sets `n` bytes at `ptr` to `0`. |
| `ft_memcpy` | Copies `n` bytes from `src` to `dest`. Returns `NULL` when both pointers are `NULL`. |
| `ft_memmove` | Copies `n` bytes. When `(size_t)dest - (size_t)src` is less than `n`, the copy walks backward from the end of the range. Otherwise it calls `ft_memcpy`. Returns `NULL` when both pointers are `NULL`. |
| `ft_memchr` | Pointer to the first byte equal to `(unsigned char)c` within `n` bytes, or `NULL`. |
| `ft_memcmp` | Compares `n` bytes as unsigned chars. Returns the first differing pair's difference, or `0`. |
| `ft_calloc` | `malloc(count * n)`, then zeroes the block. Returns `NULL` when `malloc` fails. |

### Strings

| Function | Behavior |
| --- | --- |
| `ft_strlen` | Count of characters before the terminating NUL. |
| `ft_strlcpy` | Copies `src` into a buffer of size `n`, NUL-terminating the result when `n > 0`. Returns the length of `src`. |
| `ft_strlcat` | Appends `src` to `dest` inside a buffer of size `n`. When `n` is less than or equal to the length of `dest`, writes nothing and returns `n + strlen(src)`. Otherwise NUL-terminates the result and returns the original length of `dest` plus the length of `src`. |
| `ft_strchr` | Pointer to the first `c` in `str`, including a match on the terminating NUL. Returns `NULL` when `str` is `NULL` or `c` is absent. |
| `ft_strrchr` | Pointer to the last `c` in `str`, including the terminating NUL. Returns `NULL` when `c` is absent. |
| `ft_strncmp` | Compares at most `n` characters. Returns `0` when `n` is `0` or the compared prefix matches; otherwise the difference of the first mismatched bytes as unsigned chars. |
| `ft_strnstr` | First occurrence of `needle` inside the first `len` bytes of `haystack`. An empty `needle` returns `haystack`. Returns `NULL` when the needle is not found in range. |
| `ft_strdup` | Allocated copy of `str`, including the terminating NUL. |
| `ft_substr` | Allocated copy of up to `len` bytes of `s` starting at `start`. When `len` is greater than the length of `s`, the copy length becomes `strlen(s) - start`. Returns an allocated empty string when `start` is past the end, and `NULL` when `s` is `NULL` or allocation fails. |
| `ft_strjoin` | Allocated concatenation of `s1` and `s2`. |
| `ft_strtrim` | Allocated copy of `s1` with every leading and trailing character that appears in `set` removed. A fully trimmed string yields an allocated empty string. |
| `ft_split` | Splits `s` on the delimiter `c` into a NULL-terminated array of allocated words. Consecutive delimiters are skipped. Returns `NULL` when `s` is `NULL` or the pointer array cannot be allocated. |
| `ft_strmapi` | Allocated string whose character at index `i` is `f(i, s[i])`. Returns `NULL` when `s` or `f` is `NULL`, or when allocation fails. |
| `ft_striteri` | Calls `f(i, &s[i])` for each character of `s`. Returns immediately when `s` or `f` is `NULL`. |
| `ft_atoi` | Skips leading space, tab, newline, vertical tab, form feed, and carriage return, then an optional `+` or `-`, then decimal digits. Values outside the `int` range return `0` when negative and `-1` when positive. |

### Output

| Function | Behavior |
| --- | --- |
| `ft_putchar_fd` | Writes the character `c` to file descriptor `fd`. |
| `ft_putstr_fd` | Writes `s` to `fd`. A `NULL` string is ignored. |
| `ft_putendl_fd` | Writes `s` followed by a newline to `fd`. A `NULL` string is ignored. |
| `ft_putnbr_fd` | Writes the decimal form of `n` to `fd`. `INT_MIN` is written as `-2147483648`. |

### Linked list

Built by `make bonus`. The node type in `libft.h` is:

```c
typedef struct s_list
{
	void			*content;
	struct s_list	*next;
}	t_list;
```

| Function | Behavior |
| --- | --- |
| `ft_lstnew` | Allocates a node with `content` and `next == NULL`. Returns `NULL` when allocation fails. |
| `ft_lstadd_front` | Inserts `new` at the head of `*lst`. Returns immediately when `lst` or `new` is `NULL`. |
| `ft_lstadd_back` | Appends `new`. An empty list stores `new` in `*lst`. A `NULL` node is ignored. |
| `ft_lstsize` | Number of nodes reachable from `lst`. |
| `ft_lstlast` | Last node, or `NULL` when `lst` is `NULL`. |
| `ft_lstdelone` | Calls `del` on `lst->content`, then `free`s the node. Returns immediately when `lst` or `del` is `NULL`. |
| `ft_lstclear` | Runs `ft_lstdelone` on every node from `*lst` and sets `*lst` to `NULL`. |
| `ft_lstiter` | Calls `f` on each node's `content`. Returns immediately when `f` is `NULL`. |
| `ft_lstmap` | Allocates a new list by applying `f` to each node's `content`. Returns `NULL` when `lst` or `f` is `NULL`. If a node after the first cannot be allocated, the partial list is passed to `ft_lstclear` with `del`. |

## Layout

The repository is flat: `Makefile`, `libft.h`, and 43 `ft_*.c` files. Of those, 34 are on the `all` target and the 9 `ft_lst*.c` files are on the `bonus` target.

`ft_split.c`, `ft_strtrim.c`, and `ft_itoa.c` keep their helpers `static`. `ft_atoi.c` also defines `ft_isspace`, which is used by `ft_atoi` and is not declared in `libft.h`.
