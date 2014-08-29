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

