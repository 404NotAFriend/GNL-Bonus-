<div align="center">

<!-- Animated Header -->
<img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Open%20Book.png" width="80"/>

# 📖 get_next_line - Line by Line File Reader

<img src="https://img.shields.io/badge/Score-125%2F125-success?style=for-the-badge&logo=42&logoColor=white"/>
<img src="https://img.shields.io/badge/Circle-1-00BABC?style=for-the-badge&logo=42&logoColor=white"/>
<img src="https://img.shields.io/badge/Language-C-00599C?style=for-the-badge&logo=c&logoColor=white"/>
<img src="https://img.shields.io/badge/Norminette-passing-success?style=for-the-badge&logo=42&logoColor=white"/>

**Reading a line from a file descriptor is far too tedious... until now!**

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="600"/>

</div>

---

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Light%20Bulb.png" width="25"/> About The Project

**get_next_line** is a function that reads and returns a single line from a file descriptor. This project introduces you to the powerful concept of **static variables** in C, allowing your function to "remember" its state between calls.

This is your first deep dive into:
- 📂 **File I/O operations** with `read()`
- 🧠 **Static variables** for persistent state
- 📦 **Buffer management** and optimization
- 🔄 **Dynamic memory allocation** patterns
- 🎯 **Edge case handling** (EOF, empty lines, huge files)

By the end of this project, you'll understand how to efficiently read files line by line, regardless of buffer size or file content!

---

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Travel%20and%20places/Rocket.png" width="25"/> Features

<table>
<tr>
<td width="50%">

### 🎯 Core Features
- ✅ **Read from any file descriptor**
- ✅ **Returns one line per call**
- ✅ **Handles multiple file descriptors** (Bonus)
- ✅ **Works with any buffer size**
- ✅ **Detects end of file**
- ✅ **Perfect memory management**

</td>
<td width="50%">

### 💪 Technical Highlights
- ✅ **Static variables** for state persistence
- ✅ **Dynamic buffer allocation**
- ✅ **Efficient reading strategy**
- ✅ **Newline detection**
- ✅ **Memory leak-free**
- ✅ **Norm-compliant code**

</td>
</tr>
</table>

---

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Gear.png" width="25"/> Technical Stack

