Extmods is a group of extopts library functions designated to
implement easily extendable command interface in CLI-utility.

Command-oriented interface presented by extmods extension provides
capabilities to create easily extendable CLI like *git*, *systemctl*,
*busybox* etc..

The main concept here is *module* also referred as *command*. Term
*module* is more accurate from source code point of view, whilst
*command* better suits CLI-program usage. For instance, *git* utility
has *commands* *add*, *commit*, *pull*, *busybox* - *cp*, *ls*, *cat*
etc.

As was mentioned earlier, extmods can implement *busybox*-like
behaviour. This means two possible command extraction policies:

- command presented by first argument in command line:
  * `busybox cp test.src test.dst` - command *cp*
  * `busybox ls` - command *ls*
  * `git add src/main.c` - command *add*
- command presented executable name. For instance it can be done by
  symbolic links:
  * `/usr/bin/cp -> /usr/bin/busybox` - `/usr/bin/cp` will run exactly
    as `barebox cp` (command *cp*)
  * `/usr/bin/ls -> /usr/bin/busybox` - command *ls*
- user-defined policy

From source code point of view extmods not only helps to implement
such behaviour but also assists with usage autogeneration for
command-oriented CLI.


# Command-based command line arguments parsing

Extmod use in code can be split into next major points:

* module implementation;
* module selection logic;
* module execution;

Fully working example with single module:

```c
#include <stdio.h>
#include <extopts/extmods.h>


int my_module(int argc, char *argv[])
{
	printf("Module executed!\n");

	return 0;
}

EXTMOD_DECL(my, my_module, NULL,
			"My module description", NULL)

int main(int argc, char *argv[])
{
	struct extmod *module;
	int ret = 0;

	module = extmod_find("my");
	
	if (module)
		ret = extmod_exec(argc, argv, module);

	return ret;
}
```

Elements of this example will be discussed later.

## Module implementation

Module creation takes following steps:

1. implement function with prototype `main(int argc, char *argv[])`.

   Since this is just like usual main-function, you can easily compose
   set of little tools into one executable using each *main()* as exec
   function of extmod. This will help to keep already present command
   line arguments parsing without re-writing it to extopts.

2. register module with macro
   [EXTMOD_DECL](https://github.com/githaff/extopts/wiki/API#extmod-declaration).

   Macro usage:

```c
EXTMOD_DECL(NAME, EXEC, OPTS, DESC_SHORT, DESC)
```

   where:
   * `NAME` - name of module. Should comply with common C variables
     naming rules. This macro will create *extmod* structure named
     extmod_<NAME> and append it to array `extmods` of size
     `extmods_num`;
   * `EXEC` - module main() function which is executed by
     `extmod_exec()` call;
   * `OPTS` - optional array of extopt options for module. This option
     is used only for:
     - helping to compose module usage;
     - getting options access from outside module.
   * `DESC_SHORT` - short module description. Used in brief modules
     listing with call `extmods_usage_list()`;
   * `DESC` - long module description used by call `extmod_print_desc`
     to print module help. Keyword [[OPTIONS]] is replaced with output
     of `extmod_print_opts()` (inserts OPTS description).

   After this module declaration module can be found statically (by
   accessing structure extmod_<NAME>) or dynamically by using call
   `extmod_find()`.

**Note:** it is usually a good practice to implement modules in
separate source files.

## Selecting module

This stage implies that module to execute is determined from command
line arguments.

As was mentioned previously, user can either use default module
extraction policy or implement own scheme. As mentioned earlier,
default policy presents *busybox*-like behaviour:

1. module name is same as executable name (*argv[0]*);
2. if no such module was found then module name is inferred from first
   (*argv[1]*) command line argument. After that, if such module was
   found, this argument is extracted from command line.

This behaviour is implemented in function
[extmod_extract](https://github.com/githaff/extopts/wiki/API#extmod_extract). Usage
example:

```c
module = extmod_extract(&argc, argv);
if (module)
	ret = extmod_exec(argc, argv, module);
```

Here is more complex case of program with multiple modules and main
non-module mode with simple *-h|--help* and *--version* options.

```c
#include <stdio.h>
#include <extopts/extopts.h>
#include <extopts/extmods.h>


bool opts_help;
bool opts_version;
int opts_int = 0;
const char *opts_str = "";


struct extopt main_opts[] = {
	EXTOPTS_HELP(&opts_help),
	EXTOPTS_VERSION(&opts_version),
	EXTOPTS_END
};

struct extopt int_opts[] = {
	{
		.name_long = "int",
		.name_short = 'i',
		EXTOPT_ARG_INT("INT", &opts_int),
		.desc = "some int argument",
	},
	EXTOPTS_END
};

struct extopt str_opts[] = {
	{
		.name_long = "str",
		EXTOPT_ARG_STR("STR", &opts_str),
		.desc = "some string argument",
	},
	EXTOPTS_END
};


int int_module(int argc, char *argv[])
{
	printf("Integer module executed!\n");

	if (extopts_get(&argc, argv, int_opts))
		return 1;
	printf("  int variable: %d\n", opts_int);

	return 0;
}

int str_module(int argc, char *argv[])
{
	printf("String module executed!\n");

	if (extopts_get(&argc, argv, str_opts))
		return 1;
	printf("  string variable: \"%s\"\n", opts_str);

	return 0;
}


EXTMOD_DECL(int, int_module, int_opts,
			"Integer module description",
			"Here goes the full integer module description.\n"
			"\n"
			"Module options:\n"
			"[[OPTIONS]]")
EXTMOD_DECL(str, str_module, str_opts,
			"String module description",
			"Here goes the full string module description.\n"
			"\n"
			"Module options:\n"
			"[[OPTIONS]]")


int main(int argc, char *argv[])
{
	struct extmod *module;
	int ret = 0;

	module = extmod_extract(&argc, argv);
	
	if (module)
		ret = extmod_exec(argc, argv, module);
	else {
		ret = extopts_get(&argc, argv, main_opts);
		if (ret)
			return 1;

		if (opts_help) {
			printf("-pring main help-\n");
			return 0;
		}
		if (opts_version) {
			printf("-pring main version-\n");
		}
	}

	return ret;
}
```

Using this example:

```
$ ./a.out str --str asdf
String module executed!
  string variable: "asdf"
```

```
$ ./a.out --help
-pring main help-
```

```
$ ln -s a.out int
$ ./int --int 42
Integer module executed!
  int variable: 42
```

**Note:** in this use case it would be a good idea to check execname
in case `extmod_exec` failed. For example, if we create link
*/usr/bin/qwerty* -> */usr/bin/my-tool* it should then fail executing
*/usr/bin/qwerty* since there is no module *qwerty*. This can be done
in *main()* function with:

```c
if (module)
	extmod_exec(argc, argv, module);
else {
	char *execname = basename(argv[0]);
	if (strcmp(execname, "a.out")) {
		fprintf(stderr, "%s: module not found\n", execname);
		return 1;
	}
	
	if (extopts_get(&argc, argv, main_opts))
		return 1;
```

Then with unknown execname it will behave like this:

```
$ ln -s a.out qwerty
$ ./qwerty 
qwerty: module not found
```

## Module execution

Module can be executed with function `extmod_exec()`. This will call
`exec` handler from passed module with specified command line
arguments.

During `extmod_exec()` execution time global variables `extmod` and
`extmodname` are set to current extmod struct and extmod name.


# Usage autogeneration

Like extopts, extmods allows to autogenerate usage based on options
and modules description.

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

## Functions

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
