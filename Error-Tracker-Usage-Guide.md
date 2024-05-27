Welcome to the **Error Tracker** usage guide. This guide will walk you through how to use the Error Tracker Module with examples.

## Table of Contents

1. [Overview](#overview)
2. [Initialisation](#initialisation)
3. [Basic Usage](#basic-usage)
4. [The Buffer Stack](#the-buffer-stack)
5. [Error Codes](#error-codes)
6. [Pitfalls](#pitfalls)

## Overview

The Error Tracker fulfills a very valuable function: it keeps track of errors during the runtime of your program.

The main mechanic of the Error Tracker is to append an error code to the end of a small buffer. This is what occurs when you invoke `PUT_ERROR`. As you do this, the number of error codes stored grows; that is, until either you clear it or the buffer overflows.

The Error Tracker can manage one or multiple buffers at one time. Making use of multiple buffers can help isolate errors to certain areas of your code, and becomes critical in situations where the flow of your code can be interrupted by a service routine.

## Initialisation

To initialise the Error Tracker module, call `ErrorTracker_Init` with a buffer of your choice. The buffer you select will be designated as the default buffer. That is, if no other buffer is made active, the default buffer will be the place where errors are kept. This will normally be defined in the global or file-level scope.

```c
#include "tuk/error_tracker.h"

static ErrorBuffer s_default_error_buffer;

int main()
{
	ErrorTracker_Init(&s_default_error_buffer);
}
```

## Basic Usage

### Saving Errors

To save an error to the current buffer, make a call to `PUT_ERROR` with the error code of your choice (See [Error Codes](#error-codes)). Optionally, you may include additional diagnostic information; but be wary, there are caveats to this as described in [Pitfalls](#pitfalls)!

```c
#include "tuk/error_tracker.h"

int main()
{
	ErrorTracker_Init(&s_default_error_buffer);

	// current buffer: [0x00, 0x00, 0x00, 0x00, 0x00, 0x00]
	
	PUT_ERROR(ERR_UNKNOWN_COMMAND);

	// current buffer: [0x15, 0x00, 0x00, 0x00, 0x00, 0x00]

	PUT_ERROR(ERR_UNKNOWN_COMMAND, 0x0A);

	// current buffer: [0x15, 0x15, 0x0A, 0x00, 0x00, 0x00]
}
```

### The Buffer Stack

As mentioned in [Overview](#overview), the Error Tracker can manage multiple buffers at once. Using multiple buffers will be necessary so as to not mangle your error data in cases where service routines can interrupt the flow of your program and create errors of their own.

Buffers are managed in a stack-based system. At the bottom is the default error buffer. Additional buffers can be pushed and popped off the stack, and only the top buffer is treated as the active buffer.

Use the `ErrorTracker_Push_Buffer` and `ErrorTracker_Pop_Buffer` functions to do this.

```c
ErrorTracker_Init(&s_default_error_buffer);

// current stack: [ default >

ErrorBuffer local_buffer;
ErrorTracker_Push_Buffer(&local_buffer);

// current stack: [ default, local >

PUT_ERROR(ERR_UNKNOWN_COMMAND); // gets placed into local_buffer

ErrorTracker_Pop_Buffer();

// current stack: [ default >
```

## Error Codes

The `error_tracker/errors/` folder contains the full list of error codes categorized by subsystem.

[See All Error Codes](https://github.com/UMSATS/tsat-utilities-kit/tree/main/Inc/tuk/error_tracker/errors)

## Pitfalls

(WIP)