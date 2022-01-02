# 03.Instrumentation: Instrumentation functions

While various development environments have profiling and instrumentation functions built in, I sometimes wanted to add some timing information as a report.

So I wrote a simple instrumentation class that allows a simple report to create.  I included the most current here.

The class basically creates a map of references to Instrumentation variables.

## Wrapper around a call in a single function

This is the most common, and utilizes the following macros.

Macro | Description
------|----------
INSTR_NAME(name, desciption) | Creates a reference to a local variable named "name" that corresponds to a description. 
INSTR_NAME_START(name, desciption) | Set the start time for the variable defined in INSTR_NAME
INSTR_NAME_END(name) | Set the end time, and calculates the run time and updates the execution count.

#### Example
```c++
string title = message + " " + to_string(size);
INSTR_NAME(tmp, title);
for (size_t i = 0; i < 100; ++i) {
    INSTR_NAME_START(tmp);
    v1.dotProduct(v2);
    INSTR_NAME_END(tmp);
}
```

## Global counter
Global counters are typically used in threads.

They are defined using the following macros.

Macro | Description
------|----------
NEW_COUNTER(name, description) | Creates a reference named "name" that corresponds to a description. Used in the .cpp file
EXTERN_NEW_COUNTER(name) | Creates and external reference to the new counter.
INSTR_START(name) | Reset the start time
INSTR_END(name) | Set the end time, and calculates the run time and updates the execution count.

## Thread "safe" version

When running in threads you can't grab a reference to the named instrumentation object.
Instead you need to create a local unnamed object and use that object to update the named object.

Macro | Description
------|----------
THREAD_INSTR_START(name, description) | Creates a reference to a local variable named t_"name" that corresponds to a "global" variable. Used in the .cpp file
THREAD_INSTR_END(name) | Set the end time, and calculates the run time and updates the execution count, then updates the run count in the global variable.

