# Problem 1

The longest paths are:

# Problem 2

Drawing Pascal's triangle up til level 6

$$
	\begin{align} 
	&1 \\
	&1 \, 1 \\
	&1 \, 2 \, 1 \\
	&1 \, 3 \, 3 \, 1 \\
	&1 \, 4 \, 6 \,4\,1 \\
	&1\,5\,10\,10\,5\,1 \\
	\end{align}
$$

Therefore, the coefficients of the expansion $(x+z)^{5}$ are 1, 5, 10, 10, 5, 1.
$$
\begin{align}
&(x+z)^{5} = 1x^{5} + 5x^{4}z + 10x^{3}z^{2}+10x^{2}z^{3} + 5 xz^{4} + 1z^{5} \\
&(x+z)^{5} = \dots + 10x^{2}z^{3} + \dots  \\
&10x^{2}z^{3} = 10x^{2}(2y)^{3} = 10x^{2}(8y^{3}) = 80 x^{2}y^{3}
\end{align}
$$
Therefore, the coefficient of $x^{2}y^{3}$ is 80.

# Problem 3

For a certain value of $n$, the vertex set is already given and fixed. Therefore, to create distinct simple graphs, we can really only create distinct edge sets. Thus, the problem reduces to the number of edge sets that follow simple graph rules for $V=[n]$.

Since every graph can be coded as an adjacency matrix, we can count how many distinct adjacency matrices we can make. Since simple graphs are undirected, the adjacency matrix is symmetric across the top-left to bottom-right diagonal. Therefore, we only have to count the number of distinct 0/1 patterns in one of those halves. Also, since simple graphs do not allow self-edges, the matrix must contain just zeros along that diagonal. Multi-edges aren't allowed either, so every value must be 0 or 1.

Without loss of generality, consider the top right half of an adjacency matrix for a graph with vertex set $V = [n]$. Since we are excluding the diagonal, the first row contains $n-1$ cells. The next row contains $n-2$, and so on. The 

A simple graph has no multi-edges and self-loops. It is also 
