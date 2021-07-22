The ```mt install``` command will install mt as a command you can run from the command line.

It does a ```pub global activate --source path .```

The ```mt uninstall``` command will uninstall mt as a command, undoing any ```mt install``` you've done.

These commands must be run in the top level directory of the https://github.com/moduslabs/dart-mt repository.


```
mt help install

 ========================
 == mt by Modus Create ==
 ========================

Install project as program

Usage: mt install [arguments]
-h, --help    Print this usage information.

Run "mt help" to see global options.

```

```
# mt help uninstall

 ========================
 == mt by Modus Create ==
 ========================

Uninstall project as program

Usage: mt uninstall [arguments]
-h, --help    Print this usage information.

Run "mt help" to see global options.
```