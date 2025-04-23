Many systems provide hardware support for implementing the CS code.

Afterwards, three forms of hardware support will be explained in more detail:
- Memory Barriers
- Hardware instructions
- Atomic Variables
# Memory Barriers

Memory models are the memory guarantees a computer architecture makes to application programs. They are either:
- **strongly ordered**: a memory modification of one processor is immediately visible to all other processors
- **weakly ordered**: a memory modification of one processor may not be immediately visible to all other processors

A **memory barrier** is an instruction that forces any change in memory to be propagated to all other processors.
# Hardware Instructions

Depending on the architecture, there might be special instructions available that allow to either *test-and-modify* content, or to *swap* the contents atomically (uninterruptible).
## test_and_set

The ``test_and_set`` instruction sets the value of the parameter to `true` and returns the original value. The expressions are executed atomically, that is they can't be interrupted.

```C
boolean test_and_set (boolean *target)
{
	boolean rv = *target;
	*target = true;
	return rv;
}
```

This function can be used to implement a wait for a shared boolean variable `lock`:

```C
do {
	while (test_and_set(&lock))
		; /* do nothing */

	/* Critical section */

	lock = false;
	/* Remainder section */
} while (true);
```
## compare_and_swap

The `compare_and_swap` instruction returns the original value of the passed parameter `value`. The variable `value` will also be set to `new_value` if `value` matches the `expected` content. All expressions are executed atomically.

```C
int compare_and_swap(int *value, int expected, int new_value)
{
	int temp = *value;
	if (*value == expected)
		*value = new_value;
	return temp;
}
```

Similarly to the [[#test_and_set]] instruction, this function can be used to implement a wait for a shared integer variable `lock`:

```C
do {
	while (compare_and_swap(&lock, 0, 1) != 0)
		; /* do nothing */

	/* Critical section */

	lock = 0;
	/* Remainder section */
} while (true);
```
# Atomic Variables

Typically, instructions like [[#test_and_set]] and [[#compare_and_swap]] are used to implement other synchronization tools.

Atomic variables is one tool that uses these hardware instructions to provide atomic (uninterruptible) updates on basic data types such as integers and booleans.

For example, the `increment()` function provides an atomic incrementation on a variable:
```C
void increment(atomic_int *v)
{
	int temp;

	do {
		temp = *v;
	} while (temp != compare_and_swap(v, temp, temp+1))
}
```