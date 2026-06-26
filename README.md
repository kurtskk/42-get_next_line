This project has been created as part of the 42 curriculum by kgagliar.

# get_next_line

## Description

get_next_line is an I/O project from the 42 curriculum. The goal is to implement a function that reads from a file descriptor and returns one line at a time — including the terminating `\n` when present. Each successive call to `get_next_line` picks up exactly where the previous one left off, regardless of the buffer size used internally.

The project enforces understanding of static variables, memory management, file descriptors, and how to handle partial reads efficiently using a persistent stash.

## Project Structure

```
get_next_line/
├── get_next_line.c             # Core logic — single file descriptor
├── get_next_line.h             # Header for mandatory part
├── get_next_line_utils.c       # Helper functions (strlen, strchr, strdup, strjoin)
├── get_next_line_bonus.c       # Bonus logic — multiple file descriptors
├── get_next_line_bonus.h       # Header for bonus part
└── get_next_line_utils_bonus.c # Helper functions for bonus
```

## How It Works

Every call to `get_next_line` goes through three stages:

**1. Read into stash** — `ft_read_stash` reads from the file descriptor in chunks of `BUFFER_SIZE` bytes, appending each chunk to a persistent `stash` string until a newline is found or EOF is reached.

**2. Extract the line** — `ft_line_extract` scans the stash for the first `\n` and returns everything up to and including it as the line. If no newline exists, it returns whatever remains.

**3. Update the stash** — `ft_stash` trims the returned line from the front of the stash, so the next call starts from the right position.

### Static variable

The stash is declared as a `static char *` inside `get_next_line`, which means it persists between calls without being passed as a parameter. This is what allows the function to remember its position across multiple calls on the same file descriptor.

### Bonus — Multiple file descriptors

The bonus version replaces the single static pointer with a static array `stash[STASH_MAX]`, indexed by the file descriptor number. This allows reading from up to 1024 different file descriptors independently and simultaneously without any state collision between them.

```c
static char *stash[STASH_MAX]; // one stash per fd
```

## BUFFER_SIZE

`BUFFER_SIZE` controls how many bytes are read from the file descriptor per `read()` call. It defaults to 42 but can be overridden at compile time:

```bash
gcc -D BUFFER_SIZE=1 get_next_line.c get_next_line_utils.c
gcc -D BUFFER_SIZE=9999 get_next_line.c get_next_line_utils.c
```

The function works correctly for any positive value of `BUFFER_SIZE`.

## Helper Functions

The `_utils` files contain stripped-down versions of standard string functions, prefixed with `ft_gnl_` to avoid conflicts with libft or other libraries:

| Function | Description |
|----------|-------------|
| `ft_gnl_strlen` | Returns the length of a string |
| `ft_gnl_strchr` | Finds the first occurrence of a character |
| `ft_gnl_strdup` | Duplicates a string |
| `ft_gnl_strjoin` | Joins two strings and frees the first |

`ft_gnl_strjoin` frees `s1` after joining — this is intentional and keeps the stash building loop clean, since the old stash is always replaced by the new concatenated one.

## Error Handling

`get_next_line` returns `NULL` on:

- Invalid file descriptor (`fd < 0`)
- `BUFFER_SIZE` of 0 or less
- Read error
- End of file with nothing left to return
- Memory allocation failure

## Usage

```c
#include "get_next_line.h"

int main(void)
{
    int     fd;
    char    *line;

    fd = open("file.txt", O_RDONLY);
    while ((line = get_next_line(fd)) != NULL)
    {
        printf("%s", line);
        free(line);
    }
    close(fd);
    return (0);
}
```

Compile:

```bash
gcc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c -o gnl
```

## Resources

- [get_next_line — 42 project guide](https://harm-smits.github.io/42docs/projects/get_next_line)
- [Static variables in C](https://www.geeksforgeeks.org/static-variables-in-c/)
- [File descriptors explained](https://www.computerhope.com/jargon/f/file-descriptor.htm)
