# shx

A context-aware shell helper package for Go, compatible with [mage](https://magefile.org).

`shx` is a fork of [`github.com/magefile/mage/sh`](https://pkg.go.dev/github.com/magefile/mage/sh) that adds a `context.Context` parameter to every exported function that runs a command. The context is passed through to `exec.CommandContext`, giving callers control over timeouts, cancellation, and deadlines.

## Installation

```bash
go get github.com/magefile/shx
```

## Usage

```go
package main

import (
	"context"
	"log"
	"time"

	"github.com/magefile/shx"
)

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
	defer cancel()

	// Run a command (output goes to stdout when MAGEFILE_VERBOSE=1)
	if err := shx.Run(ctx, "go", "build", "./..."); err != nil {
		log.Fatal(err)
	}

	// Capture output
	out, err := shx.Output(ctx, "git", "rev-parse", "HEAD")
	if err != nil {
		log.Fatal(err)
	}
	log.Println("HEAD:", out)

	// Create reusable command aliases
	goTest := shx.RunCmd("go", "test")
	if err := goTest(ctx, "-v", "./..."); err != nil {
		log.Fatal(err)
	}
}
```

## API

All command-running functions from `mage/sh` are available with the same names. The only difference is that each accepts a `context.Context` as its first parameter:

| Function | Description |
|---|---|
| `Run(ctx, cmd, args...)` | Run a command |
| `RunV(ctx, cmd, args...)` | Run a command, always printing stdout |
| `RunWith(ctx, env, cmd, args...)` | Run with extra environment variables |
| `RunWithV(ctx, env, cmd, args...)` | RunWith, always printing stdout |
| `Output(ctx, cmd, args...)` | Run and capture stdout |
| `OutputWith(ctx, env, cmd, args...)` | Output with extra environment variables |
| `Exec(ctx, env, stdout, stderr, cmd, args...)` | Full control over I/O |
| `RunCmd(cmd, args...)` | Returns a reusable `func(ctx, args...) error` |
| `OutCmd(cmd, args...)` | Returns a reusable `func(ctx, args...) (string, error)` |

File helpers that don't execute commands are unchanged:

| Function | Description |
|---|---|
| `Copy(dst, src)` | Copy a file |
| `Rm(path)` | Remove a file or directory |
