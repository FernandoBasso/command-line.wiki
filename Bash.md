# Bash

## Reading and Understanding Manual Pages

    man man
    help help
    man --help
    man info
    info info

    info <command>
    man <command>
    <command> --help
    type <command>
    file <file>
    which <command.
    whereis <command>

    man -k <something>


## Intro – First things first

Always read man pages, help pages, and info pages.

TIP: If you are new to *nix, don't expect to understand very much of the manuals when reading and trying stuff in the very first few attempts. It will really depend a lot on your background.

    man man
    man --help

Bash has built in commands, like help, pwd, type and cd.

    type cd
    # → cd is a shell builtin

And to see the help for a built in, you can either do `man bash` and search for that command or do.

    help <some built in command>
    help help
    help type
    help cd

## info

First:

    man info
    info --help
    info info

Generally, `info` pages are more user friendly and tutorial-like than man pages. To read info pages, do

    info <program or command>

like

    info ed
    info sed
    info bash

You can also open info directly into a section of an info document (if you know the name of the section, something like:

    info sed 'execution cycle'

From GNU Emacs, you can read the info pages with

    C-h i m <command>

For example:

    C-h i m sed


Info has a lot of nomenclature, concepts and commands. info info explains about commands to find stuff inside info, navigate documents, etc. It is a somewhat complex system. Yet, a powerful one.

