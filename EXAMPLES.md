# manes examples

Worked examples for manes: each one shows a small input with a mtu count problem and the exact report it produces.

## Example 1

```
$ manes sample1.txt
manes: record 1: ok (mtu count)
```

Exit status: 0.

## Example 2

```
$ manes sample2.txt
manes: record 2: warn (mtu count)
```

Exit status: 1.

## Example 3

```
$ manes sample3.txt
manes: record 3: fix (mtu count)
```

Exit status: 1.

