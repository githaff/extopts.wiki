One of major features of extopt library is usage autogeneration. This
allows you to print aligned usage info into stdout stream based on
info in extopt description structures.

Both extopts and extmods have their means of usage generation.


# Extopts usage

Simpliest extopts-based applications can prepare usage output based on
extopt structures description array.

All info required for usage generation is presented with fields
`name_long`, `name_short`, `desc`, `arg_name` struct `extopt`.

Usage print can be preformed with call
[extopts_usage()](https://github.com/githaff/extopts/wiki/API#extopts_usage).

Simple example:

```c
#include <stdio.h>
#include <extopts/extopts.h>


int opts_int = 31;
const char *opts_str = NULL;
bool opts_flag = false;

struct extopt opts[] = {
	{
		.name_long = "str",
		EXTOPT_ARG_STR("STR", &opts_str),
		.desc = "some string argument",
	}, {
		.name_long = "int",
		.name_short = 'i',
		EXTOPT_ARG_INT("INT", &opts_int),
		.desc = "some int argument plus really long description "
		"which probably will be aligned and sliced into separate "
		"lines during usage generation",
	}, {
		.name_short = 'f',
		EXTOPT_NO_ARG(&opts_flag),
		.desc = "some boolean argument option",
	},
	EXTOPTS_END
};

int main(int argc, char *argv[])
{
	extopts_usage(opts);

	return 0;
}
```

This example will produce following output:

```
      --str STR    some string argument
  -i, --int INT    some int argument plus really long description which probably
                   will be aligned and sliced into separate lines during usage
                   generation
  -f               some boolean argument option
```

**Note:** there are also usage autogeneration functions regarding
extmods usage which is described on
[extmods](https://github.com/githaff/extopts/wiki/Extmods#usage-autogeneration)
page.


# Extmods usage

Like extopts allows to print options-based usage, extmods can compose
modules usage. It includes list of accessible modules and module
description.

Modules-related usage autogeneration is much simplier than
[extopts](https://github.com/githaff/extopts/wiki/Usage#usage-autogeneration)
case. It only needs specified `DESC_SHORT` and `DESC` fields in module
registration with `EXTMOD_DECL(NAME, EXEC, OPTS, DESC_SHORT, DESC)`.

- `DESC_SHORT` contains simple description of module which will be
  used in function `extmods_usage_list()`. Typically it is
  one-liner. In case of need it will be wrapped automatically like it
  is done with options descriptions in function `extopts_usage()`.
- `DESC` contains full module description. It is not used by
  autogeneration itself but it is nice to have description with whole
  module registration. It can be printed then with
  `extmod_print_desc()` function. Substring `[[OPTIONS]]` gets
  replaced with `extmod_print_opts()` output which allows to embed
  module extopts (specified with `OPTS` field of `EXTMOD_DECL`) into
  description.

There are three function related to extmods usage autogeneration

```c
void extmods_usage_list(void);
```

This function will compose list of extmods with their short
descriptions. Typical output from extopts example with modules configuration:

```c
EXTMOD_DECL(int, int_module, int_opts,
			"Testing integer arguments parsing "
			"(int, long int, long long int)", NULL)
EXTMOD_DECL(uint, uint_module, uint_opts,
			"Testing unsigned integer arguments parsing "
			"(uint, long uint, long long uint)", NULL)
EXTMOD_DECL(float, float_module, float_opts,
			"Testing floating point arguments parsing "
			"(float, double, long double)", NULL)
EXTMOD_DECL(str, str_module, str_opts,
			"Testing string arguments parsing "
			"(strings, chars)", NULL)
```

will be printed with `extmods_usage_list()` like:

```
  int      Testing integer arguments parsing (int, long int, long long int)
  uint     Testing unsigned integer arguments parsing (uint, long uint, long
           long uint)
  float    Testing floating point arguments parsing (float, double, long double)
  str      Testing string arguments parsing (strings, chars)
```

```c
void extmod_print_opts(struct extmod *module);
```

this function prints description of module options. Basically it just
redirects call to `extopts_usage()` function.


```c
void extmod_print_desc(struct extmod *module);
```

This function simply prints module description from `desc` field of
`extmod` structure (`DESC` field in `EXTMOD_DECL` macro) replacing
`[[OPTIONS]]` substring with output of function `extmod_print_opts()`.

## Example

Typical global utility help can be composed with extmods
autogeneration:

```c
printf("Usage: %s [OPTIONS] COMMAND [COMMAND_OPTIONS]\n"
       "This is extopts test.\n", extname);
printf("\n");
printf("Commands:\n");
extmods_usage_list();
printf("\n");
printf("Options:\n");
extopts_usage(opts);
```

This will produce help in next format (taken from extopts example):

```
Usage: example [OPTIONS] COMMAND [COMMAND_OPTIONS]
This is extopts test.

Commands:
  int      Testing integer arguments parsing (int, long int, long long int)
  uint     Testing unsigned integer arguments parsing (uint, long uint, long
           long uint)
  float    Testing floating point arguments parsing (float, double, long double)
  str      Testing string arguments parsing (strings, chars)

Options:
      --special INT    special option (takes integer and multiplies it on 2)
  -f, --flag           boolean flag
  -h, --help           print this help and exit
      --version        print version information and exit
```

Module help than can be printed with

```c
extmod_print_desc(extmod);
```

For example in tobin utility for module declared like:

```c
EXTMOD_DECL(tobin, tobin_main, tobin_opts,
			"Binary calculator",
			"Usage: embox-tobin [OPTION]... EXPRESSION\n"
			"This utility implements basic binary calculator functions with central ability\n"
			"to output result of expression in readable binary form.\n"
			"\n"
			"Options:\n"
			"[[OPTIONS]]\n"
			"It works only with integer data types.\n"
			"Supported operators: +, -, /, %, <<, >>, (, )\n"
			"Supported types: 8, 16, 32, 64 bit.\n"
			"Data type for each used value can be specified in () right before the value\n"
			"itself.\n"
			"\n"
			"Examples:\n"
			"embox tobin 0xee488f10\n"
			"embox tobin 0x00000000ee488f10\n"
			"embox tobin 0x00001fde 0x1242 0xdeadbeef\n"
			"embox tobin --diff 0x23 0xee48f120 0x4fd1\n"
			"embox tobin \"4 + 8 << (2 - 1)\"\n"
			"embox tobin 0x52ea \"(0x18 << 5) + 0x8937ffee\"")
```

output will be:

```
Usage: embox-tobin [OPTION]... EXPRESSION
This utility implements basic binary calculator functions with central ability
to output result of expression in readable binary form.

Options:
  -d, --diff       highlight difference between selected expressions
  -c, --common     highlight common part between selected expressions
  -l, --list       print results in for of a list (vertically one after another)
  -b SIZE          size of internal data type in bits. 8, 16, 32, 64 are
                   supported. 32 is default.
  -h, --help       print this help and exit
      --version    print version information and exit

It works only with integer data types.
Supported operators: +, -, /, %, <<, >>, (, )
Supported types: 8, 16, 32, 64 bit.
Data type for each used value can be specified in () right before the value
itself.

Examples:
embox tobin 0xee488f10
embox tobin 0x00000000ee488f10
embox tobin 0x00001fde 0x1242 0xdeadbeef
embox tobin --diff 0x23 0xee48f120 0x4fd1
embox tobin "4 + 8 << (2 - 1)"
embox tobin 0x52ea "(0x18 << 5) + 0x8937ffee"
```