![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![Make](https://img.shields.io/badge/Make-427819?style=for-the-badge&logo=cmake&logoColor=white)
![GCC](https://img.shields.io/badge/GCC-00599C?style=for-the-badge&logo=gnu&logoColor=white)
![Valgrind](https://img.shields.io/badge/Valgrind-3B4D50?style=for-the-badge&logo=gnu&logoColor=white)
![Norminette](https://img.shields.io/badge/Norminette-42-00BABC?style=for-the-badge)

---

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/File%20Folder.png" width="25"/> Project Structure

```
get_next_line/
├── get_next_line.h          # Header file with prototypes
├── get_next_line.c          # Main GNL implementation
├── get_next_line_utils.c    # Utility functions
├── get_next_line_bonus.h    # Bonus header (multiple FDs)
├── get_next_line_bonus.c    # Bonus implementation
├── get_next_line_utils_bonus.c
└── README.md                # This file
```

---

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Hammer%20and%20Wrench.png" width="25"/> Installation & Usage

### Prerequisites
- GCC compiler
- Make (optional)

### Compilation

```bash
# Clone the repository
git clone https://github.com/404NotAFriend/get_next_line.git
cd get_next_line

# Compile with specific buffer size
gcc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c

# Compile bonus (multiple file descriptors)
gcc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line_bonus.c get_next_line_utils_bonus.c
```

### Using get_next_line in Your Project

```c
#include "get_next_line.h"
#include <fcntl.h>
#include <stdio.h>

int main(void)
{
    int fd;
    char *line;
    
    // Open a file
    fd = open("example.txt", O_RDONLY);
    if (fd < 0)
        return (1);
    
    // Read line by line
    while ((line = get_next_line(fd)) != NULL)
    {
        printf("%s", line);
        free(line);  // Don't forget to free!
    }
    
    close(fd);
    return (0);
}
```

---

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Briefcase.png" width="25"/> Function Prototype

### Mandatory Part

```c
char *get_next_line(int fd);
```

**Parameters:**
- `fd`: File descriptor to read from

**Return value:**
- A line read from the file descriptor (including `\n` if present)
- `NULL` when end of file is reached or on error

### Bonus Part (Multiple File Descriptors)

```c
char *get_next_line(int fd);
```

Same prototype, but handles multiple file descriptors simultaneously!

```c
int fd1 = open("file1.txt", O_RDONLY);
int fd2 = open("file2.txt", O_RDONLY);

line1 = get_next_line(fd1);  // Read from file1
line2 = get_next_line(fd2);  // Read from file2
line3 = get_next_line(fd1);  // Back to file1
```

---

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Brain.png" width="25"/> How It Works

### The Magic of Static Variables

```c
char *get_next_line(int fd)
{
    static char *saved;  // Persists between function calls!
    char *line;
    
    // saved remembers leftover text from previous calls
    // This allows us to continue where we left off
    
    return (line);
}
```

### Reading Strategy

```
1. Read BUFFER_SIZE bytes from fd
2. Store in static buffer
3. Search for newline '\n'
4. If found: return line, save remainder
5. If not: continue reading and concatenate
6. Repeat until '\n' or EOF
```

### Buffer Size Flexibility

```bash
# Works with any buffer size!
gcc -D BUFFER_SIZE=1    # Read 1 byte at a time
gcc -D BUFFER_SIZE=42   # Read 42 bytes at a time
gcc -D BUFFER_SIZE=9999 # Read 9999 bytes at a time
```

---

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Magnifying%20Glass%20Tilted%20Left.png" width="25"/> Usage Examples

### Example 1: Simple File Reading

```c
int fd = open("story.txt", O_RDONLY);
char *line;

while ((line = get_next_line(fd)))
{
    printf("%s", line);
    free(line);
}
close(fd);
```

### Example 2: Reading from STDIN

```c
char *line;

printf("Enter text (Ctrl+D to end):\n");
while ((line = get_next_line(STDIN_FILENO)))
{
    printf("You wrote: %s", line);
    free(line);
}
```

### Example 3: Multiple Files (Bonus)

```c
int fd1 = open("file1.txt", O_RDONLY);
int fd2 = open("file2.txt", O_RDONLY);
int fd3 = open("file3.txt", O_RDONLY);

char *line1 = get_next_line(fd1);
char *line2 = get_next_line(fd2);
char *line3 = get_next_line(fd3);

// All three files maintain independent reading positions!

free(line1);
free(line2);
free(line3);

close(fd1);
close(fd2);
close(fd3);
```

---

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Books.png" width="25"/> Key Learnings

<table>
<tr>
<td width="50%">

### 💡 Technical Concepts
- ✅ **Static variables** and their lifecycle
- ✅ **File descriptors** and system calls
- ✅ **read()** system call
- ✅ **Buffer management**
- ✅ **String manipulation**
- ✅ **Dynamic memory allocation**
- ✅ **Memory leak prevention**

</td>
<td width="50%">

### 🎯 Skills Developed
- ✅ **State management**
- ✅ **Edge case handling**
- ✅ **Efficient algorithms**
- ✅ **Memory optimization**
- ✅ **Code modularity**
- ✅ **Debugging complex scenarios**
- ✅ **Testing strategies**

</td>
</tr>
</table>

---

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Pushpin.png" width="25"/> Edge Cases to Handle

<table>
<tr>
<td width="50%">

### 🚨 Critical Cases
- Empty file
- File with single character
- File with no newlines
- File with only newlines
- Very long lines (>10000 chars)
- `BUFFER_SIZE = 1`
- `BUFFER_SIZE = 10000000`

</td>
<td width="50%">

### 💡 Tricky Cases
- Invalid file descriptor
- Closed file descriptor
- End of file with no final newline
- Reading from `/dev/random`
- Switching between multiple FDs
- Memory allocation failures
- Binary files (undefined behavior)

</td>
</tr>
</table>

---

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Chart%20Increasing.png" width="25"/> Project Stats

```c
typedef struct s_gnl_stats {
    int     lines_of_code;      // ~200 lines
    int     functions;          // 5-8 functions
    int     static_vars;        // 1 (or array for bonus)
    int     memory_leaks;       // 0 (Valgrind approved)
    int     norm_errors;        // 0 (Norminette passing)
    int     score;              // 125/125 (with bonus)
    char    *difficulty;        // "Medium"
} t_gnl_stats;
```

---

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Magnifying%20Glass%20Tilted%20Left.png" width="25"/> Testing

### Memory Leaks Testing
```bash
# Create a test file
echo -e "Line 1\nLine 2\nLine 3" > test.txt

# Compile with debug flags
gcc -Wall -Wextra -Werror -g -D BUFFER_SIZE=42 *.c

# Test with valgrind
valgrind --leak-check=full --show-leak-kinds=all ./a.out
```

### Buffer Size Testing
```bash
# Test with different buffer sizes
gcc -D BUFFER_SIZE=1 *.c && ./a.out
gcc -D BUFFER_SIZE=42 *.c && ./a.out
gcc -D BUFFER_SIZE=9999 *.c && ./a.out
gcc -D BUFFER_SIZE=10000000 *.c && ./a.out
```

### Recommended Testers
- [gnlTester](https://github.com/Tripouille/gnlTester) - Comprehensive tester
- [GNL_lover](https://github.com/charMstr/GNL_lover) - Another solid option
- [42_GNL_Tester](https://github.com/Mazoise/42TESTERS-GNL) - Multiple test scenarios

---

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Light%20Bulb.png" width="25"/> Implementation Tips

### Tip 1: Efficient Buffer Reading
```c
// Read in chunks, not byte by byte
ssize_t bytes_read = read(fd, buffer, BUFFER_SIZE);
```

### Tip 2: Clean Static Variable Management
```c
// Always free and reset static on EOF or error
if (error_condition)
{
    free(saved);
    saved = NULL;
    return (NULL);
}
```

### Tip 3: Newline Detection
```c
// Use strchr() or custom implementation
char *newline_pos = ft_strchr(saved, '\n');
```

### Tip 4: Memory Management Pattern
```c
// Allocate, check, use, free - in that order!
line = malloc(size);
if (!line)
{
    free(saved);
    saved = NULL;
    return (NULL);
}
```

---

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Memo.png" width="25"/> The Norm Compliance

This project strictly follows the 42 School Norm:
- ✅ Maximum 25 lines per function
- ✅ Maximum 80 columns per line
- ✅ Maximum 5 functions per file
- ✅ No forbidden keywords
- ✅ Proper variable declarations
- ✅ **Global variables forbidden** (static inside functions OK!)
- ✅ **lseek() forbidden**

---

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Brain.png" width="25"/> Common Pitfalls to Avoid

<table>
<tr>
<td width="50%">

### ❌ Memory Management
- Not freeing static buffer on error
- Memory leaks on allocation failures
- Double freeing static variable
- Not checking malloc return values

</td>
<td width="50%">

### ❌ Logic Errors
- Reading entire file at once
- Not handling empty lines correctly
- Forgetting about leftover buffer content
- Not resetting static on EOF

</td>
</tr>
</table>

---

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Smilies/Star-Struck.png" width="25"/> What's Next?

After mastering get_next_line, you'll be ready for:
- 🎮 **so_long** - Use GNL to read map files!
- 🔄 **push_swap** - Read numbers from input
- 🐚 **minishell** - Read commands from terminal
- 🕹️ **FdF** - Parse 3D map files

You'll use get_next_line in almost every future project!

---

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Link.png" width="25"/> Resources

- [42 get_next_line Subject](https://cdn.intra.42.fr/pdf/pdf/123456/en.subject.pdf)
- [read() Man Page](https://man7.org/linux/man-pages/man2/read.2.html)
- [Static Variables in C](https://www.geeksforgeeks.org/static-variables-in-c/)
- [File Descriptors Explained](https://www.computerhope.com/jargon/f/file-descriptor.htm)

---

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Mobile%20Phone.png" width="25"/> Contact

**Bruno Gomes** - 42 Porto Student

[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:brunodrcgomes@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/meetbrunogomes/)
[![42](https://img.shields.io/badge/42-000000?style=for-the-badge&logo=42&logoColor=white)](https://profile.intra.42.fr/users/bramalho)

---

<div align="center">

### 💡 Pro Tips

<img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Smilies/Nerd%20Face.png" width="20"/> **Test with BUFFER_SIZE=1 first** - If it works there, it works everywhere

<img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Food/Hot%20Beverage.png" width="20"/> **Draw the buffer states** - Visualize what's happening

<img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Smilies/Star-Struck.png" width="20"/> **Always free the returned line** - Memory leaks are evaluation killers

<img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Smilies/Smiling%20Face%20with%20Sunglasses.png" width="20"/> **Use helper functions liberally** - Keep main logic clean

</div>

---

<div align="center">

### 🏆 Achievement Unlocked!

<img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Activities/Trophy.png" width="60"/>

**Static Variables Master - 125/125**

*"One line at a time, until there are no more lines!"*

<br>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer"/>

</div>
