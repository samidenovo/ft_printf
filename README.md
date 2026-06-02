*This project has been created as part of the 42 curriculum by samalves.*

# ft_printf

## Description

`ft_printf` is a custom implementation of the standard C `printf` function, developed as part of the 42 curriculum at **42 Berlin**.

The goal of this project is to recreate the core behavior of `printf` by parsing a format string, handling variadic arguments, printing formatted output to standard output, and returning the number of characters printed.

The project builds a static library named `libftprintf.a`.

## Library Description

This library provides the function:

- `ft_printf`

The `ft_printf` function receives a format string and a variable number of arguments. It scans the format string character by character and prints either regular characters or formatted values depending on the conversion specifier found after `%`.

The implementation uses `stdarg.h` to work with variadic arguments and `write` to output characters to standard output.

### Supported Conversions

The implementation supports the following conversion specifiers:

- `%c` prints a single character
- `%s` prints a string
- `%p` prints a pointer address in hexadecimal format
- `%d` prints a signed decimal integer
- `%i` prints a signed decimal integer
- `%u` prints an unsigned decimal integer
- `%x` prints an unsigned integer in lowercase hexadecimal
- `%X` prints an unsigned integer in uppercase hexadecimal
- `%%` prints a percent sign

### Helper Functions

The project is organized into helper functions for each output type:

- `ft_putchar` writes a single character
- `ft_putstr` writes a string and handles `NULL` strings as `(null)`
- `ft_phex` writes pointer addresses and handles null pointers as `(nil)`
- `ft_decimal` writes signed decimal integers
- `ft_unsdecimal` writes unsigned decimal integers
- `ft_hexlow` writes lowercase hexadecimal numbers
- `ft_hexupp` writes uppercase hexadecimal numbers

## Instructions

### Compilation

To compile the library:

~~~sh
make
~~~

The compiled static library will be generated as:

~~~sh
libftprintf.a
~~~

To remove object files:

~~~sh
make clean
~~~

To remove object files and the compiled library:

~~~sh
make fclean
~~~

To rebuild the project from scratch:

~~~sh
make re
~~~

### Usage Example

Create a `main.c` file:

~~~c
#include "ft_printf.h"

int main(void)
{
    ft_printf("Hello, %s!\n", "42");
    ft_printf("Number: %d\n", 42);
    ft_printf("Hex: %x\n", 42);
    return (0);
}
~~~

Compile it with the library:

~~~sh
cc main.c -L. -lftprintf -o test
~~~

Run:

~~~sh
./test
~~~

## Technical Skills Practiced

This project focuses on:

- C programming
- Variadic functions
- Format string parsing
- Character output with `write`
- Integer to string-style conversion
- Decimal and hexadecimal number formatting
- Pointer address formatting
- Recursive output functions
- Static library creation
- Makefile usage

## Resources

Classic references related to this project:

- `man 3 printf`
- `man 3 stdarg`
- `man 2 write`
- The C Programming Language, Brian W. Kernighan and Dennis M. Ritchie
- GNU C Library documentation
- 42 ft_printf project subject

## Use of AI

AI was used only to help prepare this README file for GitHub presentation.

Specifically, AI was used to:

- Review the project structure
- Identify the files and functions present in the repository
- Organize the README according to the requested 42 format
- Improve wording for clarity and recruiter readability

AI was not used to write, modify, debug, or generate the source code of the project.
No source files, headers, or Makefiles were modified as part of this README preparation.
