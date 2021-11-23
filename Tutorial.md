# Welcome to skbs !

The Readme page begins to be quite... loooong... So I decided to write this tutorial as a quick start to the most wonderful template / bootstrap tool. By the way, it also be used for code generation...

(This tutorial is written for linux / bash... adapt the shell commands for other systems)

First, create a sandbox directory :

```
mkdir sandbox
cd sandbox
```

If you just installed skbs, run:

```
skbs create-config
skbs install-defaults
```

To initialize the config and install the default provided templates.

## Your first template

Any file is actually a template...

For example do the following:

```
echo "Hello world, this is me life should be
Fun for everyone" > my_first_template.txt
```

Then you can "execute" (big word to mean "copy" in our example...) with : 

```
skbs gen my_first_template.txt result.txt --
```

The double dash at the end is optional... It's meant to separate skbs arguments from template arguments.

If you open `result.txt`, you will see it's content is the same as my_first_template.txt

## Install templates

*...But, there is cp to do that ?*

Yes. But with skbs, you can install/uninstall this template to have access to it everywhere.

type : 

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

You can recall any of these templates by prefixing them with `@`:

```
skbs gen @my_first_template.txt result2.txt
```

...And again another copy of this file.

If you change "./my_first_template.txt", it won't affect the installed version. To be able to edit the template and automatically reflect the change, you can use a symlink install (that will use instead a symbolic link):

```
skbs install my_first_template.txt --symlink
```

You can also change the name used once installed using the `-n` option (see `skbs install --help` for more informations).

## Dynamic templates

Copying is not that exciting. What we would like to do is being able to pass parameters to our templates, and then, change the content of the generated file after.

First, the Dyamic part.

The previous template we created (a simple file...) is what we call a "self-contained single file template".
Such files have three type of "block":

 - Raw blocks (outputed as is)
 - Code blocks
 - Code expression blocks (which are embeded in a raw block)

### Raw blocks
Raw blocks are everything that is not a python bock or expression.

### Code blocks
Code blocks are contiguous lines starting with a "statement line start" prefix (which is `##` by default). Code blocks are python code except that instead of the indent to delimit scope, we use a line containing a single `-`. Example

```echo "## a = 'world'
## b = 42
## if b == 42:
##   c = 5
## -
## else:
##   c = 6
## -" > my_first_code_template.txt
```
This template will create an empty file...

Note that code and raw block can be intermixed (and this where it starts to get interesting...)

Try this template:
```
echo "## for i in range(5):
Hello world, this me [...]
## -" > my_first_INtrEsTinG_code_template.txt

skbs gen my_first_INtrEsTinG_code_template.txt INtrEsTinG_result.txt

cat INtrEsTinG_result.txt
```

See ? "Hello world, this me [...]" is repeated 5 times.

Raw blocks actually behave like a python statment : each time it is reach, it is printed.
Here, the for loop five times, and each times encounter the raw block, thus it gets printed the same amount of times.

It works with all python constructs (`while`, `if`, `else`, `try..except` etc.).

### Code expression

Code blocks are nice to alter the flow, but what about putting dynamically computed value into the result ?

The result of a python expression can be injected into a raw block. To do so, you need to surround it with the "begin expression" prefix (`{{` by default) and the "end expression" suffix (`}}` by default). Everything that would be accessible at the expression position in a code block is in the expression.

Example:
```
echo "## for i in range(5):
{{i}}) Hello world, this me [...]
## -" > my_first_very_INtrEsTinG_code_template.txt

skbs gen my_first_very_INtrEsTinG_code_template.txt very_INtrEsTinG_result.txt

cat very_INtrEsTinG_result.txt
```

### Changing the syntax

*What if I want to write a latex template ? There are `{{` everywhere... and `##` mess up with the highlighting*

Yup, true story...

Good news: you can change the "statement line start", "begin expression" and "end expression" tokens.
Simply write a line like this at the top of your template file:

```
<statement line start> # <begin expression>__skbs_template__<end expression>
```

Example:
```
echo '%% # <<__skbs_template__>>
%% for i in range(5):
<<i>>) Some complex math : $ \frac{{(5-3)}^{2+3}}{\pi} $
%% -' > latex_powa.txt

skbs gen latex_powa.txt latex_result.txt

cat latex_result.txt
```

...It is a good practice to always provide this header, even if using the default syntax, because you know at first sight it's a template.

Fun fact : This header line was made such that it's a comment once compiled, thus not affecting the result

## Using command line arguments

As discussed earlier, template themselves can accept arguments. They are in the built-in `args` global variable.

For example, to accept key=value pairs, you can do the following:

```
echo '## # {{__skbs_template__}}
## d = { k.strip(): v.strip() for a in args for k, v in (a.split('"'"'='"'"'),) }
Your name is {{d.get("name", "I don'"'"'t know")}}
You are {{d.get("age", "(I don'"'"'t know)")}}
' > you.txt

skbs gen you.txt me.txt -- age=23

cat me.txt
```

...But a more versatile solution is to use click: https://click.palletsprojects.com/en/8.0.x/

Skbs has first-class support with this library. The default skbs template even provide a `-c` option to add the click boiler plate.
It is always a good practice to use the default templates to create new ones:

```
skbs gen @skbs.sft my_cool_template.txt -- --click
```

This will create the following file : 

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

Lets explain it line by line:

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
## @click.command(help=__doc__)
## def main(**kwargs):
##   _p.update(kwargs)
## -
```

This is the click main command (it could be a group by the way). By default, it injects all options and argument into `_p`.
See click's documentation https://click.palletsprojects.com/en/8.0.x/#documentation for more details on how to write a CLI.

```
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

This is some click boiler plate to retrieve the documentation. `ask_help` is True if the user invoked the template with `@help` as destination, or passed a `--help` argument to the template.

Raising `EndOfPlugin` is the way to stop and say "we are done". If the user want the help, it's better to not output anything, and just stop here. Note that event if there are raw blocks before, no file will be written (it's buffered, and raising this exception won't write the buffer).

Then `invokeCmd(main, args)` invoke the `main` commands with the built-in `args` containing the template user-provided arguments. This function cares about all the details to invoke click redirecting `click.echo` and not quitting. This also let you a chance to alter the arguments before passing them to click.

To display the help, a `__doc__` or alternatively (but deprecated) `help` global variable must be defined containing what will be sent to stderr.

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
 │  
 └─ plugin.py
```

To understand better, let's generate the bootstrap for this kind of template

```
skbs gen @skbs my_first_dir_template -- --click
```