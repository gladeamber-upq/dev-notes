# Go: context cancellation

## The rule

`context.Context` is the first parameter, and it is never stored in a struct.

```go
func Fetch(ctx context.Context, url string) ([]byte, error) {
    req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
    if err != nil {
        return nil, err
    }
    resp, err := http.DefaultClient.Do(req)
    if err != nil {
        return nil, err
    }
    defer resp.Body.Close()
    return io.ReadAll(resp.Body)
}
```

## Cancellation is cooperative

Nothing is killed. The goroutine has to check. Blocking calls that accept a
context do the check for you; everything else needs a `select`.

```go
select {
case <-ctx.Done():
    return ctx.Err()
case result := <-ch:
    return result, nil
}
```

## `context.WithTimeout` and leaks

```go
ctx, cancel := context.WithTimeout(parent, 2*time.Second)
defer cancel()   // always, even on the success path
```

Skipping `cancel` leaks the timer until the deadline fires. `go vet` catches the
obvious cases; it does not catch the ones where the context is passed to another
goroutine.

## Values, not options

Context values are for request-scoped data that crosses API boundaries
(trace IDs, auth subjects). Configuration belongs in a struct. If a function
takes six values out of the context, the signature is lying about its inputs.

## Detecting cancellation

```go
if errors.Is(err, context.Canceled) {
    // client went away, do not log as an error
}
if errors.Is(err, context.DeadlineExceeded) {
    // our own timeout
}
```

`context.Canceled` usually means the caller gave up. Logging it at error level
fills dashboards with noise.
