# The Rules:
• You have 2 stacks named a and b.
• At the beginning: 
	◦ The stack a contains a random amount of negative and/or positive numbers without any duplicate. 
	◦ The stack b is empty. 
• The goal is to sort in ascending order numbers into stack a. To do so you have the following operations at your disposal: 

- [ ] `SA` (swap a): Swap the first two elements at the top of stack a. Do nothing if there is only one or no elements.
- [ ] `SB` (swap b): Swap the first two elements at the top of stack b. Do nothing if there is only one or no elements. 
- [ ] `SS` : sa and sb at the same time. 
- [ ] `PA` (push to a): Take the first element at the top of b and put it at the top of a. Do nothing if b is empty. 
- [ ] `PB` (push to b): Take the first element at the top of a and put it at the top of b. Do nothing if a is empty.
- [ ] `ra` (rotate a): Shift up all elements of stack a by one. The first element becomes the last one. 
- [ ] `rb` (rotate b): Shift up all elements of stack b by one. The first element becomes the last one. 
- [ ] `rr` : ra and rb at the same time.
- [ ] `rra` (reverse rotate a): Shift down all elements of stack a by one. The last element becomes the first one.
- [ ] `rrb` (reverse rotate b): Shift down all elements of stack b by one. The last element becomes the first one.
- [ ] `rrr` : rra and rrb at the same time.

# Complexity model and operation constraints
 It means that when you say an algorithm is O(n²), O(n√n) or O(n log n), you must **count the operations your program prints** (`sa`, `pb`, `ra`, `rra`, etc.), not the comparisons or steps your C code performs. Here `n` is how many numbers you're sorting.
# Disorder Metric

In this subject, disorder is a number between 0 and 1 that tells how far your initial stack a is from being sorted. If the numbers are already in the right order, the disorder is 0. If they are in the worst possible order, the disorder is 1. Anything in between means your stack is partly sorted, but still messy. To calculate it, you can think of looking at all the possible pairs of numbers in the stack. Each time a bigger number appears before a smaller one, that pair counts as a mistake. The more mistakes you have, the closer the disorder is to 1.

```python
function compute_disorder(stack a):
mistakes = 0
total_pairs = 0
for i from 0 to size(a)-1: 
	for j from i+1 to size(a)-1: 
		total_pairs += 1 
		if a[i] > a[j]: 
			mistakes += 1 
return mistakes / total_pairs
```

**You must measure the disorder ==🔴before== doing any moves.**

# Parsing 

  - [ ] The program must work with several numerical arguments
    
    - ./push_swap 1 3 5 +9 20 -4 50 60 04 08

- [ ] The program also works if you receive a single character list as a parameter
    
    - ./push_swap "3 4 6 8 9 74 -56 +495" 
 - [ ] The program should NOT work if it encounters another character
    
    - ./push_swap 1 3 dog 35 80 -3
        
    - ./push_swap a
        
    - ./push_swap 1 2 3 5 67b778 947
        
    - .push_swap " 12 4 6 8 54fhd 4354"
        
    - ./push_swap 1 -- 45 32

> these examples should return "Error\n" in stderr  
        
    
- **The program should NOT work if it encounters a double number**
    
    - ./push_swap 1 3 58 9 3

## Parsing the Flags

- [ ] --simple: Forces the use of your O(n 2 ) algorithm.
- [ ] --medium: Forces the use of your O(n √ n) algorithm.
- [ ] --complex: Forces the use of your O(n log n) algorithm.
- [ ] --adaptive: Forces the use of your adaptive algorithm based on disorder. This is the default behavior if no selector is given.


# The Output

• The program must display the smallest list of Push_swap operations possible to sort stack a, the smallest number being at the top.
• Operations must be separated by a \n and nothing else.
• The complexity class claimed for each algorithm must be valid in this model. 
• The strategy selection must work for all valid inputs. Any selector flag should work regardless of input size or disorder.
• If no parameters are specified, the program must not display anything and give the prompt back
• Your binary must embed all four strategies (Simple O(n 2 ), Medium O(n √ n), Complex O(n log n), and Adaptive). The selected strategy name and complexity class must be available in --bench mode.

# The benchmark mode:

- Must display after sorting 
 
- [ ] The computed disorder (% with two decimals). 
- [ ] The name of the strategy used and its theoretical complexity class.
- [ ] The total number of operations. 
- [ ] The count of each operation type (sa, sb, ss, pa, pb, ra, rb, rr, rra, rrb, rrr). 
> The benchmark output must be sent to stderr and only appear when the flag is present.(check page 16)

## Performance Benchmark
To validate this project, you must achieve certain performance targets with a minimal number of operations:
• For 100 random numbers, your program should use:
  ◦ Less than 2000 operations to pass (minimum requirement) 
  ◦ Less than 1500 operations for good performance 
  ◦ Less than 700 operations for excellent performance 
• For 500 random numbers, your program should use: 
  ◦ Less than 12000 operations to pass (minimum requirement) 
  ◦ Less than 8000 operations for good performance 
  ◦ Less than 5500 operations for excellent performance All of this will be verified during your evaluation using the provided checker.