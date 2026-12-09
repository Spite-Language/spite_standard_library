# Foreign libraries

A `DynamicLibrary` calls the functions a library written in C exports: `load(path)` opens the file, and each
function is a declaration written into its `functions`. The library's own system calls are declared once, in
one singleton per system library in each system's folder (`windows/spite/windows/kernel32.spite` is
`Windows.Kernel32`, `linux/spite/linux/kernel.spite` is `Linux.Kernel`, raw system calls), and every class reaches the system through them.
The C classes (`CString`, `CBool`, `CInt`, `CSize`, `CPointer`, `CBuffer`) are in `common/`; `CLong` and the wide
ones (`CWideString`, `CWideBuffer`) are written by each system's folder, since their widths differ.

## Calling back into Spite

A `ForeignCallback` hands C a function of the program. It keeps the function, and so the object the
function belongs to, for as long as it lives, and answers `address`, the function pointer C calls, and
`context`, the number C passes back so the call finds its object:

```spite
var ticking = ForeignCallback(ticker.ticked, 'context_last')
library.keep_tick(ticking.address, ticking.context)
```

The compiler writes the function C calls, beside each `ForeignCallback(...)`, and fills `address` and
`context` there. When the `ForeignCallback` is dropped, `_let_go` empties its place, and a call C makes
after that stops the program, naming the function.
