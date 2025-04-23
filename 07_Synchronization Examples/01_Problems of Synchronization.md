There are three fundamental problems using synchronization schemes:
- Bounded-Buffer Problem
- Readers and Writers Problem
- Dining-Philosophers Problem
# Bounded-Buffer Problem

The bounded buffer problem refers to the handling of buffer item consumption and production:
- if the buffer is full, the producer must wait until the consumer consumes one item
- if the buffer is empty, the consumer must wait until the producer produces one item into the buffer

The problem with the implementation below is the busy wait that is performed:
![[sync_problems_bounded_buffer.png]]

To solve the problem, the following variables are used:
- n items per buffer
- Semaphore `mutex` initialized to 1
- Semaphore `full` initialized to 0
- Semaphore `empty` initialized to n

The producer structure is changed accordingly:
```C
while (true)
{
	...
	/* produce an item in next_produced */
	...
	wait(empty);
	wait(mutex);
	...
	/* add next produced item to the buffer */
	...
	signal(mutex);
	signal(full);
}
```
The consumer structure is changed accordingly too:
```C
while (true)
{
	wait(full);
	wait(mutex);
	...
	/* remove an item from buffer to next_consumed */
	...
	signal(mutex);
	signal(empty);
	...
	/* consume the item in next_consumed */
	...
}
```
# Readers-Writers Problem

A data set is shared among a number of concurrent processes. The processes can be divided into:
- **Readers**: only read the data set; they do not perform any updates
- **Writers**: can both read and write

The problem states that it should be possible for multiple readers to read at the same time. However, only a single writer can access the shared data at the same time.

![[sync_problems_reader_writer.png]]

This problem can be solved using the following shared data:
- data set
- semaphore `rw_mutex` initialized to 1
- semaphore ``mutex`` initialized to 1
- integer `read_count` initialized to 0 

Writer process:
```C
while (true)
{
	wait(rw_mutex);
	...
	/* writing is performed */
	...
	signal(rw_mutex);
}
```

Reader process:
```C
while (true)
{
	wait(mutex);
	read_count++;
	if (read_count == 1) // in this case, the current process is the only reader process. So, a competition with a writer process could occur
		wait(rw_mutex);
	signal(mutex);
	...
	/* reading is performed */
	...
	wait(mutex);
	read_count--;
	if (read_count == 0) // allow writer processes again
		signal(rw_mutex);
	signal(mutex);
}
```

Some OSs provide reader-writer locks. If used, the implementation has not to be done by the developer.
# Dining-Philosophers Problem

The Dining Philosophers Problem is a classic synchronization challenge illustrating issues like deadlock and resource allocation.

It involves multiple philosophers (e.g. five) whose lives consist of alternating between thinking and eating. They share a common resource (a bowl of rice) and individual resources (single chopsticks placed between them). To eat, a philosopher must pick up two chopsticks, one from their left and one from their right, acquiring them one at a time. After eating, they release both chopsticks.

The problem is how to design a concurrent algorithm such that any philosopher will not starve; i.e., each can forever continue to alternate between eating and thinking, assuming that no philosopher can know when others may want to eat or think.

![[sync_problems_dining_philosophers.png]]

Shared data of the philosophers:
- bowl of rice (data set)
- An array of semaphores: `semaphore chopstick[5]`, all initialized to 1

The basic structure looks like this:
![[sync_problems_dining_philosophers_code.png]]
## Solution using Semaphores

In this solution, all philosophers *i* first pick their left chopstick and then the right one:

```C
while (true)
{
	wait (chopstick[i]);
	wait (chopstick[(i + 1) % 5]);
	/* eat for a while */
	signal (chopstick[i]);
	signal (chopstick[(i + 1) % 5]);
	/* think for a while */
}
```

However, the suggested solution has a problem. What happens if every philosopher picks the left chopstick at the same time? Then, no one will be able to get a second chopstick and therefore all will starve.
## Solution using a Monitor

There is an improved solution using a monitor.

```C
monitor DiningPhilosophers
{
	enum (THINKING, HUNGRY, EATING) state[5]; // state of philosopher
	condition self[5] // condition variable if philosopher can't get both chopsticks

	void pickup (int i)
	{
		state[i] = HUNGRY;
		test(i);
		if (state[i] != EATING)
			self[i].wait; // philosopher i waits because chopsticks aren't available
	}

	void putdown (int i)
	{
		state[i] = THINKING;
		// test left and right neighbors. they will be waken up if they can eat now
		test ((i + 4) % 5);
		test ((i + 1) % 5);
	}

	void test (int i)
	{
		/* Check for availability of both chopsticks */
		if (
			(state[(i + 4) % 5] != EATING) &&
			(state[i] == HUNGRY) &&
			(state[(i + 1) % 5] != EATING)
		)
		{
			state[i] = EATING;
			self[i].signal(); // wake up philosopher i if he is waiting
		}
	}

	void initialization_code ()
	{
		/* at first, all philosophers are in thinking state */
		for (int i = 0; i < 5; i++)
			state[i] = THINKING;
	}
}
```

Each philosopher *i* invokes the operations `pickup()` and `putdown()` in the following sequence:

```C
DiningPhilosophers.pickup(i);
/* EAT */
DiningPhilosophers.putdown(i);
```

This implementation mitigates the possibility of a deadlock. However, starvation is still possible.