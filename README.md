# Jamo packages

The list of libraries that `jamo get` knows by name. There's no server: `jamo` reads [packages.txt](packages.txt) straight from here.

```
jamo packages          shows the list
jamo packages game     finds the ones about games
jamo get tween         downloads one into packages/tween
```

## Adding your library

1. Put its `.jamo` files in a public GitHub project, with a `jamo-package.txt` listing them, one per line. The first is the one people `use`. A one-file project named like its file (`shapes.jamo` in `shapes`) can skip the list.
2. Check that `jamo get yourname/project` works.
3. Open a pull request here that adds one line to `packages.txt`:

```
name | yourname/project | what it does, in a few words
```

Names are letters, digits, `-`, `_` and `.`, and must not be taken yet. Read a package's code before you use it, like any code from the internet.
