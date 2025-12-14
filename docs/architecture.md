## What this system is?
This project simulates how JavaScript executes code internally, focusing on the event loop, task queues, and async scheduling. It is designed to make invisible runtime decisions visible and explainable.

## What this system is not?
This project is NOT a JavaScript interpreter. It does not execute real JavaScript code, does not use eval, and does not aim to be spec-complete.

## Core Components
1. Call Stack - Tracks synchronous execution contexts.
2. Web APIs - Simulates async environments like timers.
3. Microtask Queue - Holds Promise-based callbacks. Drained fully before macrotasks.
4. Macrotask Queue - Holds timers and scheduled callbacks.
5. Event Loop - Decides what runs next based on runtime state.

## Scheduler Layer
The scheduler represents real-world async systems built on top of the JavaScript runtime. It does not bypass the event loop. All task execution flows through the simulated runtime.

## Design Constraints
- No real JavaScript execution
- No DOM APIs
- No external libraries
- All behavior must be explainable step-by-step
- Visual correctness > speed