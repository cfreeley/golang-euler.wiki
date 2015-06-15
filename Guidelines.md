1. Filenames will consistently be in the format XXX.go, where XXX is a three digit string of the problem number (with leading zeros as neccessary). This is so Github will organize the solutions numerically
2. Each file has a function with the name PX(), where X is the number of the solution. X should NOT have leading zeros (ex. P2() and P34() are the valid solution functions for problems 2 and 34)
3. All tests go under solutions_test.go
4. Test functions have the name TestX, with X being the problem number (in the style of #2). Each function should have a test case for the solution function, but is encouraged to also have tests for any other utility functions used when solving the problem.
5. Under the test should be a Benchmark Test with the name BenchmarkX, which runs the equivalent PX().
6. Please add a comment at the top of the solution file stating the problem summary so people don't have to look it up.

Feel free to discuss these or suggest your own guidelines.