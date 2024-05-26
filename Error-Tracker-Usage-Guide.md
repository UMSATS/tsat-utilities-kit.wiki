Welcome to the **Error Tracker** usage guide. This guide will walk you through how to use the Error Tracker Module with examples.

## Table of Contents

1. [Overview](#overview)
2. [Initialisation](#initialisation)
3. [Basic Usage](#basic-usage)
4. [Pitfalls](#pitfalls)

## Overview

The Error Tracker fulfills a very valuable function: it keeps track of errors during the runtime of your program.

The main mechanic of the Error Tracker is to append an error code to the end of a small buffer. This is what occurs when you invoke `PUT_ERROR`. As you do this, the number of error codes stored grows; that is, until either you clear it or the buffer overflows.

The Error Tracker can maintain one or multiple buffers at one time. Making use of multiple buffers is critical in situations where the flow of your code can be interrupted by a service routine.

## Initialisation

To initialise the Error Tracker module, call `ErrorTracker_Init` with a buffer of your choice. The buffer you select will be designated as the default buffer. That is, if no other buffer is made active, the default buffer will be the place where errors are kept. This will normally be defined in the global or file-level scope.

```c
#include "tuk/error_tracker.h"

static ErrorBuffer s_default_error_buffer;

int main()
{
	ErrorTracker_Init(&s_default_error_buffer)
}
```

## Basic Usage

To save an error to the current buffer, make a call to `PUT_ERROR` with the error code of your choice. Optionally, you may include additional diagnostic information; but be wary, there are caveats to this as described in [Pitfalls](#pitfalls)!

## Pitfalls