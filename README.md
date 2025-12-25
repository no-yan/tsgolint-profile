## README

This repository hosts some data for profiling tsgolint performance.

See https://github.com/oxc-project/tsgolint/issues/295#issuecomment-3691690580

## Usage

### CPU Profile
```bash
go tool pprof -http :3000 cpu.pprof
```

### Heap Profile
```bash
go tool pprof -http :3000 heap.pprof
```

### Trace
```bash
go tool trace trace.out
```
