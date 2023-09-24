#### Game hangs and sfse won't launch with newly built plugin. Nothing happens. Starfield.exe is unresponsive in the background.

When building with `Debug` configuration, there's a line to sleep the plugin indefinitely waiting for a debugger to attach.
```cpp
#ifndef NDEBUG
	while (!IsDebuggerPresent()) {
		Sleep(100);
	}
#endif
```

If author does not plan on debugging/stepping the plugin, remove this entire block or build in `Release` configuration.

#### How to add new source files? How to make them show up in the solution?

Source files placed in `Plugin/src` directory will be linked to the project when you make/regenerate the msvc solution. Supported file extensions are `'.asm', '.c', '.cc', '.cpp', '.cxx', '.h', '.hpp', '.hxx', 'inc', '.inl', '.ixx'`.
