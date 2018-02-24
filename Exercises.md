# Reversible programming (Beginners):

1. Run the Janus-program fib forward (CALL).
   Choose a value for n. What is the result x1, x2?

2. Run the Janus-program fib backward (UNCALL).
   Use your result x1, x2 of (1). Do you get the original n of (1)?
   
3. Why? Explain informally, but concisely, how each statement
   (+=, -=, <=>, if, call, sequence) in the Janus program fib
   is interpreted in the forward and in the backward direction.

4. Assume that you are only interested in x1 of pair (x1,x2)
   and want to undo all other side effects a call to fib has on 
   the store. How can this be done by modifying the main program?
   Hint: Consider Bennett's method.
   
5. Perform program inversion of the Janus-program fib. How is the
   inverse program fib-1 called to perform the calculations in (1)?
   Is it more efficient to use fib or fib-1 for this task?


# Reversible programming (Programmers):

Write a simple discrete physical simulation for free-falling objects in Janus.
The simulation calculates the velocity v and the height h of a free-falling object in discrete time steps. The program contains four variables:
  t: time,
  v: velocity,
  h: height,
  t_end: duration of simulation.

At each simulation step, t is incremented by 1 [sec]. The simulation runs for t_end steps. For simplicity, we assume that the gravitational acceleration g is 10 [m/s^2]. The equations for calculating the values of v and h at time step t are

  v_t := v_{t-1} + g
  h_t := h_{t-1} - v_t + g/2

6. What problem is solved by uncalling a procedure implementing the simulation?

7. Write a Janus program fall that performs the simulation and run program fall by hand or interpreter. Start with the initial store

  ( t=0, v=0, h=176, t_end=3 )

Here, the initial time is 0 [sec], the initial velocity is 0 [m/sec], the initial height is 176 [m], and the program stops after simulating a free fall for 3 [sec]. What is the result?


# Advanced 

8. Write a matrix multiplication program. 
   Recommendation: Look at the Crout algorithm (https://en.wikipedia.org/wiki/Crout_matrix_decomposition)

