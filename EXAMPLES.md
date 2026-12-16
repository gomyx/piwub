# piwub examples

Worked examples for piwub: each one shows a small input with a workdir abs problem and the exact report it produces.

## Example 1

```
$ piwub sample1.txt
piwub: instruction 1: warn (workdir abs)
```

Exit status: 1.

## Example 2

```
$ piwub sample2.txt
piwub: instruction 2: ok (workdir abs)
```

Exit status: 0.

## Example 3

```
$ piwub sample3.txt
piwub: instruction 3: fix (workdir abs)
```

Exit status: 1.

