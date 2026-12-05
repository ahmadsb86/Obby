# Problem 1

![[Pasted image 20261205150109.png]]

# Problem 2
![[Pasted image 20261205150303.png]]

# Problem 3
a) To find an underestimate I chose the lowest z-value in every square on the grid, and used that as the height of every Riemann box. 

![[Pasted image 20261205145853.png]]

Then, we can just sum the volumes of these Riemann boxes. The volume of each box would be its height multiplied by 4 (base size).

$$
	4 \times (3.5 + 5.5 + 9 + 0.5 + 3.5 + 1.5) = 4 \times 23.5 = 94
$$

Therefore, an underestimate Riemann sum for the contour over region $R$, is 94.

b) We essentially have to find a Riemann box such that if it were an underestimate, its volume would be 8 (or greater) and if it were an overestimate it would be 12 (or less). Since the volume of this box is $2 \times 1 \times height$, we have:
$$
	8 \leq 2 \times 1 \times height \leq 12
$$
Dividing everything by 2, we have
$$
	4 \leq height \leq 6
$$
So we have to find a $2 \times 1$ rectangle in the region $R$, such that its lowest point is 4 (or larger) and its heighest point is 6 (or lower).

![[Pasted image 20261205152018.png]]

There is only one box that matches this criteria and it is the bottom-most middle box. 


# Problem 4

