# Iterators and generators

## The distinction that matters

An **iterable** has `__iter__`. An **iterator** has `__next__` and returns itself
from `__iter__`. A generator is a function that returns an iterator.

```python
class Countdown:
    def __init__(self, n):
        self.n = n

    def __iter__(self):
        return self

    def __next__(self):
        if self.n <= 0:
            raise StopIteration
        self.n -= 1
        return self.n + 1
```

The same thing as a generator:

```python
def countdown(n):
    while n > 0:
        yield n
        n -= 1
```

## Generators are single-use

```python
g = (x * 2 for x in range(3))
list(g)   # [0, 2, 4]
list(g)   # []
```

If a function takes an iterable and needs two passes, take a `Sequence` or call
`itertools.tee`. `tee` buffers, so it is not free.

## `yield from` delegates

```python
def chain(*iterables):
    for it in iterables:
        yield from it
```

`yield from` also forwards `send()` and `throw()` into the sub-generator, which
is what makes generator-based coroutines work.

## Common trap: closing files

```python
def read_lines(path):
    with open(path) as fh:
        yield from fh        # file closes when the generator is exhausted...
```

If the consumer breaks out early and drops the generator, the `with` block only
runs when the generator is garbage collected. Call `.close()` explicitly, or use
`contextlib.closing`.

## `itertools` worth remembering

| Function | Use |
| --- | --- |
| `islice` | take a slice of any iterable without materialising it |
| `chain.from_iterable` | flatten one level |
| `groupby` | group *consecutive* items, sort first |
| `accumulate` | running totals |
| `pairwise` | consecutive pairs, added in 3.10 |
