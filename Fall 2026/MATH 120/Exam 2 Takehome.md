# Problem 1

![[Pasted image 20261206130206.png]]

# Problem 2


For this question, I split the shape into three curved areas and the $1 \times 1$ square in the bottom left. The total area came out to be 4/3. 

*Note: I added the area of c instead of subtracting because the integral would return a negative value*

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

![[Pasted image 20261206131607.png]]

A box that matches this criteria is at $2 \leq x \leq 4$ and $0.5 \leq y \leq 1.5$. The max z-value here is 6 and min z-value is 4.


# Problem 4

a) First, let's define the region $R$ on the $xy$ plane that the portico sits on top of. This region spans from $x=-15$ to $x=15$, so our $x$ integral must sweep from $-15$ to $15$. Now, for a specific value of $x$, we can see that the region $R$ spans from $y=-30$ till till the rotunda. 

Since the Rotunda is centered around $(0,0)$ and has radius $21$, the equation of its perimeter on the $xy$ plane would be $y = \pm\sqrt{ 21^{2} - x^{2} }$. For the purpose of defining $R$, we really only care about the negative part since that is what intersects first with the portico. 

Thus, we can say that for a specific $x$-slice in region $R$, our $y$ values must sweep from $-30$ to $-\sqrt{ 21^{2} - x^{2} }$.

After we have defined $R$, finding the volume is just a matter of then integrating from $z=0$ to $z=20$ within the $R$ integral. Therefore, the full integral becomes,

$$
	\int_{-15}^{15} \int_{-30}^{\sqrt{ 21^{2} -x^{2} }} \int_{0}^{20} 1 \, dz  \, dy  \, dx 
$$

b) The base of the rotunda is just a circle of radius 21. One way to think about sweeping a circular region in cartesian coordinates is that the $x$-values sweep from $-21$ to $21$ and the $y$ values sweep from $-\sqrt{ 21^{2}-x^{2} }$ to $\sqrt{ 21^{2}-x^{2} }$. Since the equation of a circle is "symmetrical" about $x$ and $y$, we can also do it the other way (swapping $x$ and $y$). For the rest of this question, though, I'll just use the ordering mentioned previously.

The integrand inside this $R$ integral should just be the height of the dome at any particular $x$ and $y$. According to the equation given in the question, this is just
$$
	z = 20 + \sqrt{ 441 - x^{2} - y^{2} }
$$
Therefore, our complete integral becomes

$$
	\int_{-21}^{21} \int_{-\sqrt{ 21^{2} - x^{2} }}^{\sqrt{ 21^{2}-x^{2} }} \left(  \sqrt{ 441 - x^{2} - y^{2} } + 20 \right) \, dy  \, dx 
$$
Since this will be harder to compute later on, we can convert to cylindrical coordinates:

$$
	\int_{0}^{2\pi} \int_{0}^{21} \left(  \sqrt{ 21^{2} - r^{2} } + 20 \right)r \, dr  \, d\theta
$$

c) 

Computing the integral above using chain rule and adding to the porticuo volume given in question.

![[Pasted image 20261206131246.png]]
