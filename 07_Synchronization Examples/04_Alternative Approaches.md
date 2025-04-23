# Transactional Memory

If shared data needs to be modified (writer), mutex locks can be used to synchronize access.

The memory transaction approach involves executing a sequence of memory read-write operations atomically. Code blocks marked as atomic ensure that the statements (S) within them are executed as a single, indivisible transaction. This can be an alternative to using traditional locks like mutexes for protecting critical sections.

```C
void update ()
{
	atomic {
		/* modify shared data */
	}
}
```

The system guarantees that the critical section is run correctly, moving the responsibility from the developer to the system/compiler.
# OpenMP

OpenMP is a set of compiler directives and API that support parallel programming.

Here, the code contained withing the `#pragma omp critical` directive is treated as a critical section and is performed atomically:

```C
void update (int value)
{
	#pragma omp critical
	{
		count += value; // won't be executed in parallel
	}
}
```