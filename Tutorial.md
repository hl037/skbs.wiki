# Welcome to skbs !

This tutorial walks you through skbs step by step, from copying a plain file to generating a full directory tree with dynamic names and content — no prior knowledge of skbs required, just basic Python. Each section builds on the previous one and takes a couple of minutes; feel free to stop whenever you have what you need.

(This tutorial is written for linux / bash... Adapt the shell commands for other systems)

## Contents

  * [Your first template](#your-first-template)
  * [Install templates](#install-templates)
    * [Installing from a git repository](#installing-from-a-git-repository)
  * [Dynamic templates](#dynamic-templates)
    * [Raw blocks](#raw-blocks)
    * [Code blocks](#code-blocks)
    * [Code expression](#code-expression)
    * [Changing the syntax](#changing-the-syntax)
  * [Using command line arguments](#using-command-line-arguments)
  * [Directory based template](#directory-based-template)
    * [Dynamic file name](#dynamic-file-name)
    * [Dynamic directory name](#dynamic-directory-name)
    * [Prevent overwriting](#prevent-overwriting)
    * [Prevent a file (or a directory) from being written](#prevent-a-file-or-a-directory-from-being-written)
  * [Placeholders and Sections](#placeholders-and-sections)
    * [Sections](#sections)
    * [Placeholders](#placeholders)
  * [Composing templates: skbs.gen()](#composing-templates-skbsgen)

First, create a sandbox directory :

```
mkdir sandbox
cd sandbox
```

If you just installed skbs, run the following to initialize the config and install the default provided templates :

```
skbs create-config
skbs install-defaults
```

## Your first template

Any file is actually a template...

For example run the following:

```
cat > my_first_template.txt << 'EOF'
Hello world, this is me life should be
Fun for everyone
EOF
```

Then you can generate the output with:

```
skbs gen my_first_template.txt result.txt --
```

`skbs gen` always means "generate the output from this template". Right now our template has no logic in it, so generating just... copies it. That will change very soon.

The double dash at the end is optional for now — it's meant to separate skbs arguments from template arguments, and will matter once our templates actually take arguments.

If you open `result.txt`, you will see it's content is the same as `my_first_template.txt`

## Install templates

*...But, there is `cp` to do that ?*

Yes. But with skbs, you can install/uninstall this template to have access to it everywhere.

Type : 

```
skbs install my_first_template.txt
```

To list the installed templates, run the following : 

```
skbs list
```

You should have the following output:

```

User-installed templates :
  my_first_template.txt

Default templates :
  skbs
  skbs.sft
```

You can recall any of these templates by prefixing them with `@`, no matter of the current working directory:

```
skbs gen @my_first_template.txt result2.txt
```

...And again another copy of this file.

If you change `./my_first_template.txt`, it won't affect the installed version. To be able to edit the template and automatically reflect the change, you can use instead a symlink install (that will use instead a symbolic link):

```
skbs install my_first_template.txt --symlink
```

You can also change the name used once installed using the `-n` option (see `skbs install --help` for more details).

Installing as a symlink is the recommended way, especially if your template is in a version-controlled repository (git or other).

### Installing from a git repository

If `src` looks like a git URL (`https://...`, `git@host:...`, anything ending in `.git`...) instead of a local path, `skbs install` clones it instead of copying it — no need to `git clone` it yourself first:

```
skbs install https://github.com/some-user/some-template.git
```

Unless you pass `-n`, the installed name mirrors where it came from (`domain-name.com/path...`) — here, `github.com/some-user/some-template` — so templates from different hosts or authors don't collide. This needs `git` on your `PATH`; skbs tells you clearly if it isn't.

## Dynamic templates

Copying is not that exciting. What we would like to do is being able to pass parameters to our templates, and then, change the content of the generated file depending on the context, or user provided arguments.

But first, the Dynamic part.

The previous template we created (a simple file...) is what we call a "self-contained single file template".
Such files have three types of "block":

 - Raw blocks (output as is)
 - Code blocks
 - Code expression blocks (which are embedded in a raw block)

### Raw blocks
Raw blocks are everything that is not a python block or expression. They are output as they are.

### Code blocks
A Code block is a set of contiguous lines starting with a "statement line start" prefix (which is `##` by default). Code blocks are python code except that instead of the indent to delimit scope, we use a line containing a single `-`.
In detail, a line endings with `:`, increment the indent level for the following ones, A line containing a single `-` decrements it.

Example:

```
cat > my_first_code_template.txt << 'EOF'
## a = 'world'
## b = 42
## if b == 42:
##   c = 5
## -
## else:
##   c = 6
## -
EOF
```
...But this template will actually create an empty file...

Codes and raw blocks can be intermixed (and this is where it starts to get interesting...)

Try this template:
```
cat > my_first_INtrEsTinG_code_template.txt << 'EOF'
## for i in range(5):
Hello world, this me [...]
## -
EOF

skbs gen my_first_INtrEsTinG_code_template.txt INtrEsTinG_result.txt

cat INtrEsTinG_result.txt
```

See ? "Hello world, this me [...]" is repeated 5 times.

Raw blocks actually behave like a python statement : each time it is reached, it is printed.
Here, the `for` loops five times, and each time encounter the raw block, thus it gets printed the same amount of times.

It works with all python constructs (`while`, `if`, `else`, `try..except` etc.).

### Code expression

Code blocks are nice to alter the flow, but what about putting dynamically computed value into the result ?

The result of a python expression can be injected into a raw block. To do so, you need to surround it with the "begin expression" prefix (`{{` by default) and the "end expression" suffix (`}}` by default). Everything that would be accessible at the expression position in a code block is in the expression.

Example:
```
cat > my_first_very_INtrEsTinG_code_template.txt << 'EOF'
## for i in range(5):
{{i}}) Hello world, this me [...]
## -
EOF

skbs gen my_first_very_INtrEsTinG_code_template.txt very_INtrEsTinG_result.txt

cat very_INtrEsTinG_result.txt
```

(Internally, the raw block is indeed compiled as a statement, and uses `.format()` to inject the values)

### Changing the syntax

*What if I want to write a latex template ? There are `{{` everywhere... And `##` messes up with the highlighting*

Yup, true story...

Good news: you can change the "statement line start", "begin expression" and "end expression" tokens.
Simply write a "Syntax header line" ("synheader line") like this at the top of your template file:

```
<statement line start> # <begin expression>__skbs_template__<end expression>
```

Example:
```
cat > latex_powa.txt << 'EOF'
%% # <<__skbs_template__>>
%% for i in range(5):
<<i>>) Some complex math : $ \frac{{(5-3)}^{2+3}}{\pi} $
%% -
EOF

skbs gen latex_powa.txt latex_result.txt

cat latex_result.txt
```

...It is a good practice to always provide this header, even if using the default syntax, because you know at first sight it's a template. Also, it permits to skbs to know if a file is a template or a raw file.

Fun fact : This header line was designed such that it's a comment once compiled, thus not affecting the result

## Using command line arguments

As discussed earlier, template themselves can accept arguments. They are stored in the built-in `args` global variable.

For example, to accept key=value pairs, you can do the following:

```
cat > you.txt << 'EOF'
## # {{__skbs_template__}}
## d = { k.strip(): v.strip() for a in args for k, v in (a.split('='),) }
Your name is {{d.get("name", "I don't know")}}
You are {{d.get("age", "(I don't know)")}}
EOF

skbs gen you.txt me.txt -- age=23

cat me.txt
```

...But a more versatile solution is to use a real CLI parser. Skbs's own CLI is built on [cyclopts](https://cyclopts.readthedocs.io/), and it's always available (no extra dependency to install). The default skbs template even provides a `--cyclopts` option to add the cyclopts boilerplate.
It is always a good practice to use the default templates to create new ones:

```
skbs gen @skbs.sft my_cool_template.txt -- --cyclopts
```

This will create the following file : 

```
## # {{__skbs_template__}}
## __doc__ = """
## Template my_cool_template.txt
## """
## _p = C()
##
## app = cyclopts.App(help=__doc__)
## @app.default
## def main(**kwargs):
##   _p.update(kwargs)
## -
##
## import io, contextlib
## _buf = io.StringIO()
## with contextlib.redirect_stdout(_buf):
##   app.help_print([])
## -
## __doc__ = _buf.getvalue()
##
## if ask_help :
##  raise EndOfPlugin()
## -
##
## invokeCmdCyclopts(app, args)
```

The next block is boilerplate you'll rarely type by hand — the default template generates it for you (`skbs gen @skbs.sft ... -- --cyclopts`). Skim it once to get the gist, you can always come back here later once you actually need to tweak it.

Let's explain it line by line:

```
## # {{__skbs_template__}}
```
... Declare the tempiny syntax (the default one). This can be changed with the `--syn <statement line start> <begin expression> <end expression` template option.

```
## _p = C()
```

`C()` creates a dict-like that maps attributes to its items (accessible with `[]`).
`_p` Is the built-in name "plugin variables". Here, since it's a single file template, it's not defined, thus we match the name here. (Note: single file templates were added afterward in the development process. Later in this tutorial, we will talk about directory-based template, and this will make sense)

```
## app = cyclopts.App(help=__doc__)
## @app.default
## def main(**kwargs):
##   _p.update(kwargs)
## -
```

This defines the CLI's default command (cyclopts also supports subcommands, see its own docs for that). By default, it injects all parsed options and arguments into `_p`.
See cyclopts's documentation https://cyclopts.readthedocs.io/ for more details on how to write a CLI (typed parameters, positional arguments, repeated options...).

```
## import io, contextlib
## _buf = io.StringIO()
## with contextlib.redirect_stdout(_buf):
##   app.help_print([])
## -
## __doc__ = _buf.getvalue()
##
## if ask_help :
##  raise EndOfPlugin()
## -
##
## invokeCmdCyclopts(app, args)
```

`app.help_print([])` prints cyclopts's own help text, which `redirect_stdout` captures into `__doc__` — no need for anything like a separate `Context` dance. `ask_help` is True if the user invoked the template with `@help` as destination, or passed a `--help` argument to the template.

Raising `EndOfPlugin` is the way to stop and say "we are done". If the user want the help, it's better to not output anything, and just stop here. Note that even if there are raw blocks before, no file will be written (it's buffered, and raising this exception won't write the buffer).

Then `invokeCmdCyclopts(app, args)` invokes `app` with the built-in `args` containing the template user-provided arguments. This function cares about all the details of running a cyclopts app without it calling `sys.exit()` on you, redirecting its output, and turning anything it prints into a `PluginError` if something goes wrong.

To display the help, a `__doc__` or alternatively (but deprecated) `help` global variable must be defined containing what will be sent to stderr.

Prefer [Click](https://click.palletsprojects.com/en/8.0.x/)? It's an optional dependency — install it with `pip install skbs[click]` first — then pass `--click` instead of `--cyclopts` when bootstrapping the template:

```
skbs gen @skbs.sft my_cool_template.txt -- --click
```

This generates the click equivalent:

```
## # {{__skbs_template__}}
## __doc__ = """
## Template my_cool_template.txt
## """
## _p = C()
## 
## @click.command(help=__doc__)
## def main(**kwargs):
##   _p.update(kwargs)
## -
## 
## with click.Context(main) as ctx:
##   __doc__ = main.get_help(ctx)
## -
## 
## if ask_help :
##  raise EndOfPlugin()
## -
## 
## invokeCmd(main, args)
```

`@click.command(...)`/`main`/`invokeCmd(main, args)` play the same role as `cyclopts.App`/`main`/`invokeCmdCyclopts(app, args)` above — `invokeCmd` takes care of the click-specific details (redirecting `click.echo`, not exiting the process) the same way `invokeCmdCyclopts` does for cyclopts. If a template tries to use `click` without it installed, it fails with a clear message telling you how to install it, instead of a raw import error.

## Directory based template

It's nice to have all these tool to create wonderful templates... But it's still only one file...

What about a template that could spawn a full file tree ?

To create such a template, you need 3 things: 

 - A directory named as the template
 - Inside it, a directory named "root", that will serve to contain what the template will spawn
 - ...And a "plugin.py" file, that acts as an entry point for configuration, and interpreting the command line arguments

Like this:

```
my_template/
 ├─ root
 │   └─ ... (content of the template)
 └─ plugin.py
```

To understand better, let's generate the bootstrap for this kind of template

```
skbs gen @skbs my_first_dir_template -- --cyclopts
```

Here is the content of plugin.py :

```
__doc__ = """
Template my_first_dir_template
"""

try:
  inside_skbs_plugin
except:
  from skbs.pluginutils import IsNotAModuleOrScriptError
  raise IsNotAModuleOrScriptError()

plugin = C()

app = cyclopts.App(help=__doc__)
@app.default
def main(**kwargs):
  plugin.update(kwargs)

import io, contextlib
_buf = io.StringIO()
with contextlib.redirect_stdout(_buf):
  app.help_print([])
__doc__ = _buf.getvalue()

if ask_help :
  raise EndOfPlugin()

invokeCmdCyclopts(app, args)
```

(Prefer Click? Same trade-off as before: pass `--click` instead, see the previous section.)

If you recall, it's almost exactly the same as the single file template header. The only difference is that it is raw python (no need for code blocks etc. since this file is only an entry point).

The `plugin` variable will be available in all template files as a global variable. Note that it is also aliased to the shorter `_p` to avoid typing too much...


The root directory represents the destination you specify when you invoke the template. Note that no file in the destination will be removed, they can only be overwritten by a file generated from the template.

Try this : 

```
cd my_first_dir_template/root
echo "A very useful file" > dont_delete_me.txt
cd ../..
skbs gen my_first_dir_template my_first_output
```

Notice this time, my\_first\_output is a directory, and the file we created inside root is copied into it.

Files inside root can also be template, just add the template syntax header line !

For example, let's build a cpp class template :

First, create the file tree :

```
cpp/class
 ├─ root
 │   ├─ class.h
 │   └─ class.cpp
 └─ plugin.py
```

```
skbs gen @skbs cpp/class -- --cyclopts
touch cpp/class/root/class.h
touch cpp/class/root/class.cpp
```

Now, first, let's accept a class name as template argument, an optional author option, and also optional base classes.
This is the new plugin.py :

```
__doc__ = """
Template cpp/class.
Creates a cpp class with NAME.h and NAME.cpp
"""

try:
  inside_skbs_plugin
except:
  from skbs.pluginutils import IsNotAModuleOrScriptError
  raise IsNotAModuleOrScriptError()

from typing import Annotated

plugin = C()

app = cyclopts.App(help=__doc__)
@app.default
def main(
  name: str, # The name argument
  author: Annotated[str | None, cyclopts.Parameter(name=['--author', '-a'])] = None, # If no author is passed, None is the default value
  base: Annotated[list[tuple[str, str]], cyclopts.Parameter(name=['--base', '-b'])] = (), # Repeatable: pass -b multiple times for multiple inheritance
):
  plugin.update(dict(name=name, author=author, base=base))

import io, contextlib
_buf = io.StringIO()
with contextlib.redirect_stdout(_buf):
  app.help_print([])
__doc__ = _buf.getvalue()

if ask_help :
  raise EndOfPlugin()

invokeCmdCyclopts(app, args)
```

(With Click, this would be the same `--author`/`--base`/`name` shape, just spelled with `@click.option(...)`/`@click.argument(...)` decorators instead of typed parameters — see the previous section for the trade-off.)

Then, class.h and class.cpp.

Uh oh, the files are named "class.cpp", but we can be almost sure the user won't name their class "Class" (moreover, it's quite close to the "class" keyword...)

But no worry, skbs support dynamic filename...

### Dynamic file name

Let's continue the `cpp/class` template we started in the previous section.

It's simpler than it sounds: you can dynamically change a template file's name.

In a template file, you can declare a `new_path` variable, that is either a `str` or a `pathlib.Path`. The file will be put at this place, relative to the template root directory (the destination the user supply when invoking the template.)

Another variable is available : `dest` holds the original output path (relative to root).

The recommended way to change the name of the current file in the output is to do as follows :

```
new_path = dest.with_name('new_name')
```

This way works across subdirectories.

Here's a real application with our cpp/class template :

class.h:
```
//# # {{__skbs_template__}}
//# hguard = _p.name.upper() + '_H' 
//# new_path = dest.with_name(_p.name.lower() + '.h')
//# name = _p.name
//# if _p.author is not None:
/*
 * Author : {{_p.author}}
 */
//# -
#ifndef {{hguard}}
#define {{hguard}}

//# if len(_p.base) :
class {{name}} : {{', '.join( (scope + ' ' + base) for scope, base in _p.base )}}{
//# -
//# else :
class {{name}}{
//# -
public:
  {{name}}();
  ~{{name}}();
  
};

#endif // {{hguard}}
```

class.cpp:
```
//# # {{__skbs_template__}}
//# from skbs.pluginutils import looptools
//# hguard = _p.name.upper() + '_H' 
//# new_path = dest.with_name(_p.name.lower() + '.cpp')
//# name = _p.name
//# if _p.author is not None:
/*
 * Author : {{_p.author}}
 */
//# -
#include "{{name.lower()+".h"}}"

//# if len(_p.base) :
{{name}}::{{name}}() :
//#   for is_last, (scope, base) in looptools.check_last(_p.base):
  {{base}}(){{'{' if is_last else ','}}
//#   -
//# -
//# else:
{{name}}::{{name}}(){
//# -

}

{{name}}::~{{name}}(){

}

```

Let's put it to use:

```
skbs gen cpp/class my_class -- --author "Léo" -b public Base1 -b private Base2 MyClass
```

This generates `my_class/myclass.h` and `my_class/myclass.cpp` (note the lowercase filename, thanks to `new_path`):

```cpp
// myclass.h
/*
 * Author : Léo
 */
#ifndef MYCLASS_H
#define MYCLASS_H

class MyClass : public Base1, private Base2{
public:
  MyClass();
  ~MyClass();
  
};

#endif // MYCLASS_H
```

```cpp
// myclass.cpp
/*
 * Author : Léo
 */
#include "myclass.h"

MyClass::MyClass() :
  Base1(),
  Base2(){

}

MyClass::~MyClass(){

}
```

The class name, the author comment, the header guard, and the base class list all came from a single command line — try it again without `--author` or with a single base class to see it adapt.

### Dynamic directory name

And what about a directory ?

You can have a file named `_template.` inside a directory. It's a python file, and anything possible in a regular template file, you can do in it too — it just affects the whole directory (and its content) instead of a single file.

For example, you can set `new_path` in it, and the whole directory will be put at `new_path`.

### Prevent overwriting

What if the destination of the template contains a file that you want to keep, but would be overwritten by the template ?

A template can flag files and directory as "optional". There are two ways.

 - Declare and set the `is_opt` to `True`. Note that this way is not possible for raw files (without the syntax header line, copied as they are)
 - Add a `_opt.` prefix to the file name, works everywhere.

The `is_opt` is the preferred way, because you can make it dynamic. For example, you can add a flag in the command-line to ask the user if (s)he want to overwrite.

### Prevent a file (or a directory) from being written

Sometimes, you could want to provide some optional features to your template, and output a file or not depending on an option. Another use case is if the same filesystem node could be either a file or a directory depending on the context.

To prevent a file / directory to be output, you can use the `exclude()` function. Calling it will stop evaluating the current file and will tell to skbs to skip it / exclude it from the output.

For the second use case, a common solution is to name the file differently. If the file should be output, the directory's `_template.` should call exclude, and the file assign `new_path` to the directory's name. In the opposite case, the file should call `exclude()`.

Look at the `skbs` template source for a good example.

## Placeholders and Sections

You already had quite an overview of skbs !

Ready to unleash the full power ?

Let's attack sections and placeholder, what truly makes skbs superior to other template/bootstrap software : The ability to do partial overwriting !


Placeholders (and sections) are some kind of "marker" that you can put into your template (don't worry, it's just python functions you call, no new syntax), to deal with existing file.

### Sections

To better understand how they work, you should first imagine the template file is run a first time and output to what we will call a "virtual output", and that without the section stuff, this virtual output would overwrite what we will call the "original file".


Depending on what you want to achieve, there are 2 modes of operation : use the original file, but replace the content of the section by the ones from the virtual output, or use the virtual output and replace the section content by the ones from the original file.

Here is an example to illustrate it :


```
Original file  │ Virtual output      │ Result in           │ Result in
               │ (suppose a template │ keep_only_sections= │ keep_only_sections=
               │ file that has been  │ False               │ True
               │ processed)          │ mode (default)      │ mode
───────────────┼─────────────────────┼─────────────────────┼─────────────────────
foo            │ oof                 │ foo                 │ oof
BEGIN SECTION  │ BEGIN SECTION       │ BEGIN SECTION       │ BEGIN SECTION
AAA            │ BBB                 │ BBB                 │ AAA
END SECTION    │ END SECTION         │ END SECTION         │ END SECTION
bar            │ arb                 │ bar                 │ arb
               │                     │                     │                                                                                                                                        
```

Of course, the beginning of a section is not necessarily "BEGIN SECTION" ! This is only an example, but in this example,
it is indeed the string that we want to match.

To define a section, there are two python functions : `beginSection()` and `endSection()`

The template that would produce the previous result would look like this one :

```
## # {{__skbs_template__}}
## __doc__ = """
## Template example_sections
## """
##
## if ask_help :
##  raise EndOfPlugin()
## -
## keep_only_sections = len(args) == 1 and args[0] == 'yes'
##
oof
## beginSection()
BEGIN SECTION
BBB
END SECTION
## endSection()
arb
```

By default, `beginSection()` matches its next line, and `endSection()` its previous line.

The number and the location of line to match is set with the `m` and `n` argument to `beginSection`, `endSection` and also `placeholder` that we will see just after.
`m` is the first line to match relative to what we want to define, and `n` is the "past-the-end" line.

For example to match 2 lines before and one after, set `m = -2` and `n = 1`.

Internally, the algorithm knows where are the section from the virtual output thanks to the `beginSection()`/`endSection()` calls.
Then, for each line from the original file, it checks for the first section which beginning matches the line. Then it steps lines in the file until the end of the section matches. Once the beginning and the end of the section matched, the section is popped to avoid matching again. If the end of file is reached without finding the end of the section, it tries the next one.
Once the end of file is reached, the replacements are made according to the rules above.

This way, sections can be dynamically created, and matched in an intuitive way, even across for loops... The only limitation as of v2.1 is that sections cannot be nested (They will in some future versions).

`beginSection` and `endSection` also accept a `cb` callback parameter. It should be a function `cb(lines:list[str], i:int) -> bool` where `lines` is a `list` of all the lines in the original file, and i the index of the current line.
This callback should return `True` if `lines[i]` is the first line in section (when passed to `beginSection`) or the line just after the last line of the section (for `endSection`).

`beginSection` also accepts an `overwrite` parameter. When set to `True`, the content from the original file's section will always be used, and when `False`, the content from virtual output will. If left unset or None, it behaves like the previous example.

It can also be to a callable object with this signature : `overwrite(original: list[str], virtual: list[str], ctx: Callable[[], 'Context']) -> list[str]`. Where `original` and `virtual` are the content of the matched sections, and `ctx` is a callable to obtain the context. It returns an object with the following attributes (read-only):

 - `o` : Original file :
    - `o.lines` : original file lines
    - `o.sec_b` : begin of section
    - `o.sec_e` : end of section
 - `v` Virtual output :
    - `o.lines` : original file lines
    - `o.sec_b` : begin of section
    - `o.sec_e` : end of section
 - `keep_only_sections`


Now, what happens when a section is not matched in the original file ?

### Placeholders

Here comes the placeholder.

A placeholder behave like `beginSection` (without the `overwrite` parameter), and take a `name` parameter to identify it.

It is then possible to supply a `placeholder` argument to `beginSection` with the placeholder name as value. If the section is not matched in the original file, but the placeholder referenced is, then the section is put just after the placeholder.

Note : since the section definitions are in the template, it is not possible to have a section in the original file not matched in the virtual input. Either a section matched in the original file either not. Thus, the placeholders are meaningless if `keep_only_section` is `True`.
Though, in such case, no error will be raised so that no additional logic is required to toggle `keep_only_sections`.

## Composing templates: skbs.gen()

Templates aren't limited to generating their own files — they can call other templates too, which is handy to build a bigger template out of smaller reusable ones. `skbs` is injected in `plugin.py` and in per-file templates, and exposes a single function: `gen(template_name, dest='@', *args, out_f=None, result=None)`.

Let's create and install a small reusable template first :

```
cat > greeting.txt << 'EOF'
## # {{__skbs_template__}}
## name = args[0] if args else 'World'
Hello, {{name}}!
EOF
skbs install greeting.txt
```

From `plugin.py`, `dest` is resolved relative to the destination the user asked for, so a `dest` like `'hello.txt'` lands right there :

```
mkdir -p composed/root
cat > composed/plugin.py << 'EOF'
plugin = C()
skbs.gen('@greeting.txt', 'hello.txt', 'Alice')
EOF
skbs gen composed out --
cat out/hello.txt
```

```
Hello, Alice!
```

The default `dest='@'` means "don't write a separate file — inject the output right here". Used from inside a per-file template, it writes straight into that file's own output, right where the call happens :

```
cat > wrapper.txt << 'EOF'
## # {{__skbs_template__}}
## skbs.gen('@greeting.txt', '@', 'Bob')
EOF
skbs gen wrapper.txt out2.txt --
cat out2.txt
```

```
Hello, Bob!
```

(`dest='@'` outside of a running template - e.g. calling `skbs.gen()` from a plain Python script via `import skbs` - requires an explicit `out_f` instead, since there's no calling template's output to fall back to.)

A few more things worth knowing :

  * `dest` can't escape the current template's own output directory - trying raises a clear `PluginError` instead of writing somewhere unexpected.
  * `*args` are passed to the called template exactly like the `ARGS` you'd put after `--` on the command line (`'Alice'` above ends up as `args[0]` in `greeting.txt`).
  * `result`, if you pass a dict-like object (a plain `dict`, or `C()`), gets filled with the called template's final variables - but only for single-file templates, and only *after* generation (there's no way to pass variables *into* the called template this way). Useful when you need something the called template computed, not just its generated output.

See the API_Reference for the exact semantics.




