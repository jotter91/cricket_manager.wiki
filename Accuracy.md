A bowler's Accuracy determines how likely they are to pitch the ball in a given spot. Each bowlers' accuracy varies from 0 to 100.

A bowler is instructed to pitch the ball at a given 'line' and 'length' on a pitch map (x and y). The probability of the bowler achieving their desired line and length is modelled with two independent Gaussian probability distributions. An error term is defined for the line and length separately. The actual pitch of the ball is given by the sum of the desired location plus this error term:

Display equation:  $$x_{real} = x_{aim} + x_{error}$$
Display equation:  $$y_{real} = y_{aim} + y_{error}$$

The mean of each Gaussian distribution is equal to zero and the standard deviation of the distribution is determined by the accuracy attribute (the higher the standard deviation the larger the probability that a x_{error} and y_{error} will be large).

The area of the pitch which is contained with the grid map has a length variation of 0-12m and round 1.05m wide. So in terms of line accuracy 

Display equation:  $$\mu_{line} = accuracy*$$

## Example 

## How it relates to real players

Glenn McGrath and Scott Boland would be considered players which higher accuracy. Whereas a player like Mitchell Starc or Mitchell Johnson may have lower accuracy. One could argue to bowlers with low economy rates could be classified as more accurate. The examples above are anecdotal rather than being based on any statistics.