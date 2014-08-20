# Extopts

This portion of API presents basic extopts library functionality. Here
'basic' means simpliest CLI use case - parsing command line arguments,
extracting their parameters, leaving the rest to be handeled by
programmer directly.

To use basic extopts

```c
#include <extopts/extopts.h>
```

should be inserted into source files.

## Functions

### extopts_get

```c
int extopts_get(int *argc, char *argv[], struct extopt *opts);
```

Process command line arguments.

This is main extopts function which parses command line arguments
according to passed extopts description structures array.

It takes standard command line arguments starting from executable path
in argv[0].

After processing argv will be rearranged so that:

1. all non-option arguments will be moved to the beginning of argv
   starting from 0th argument;

2. 0th argument, path to application will be moved right after all
   non-option arguments followed by options and their arguments. It
   also will be stored to
   [extpath](https://github.com/githaff/extopts/wiki/API#extpath)
   variable.

3. Short form of application name (its basename) will be stored at
   'extname'. In case of module execution it will be changed to format
   <APPNAME>-<MODNAME>.

4. value by argc address will contain number of these non-option
   arguments.

Example of argv organization before extopts_get():

[[/res/args-before-extopts_get.png]]

and after:

[[/res/args-after-extopts_get.png]]

This example can be implemented using following extopts description:

```c
int opts_int;
bool opts_flag;
const char *opts_str;

struct extopt opts[] = {
	{
		.name_long = "int",
		.name_short = 'i',
		EXTOPT_ARG_INT("INT", &opts_int),
		.desc = "int option description",
	}, {
		.name_long = "flag",
		.name_short = 'f',
		EXTOPT_NO_ARG(&opts_flag),
		.desc = "boolean flag description",
	}, {
		.name_long = "string",
		EXTOPT_ARG_STR("STR", &opts_str),
		.desc = "string option description",
	},
	EXTOPTS_END
};
```

### extopts_usage

```c
void extopts_usage(struct extopt *opts);
```

Print extopts-based usage to stdout.

Output will be aligned according to option names, the result for
example above will look like:

```
  -i, --int INT       int option description
      --string STR    string option description
  -f, --flag          boolean flag description
```

### extopt_find

```c
struct extopt *extopt_find(char *opt_str, struct extopt *opts);
```

Find extopt structure by short or long option name.

This function can be used to tweak command line parsing by creating
own implementation of extopts_get() function while keeping other
extopts features like usage autogeneration working.

### extopt_is_end

```c
static char extopt_is_end(struct extopt opt);
```

Check if extopt structure is array terminator.

Useful for getting through all extopts in array since it can be not
always statically defined.

**Note:** it is mandatory that extopts descriptors array should always
be ending with EXTOPTS_END struct.

## Types

### extopt

```c
struct extopt {
	char *name_long;
	char name_short;
	char *desc;

	/* Option argument */
	int has_arg;
	char *arg_name;
	enum extopt_argtype arg_type;
	union {
		void *addr;
		const char **const_str;
		bool *flag;
		int (*setter)(struct extopt *opt, const char *arg);
	} arg;
};
```

### extopt_argtype

```c
enum extopt_argtype {
	/* Field 'arg' will be used as 'flag' pointing to flag for whether
	 * parameter was met in command line or not */
	EXTOPT_ARGTYPE_NO_ARG,
	/* Field 'arg' will be used as 'setter' handler which will be
	 * called for argument parsing */
	EXTOPT_ARGTYPE_SPECIAL,
	/* Field 'arg' will be used as 'addr' pointing to the variable of
	 * corresponding size where parsed parameter argument value will
	 * be stored */
	/* Signed integers */
	EXTOPT_ARGTYPE_INT,
	EXTOPT_ARGTYPE_LINT,
	EXTOPT_ARGTYPE_LLINT,
	/* Unsigned integers */
	EXTOPT_ARGTYPE_UINT,
	EXTOPT_ARGTYPE_ULINT,
	EXTOPT_ARGTYPE_ULLINT,
	/* Floating-point */
	EXTOPT_ARGTYPE_FLOAT,
	EXTOPT_ARGTYPE_DOUBLE,
	EXTOPT_ARGTYPE_LDOUBLE,
	/* Strings */
	EXTOPT_ARGTYPE_STR,     /* Field 'const_str' is used instead of 'addr' */
	EXTOPT_ARGTYPE_CHAR,
};
```

### extarg presence

```c
  enum {
      no_extarg,
      required_extarg,
  };
```


## Macros

### Extopt structure filling

#### Signed integer arguments

* EXTOPT_ARG_INT
* EXTOPT_ARG_LINT
* EXTOPT_ARG_LLINT

```c
  #define EXTOPT_ARG_INT(NAME, ADDR)
  #define EXTOPT_ARG_LINT(NAME, ADDR)
  #define EXTOPT_ARG_LLINT(NAME, ADDR)
```

#### Unsigned integer arguments

* EXTOPT_ARG_UINT
* EXTOPT_ARG_ULINT
* EXTOPT_ARG_ULLINT

```c
  #define EXTOPT_ARG_UINT(NAME, ADDR)
  #define EXTOPT_ARG_ULINT(NAME, ADDR)
  #define EXTOPT_ARG_ULLINT(NAME, ADDR)
```

#### Floating-point arguments

* EXTOPT_ARG_FLOAT
* EXTOPT_ARG_DOUBLE
* EXTOPT_ARG_LDOUBLE

```c
  #define EXTOPT_ARG_FLOAT(NAME, ADDR)
  #define EXTOPT_ARG_DOUBLE(NAME, ADDR)
  #define EXTOPT_ARG_LDOUBLE(NAME, ADDR)
```

#### String arguments

* EXTOPT_ARG_STR
* EXTOPT_ARG_CHAR

```c
  #define EXTOPT_ARG_STR(NAME, ADDR)
  #define EXTOPT_ARG_CHAR(NAME, ADDR)
```

#### No arguments

```c
  #define EXTOPT_NO_ARG(FLAG_ADDR)
```

#### Special argument parser

```c
  #define EXTOPT_ARG_SPECIAL(NAME, SETTER_FUNC)
```

### Pre-defined extopt structures

* EXTOPTS_HELP

```c
  #define EXTOPTS_HELP(FLAG_ADDR)
```
* EXTOPTS_VERSION

```c
  #define EXTOPTS_VERSION(FLAG_ADDR)
```
* EXTOPTS_END

## Global variables

### extname

```c
char *extname;
```
### extpath

```c
char *extpath;
```

# Extmods

Extmods API allows to create CLI utility based on commands system:
application firstly receives command name, then - arguments for
it. Nearest example is git: 'git' utility with commands 'commit',
'pull', 'push' etc.

Functions of 'extmods' group allow to easily implement such command
operation. Main utility can set its own policy of extracting command
name from command line arguments, parse arguments related to this
command and pass rest of arguments to main function of module, which
is basically usual:

```c
  int func(int argc, char *argv[])
```

To use extmods functionality insert

```c
  #include <extopts/extmods.h>
```

into source files.


## Functions

### extmod_find

```c
struct extmod *extmod_find(char *name);
```

### extmod_extract

```c
struct extmod *extmod_extract(int *argc, char *argv[]);
```

### extmod_exec

```c
int extmod_exec(int argc, char *argv[], struct extmod *module);
```

### extmod_print_desc

```c
void extmod_print_desc(struct extmod *module);
```

### extmod_print_opts

```c
void extmod_print_opts(struct extmod *module);
```

### extmod_has_name

```c
char extmod_has_name(struct extmod *module);
```

### extmod_has_desc

```c
char extmod_has_desc(struct extmod *module);
```

### extmod_has_opts

```c
char extmod_has_opts(struct extmod *module);
```

### extmods_usage_list

```c
void extmods_usage_list(void);
```

## Types

### extmod

```c
  struct extmod {
      char *name;
      int (*exec)(int argc, char *argv[]);
      struct extopt *opts;
      char *desc_short;
      char *desc;
  };
```


## Macros

### Extmod declaration

```c
  #define EXTMOD_DECL(NAME, EXEC, OPTS, DESC_SHORT, DESC)         \
      struct extmod *extmod_##NAME;                               \
      void extmod_constr_##NAME() __attribute__ ((constructor));  \
      void extmod_constr_##NAME()                                 \
      {                                                           \
          extmod_##NAME = &extmods[extmods_num++];                \
          extmod_##NAME->name = #NAME;                            \
          extmod_##NAME->exec = EXEC;                             \
          extmod_##NAME->opts = OPTS;                             \
          extmod_##NAME->desc_short = DESC_SHORT;                 \
          extmod_##NAME->desc = DESC;                             \
      }
```


## Global variables

* extmods
  `struct extmod extmods[];`
* extmods_num
  `int extmods_num;`
* extmod
  `struct extmod *extmod;`
* extmodname
  `char extmodname[];`
