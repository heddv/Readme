*This project has been created as part of the 42 curriculum by kislamov.*

# Description
The project consists of writing the get_next_line function, which reads from a file descriptor and returns the line that has been read. Each time the function is called, it returns the next line from the file.

### Prototype
```c
char	*get_next_line(int fd);
```

Each call to the function attempts to read a file accesed through a file descriptor, which is an integer greater than 2 (0, 1 and 2 are already used for stdin, stdout and stderr).

A file descriptor is like a reference to the file being read.

This project involves a lot of memory management, so we need to check for memory leaks using valgrind.
It is a very useful function that helped me better understand how file reading works and how to manage different file descriptor management. It also helped me improve my memory allocation skills.

# Project structure
```bash
├── get_next_line.c
├── get_next_line.h
├── get_next_line_utils.c
├── README.md
├── test2.txt
├── test3.txt
└── test.txt
```

### Test result exemple
There are some test files in the project that you can compile to see the results.

```bash
➜  get_next_line git:(main) ✗ ./a.out | cat -e                                                  
GNL :Lorem Ipsum is simply dummy text.$
GNL :Lorem Ipsum has been the industry's since the 1500s,$
GNL :when an unknown printer took to make a type specimen book.$
GNL :It has survived not only five centuries,$
GNL :It was popularised in the 1960s with the release of!$
GNL :Letraset sheets containing Lorem Ipsum passages,$
GNL :software like Aldus PageMaker including versions of Lorem Ipsum.$
GNL :$
GNL :hgn$
GNL :jk$
GNL :jkjnkn%                                           
➜  get_next_line git:(main) ✗ 
```

### Used functions
- `ft_strlen` : the length of the string
- `ft_strjoin` : join two strings
- `ft_strchr` : looking up for a specific character
- `ft_calloc` : allocate with malloc and sets memory to 0
- `ft_memset` : sets memory to 0 (ft_calloc calls ft_memset)

# Instructions
### Testing
This main function reads the entire file line by using a while loop. Make sure to close the file using close() after opening it with open() in C to avoid file descriptor leaks.

```c
int main(void)
{
	int fd = open("test.txt", O_RDONLY);
	if (fd < 0)
		return (1);

	char *gnl = get_next_line(fd); // then try with fd = 0 (terminal)
	
	while (gnl) {
		printf("GNL :%s", gnl);
		free(gnl);
		gnl = get_next_line(fd);  // then try with fd = 0 (terminal)
	}
	//printf("%s", gnl); // if fd est -1
    close(fd);
	return (0);
}
```

### If testing in stdin (keyboard/terminal)
After running the program, type some lines, then type CTRL + D to end.
You will see the output of ```get_next line```.

## Compilation
No makefile required. You can compile the project using :

```bash
cc -Wall -Wextra -Werror get_next_line.c get_next_line_utils.c
./a.out | cat -e (to see whether a $ for new line or a % for the last line)
```

You can also compile it by specifying the `BUFFER_SIZE`:

```bash
cc -Wall -Wextra -Werror get_next_line.c get_next_line_utils.c -D BUFFER_SIZE=10
```

### To check leaks

```bash
valgrind --leak-check=full --show-leak-kinds=all --track-origins=yes --track-fds=yes ./a.out
```

# Resources
YouTube videos, websites, and peer learning helped me solve the different problems i encountered.

The VS code debbuger is a very useful in this project. It shows how each line of code executes and how the buffer is filled with the characters being read.

### References
You can start by watching this [Youtube video](https://www.youtube.com/watch?v=-Mt2FdJjVno)

- Documentation about [file descriptors](https://www.codequoi.com/en/handling-a-file-by-its-descriptor-in-c/)
- The use of [static variables](https://www.geeksforgeeks.org/c/static-variables-in-c/)

### Techniques
Working with double pointers is one of the key techniques for handling strings in C.

# Algorithm
The `get_next_line` function is designed to read a file descriptor line by line and return each lines including the newline character \n.

- 1 `read_line` reads BUFFER_SIZE characters and appends them to a buffer.
- 2 `create_line` determines the exact size of the line to allocate memory efficiently, avoiding over-allocation, and then copies the necessary characters into the line.
- 3 `update_tmp_buf` creates a new buffer containing the charcaters that are left after extracting the line.

If everything goes well, the function creates the line.
For the last line, the temporary buffer is freed since it will no longer be used.

### Why using this technic
Because it efficiely manages memory allocation and deallocation.
