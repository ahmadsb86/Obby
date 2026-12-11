5# Problem 1

Depending on whether we include 0 or not, the following graphs are formed:
![[Pasted image 20261208180927.png|327]]

Since the cases including 0 are way more, I'll assume the problem wants me to exclude 0. Then, the longest paths are:
$$
\begin{align}  
&2, 3, 1, 4, 7, 5, 6 \qquad 3, 2, 1, 4, 7, 5, 6 \  
&2, 3, 1, 4, 7, 6, 5 \qquad 3, 2, 1, 4, 7, 6, 5  
\end{align}
$$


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

For a certain value of $n$, the vertex set is already given and fixed. Therefore, to create distinct simple graphs, we can really only create distinct edge sets. Thus, the problem reduces to the number of edge sets that follow simple graph rules for $V = [n]$.

Since every graph can be coded as an adjacency matrix, we can count how many distinct adjacency matrices we can make. Since simple graphs are undirected, the adjacency matrix is symmetric across the top-left to bottom-right diagonal. Therefore, we only have to count the number of distinct 0/1 patterns in one of those halves. Also, since simple graphs do not allow self-edges, the matrix must contain just zeros along that diagonal. Multi-edges aren't allowed either, so every value must be 0 or 1.

Without loss of generality, consider the top right half of an adjacency matrix for a graph with vertex set $V = [n] = \{1, \dots, n\}$. This is an $n \times n$ matrix. Since we are excluding the diagonal, the first row contains $n-1$ cells. The next row contains $n-2$ cells, and so on. The $n$th row (the last row) contains 0 cells. Thus, the total number of cells in our region of interest is
$$
\begin{align}  
(n-1) + (n-2) + \dots + 1 + 0 = \frac{n(n-1)}{2} = \binom{n}{2}.  
\end{align}
$$

Each of these cells corresponds to one possible edge $\{i, j\}$ with $i < j$, and each cell can be 0 or 1 independently of the others. Any choice of values fills in exactly one symmetric matrix with a zero diagonal, which is exactly one simple graph on $[n]$. So the number of simple graphs on $V = [n]$ is

$$
\begin{align}  
2^{\frac{n(n-1)}{2}}.  
\end{align}
$$

# Problem 4

Let $T$ be a tree with at least two vertices. Since $T$ is connected and has at least two vertices, it has at least one edge, so it has a path of length at least 1. Consider the longest path,
$$
\begin{align}  
P = v_0, v_1, \dots, v_k,  
\end{align}
$$

where $k \geq 1$. 

We know $v_0$ is adjacent to $v_1$, so $\deg(v_0) \geq 1$. Suppose $v_0$ has some other neighbor $w \neq v_1$. There are two cases.

1. If $w$ is on $P$, then $w = v_i$ for some $i \geq 2$. Then $v_0, v_1, \dots, v_i, v_0$ is a cycle, which is impossible because a tree has no cycles. Therefore this case is a contradiction.

2. If $w$ is not on $P$, then $w, v_0, v_1, \dots, v_k$ is a path of length $k + 1$. This contradicts $P$ being a longest path. Therefore this case is a contradiction.

Both cases lead to a contradiction, so $v_1$ is the only neighbor of $v_0$, and $\deg(v_0) = 1$. The same argument applied to the other end of $P$ shows $\deg(v_k) = 1$. Since $v_0 \neq v_k$, $T$ has at least two vertices of degree one.

# Problem 5

Since any two vertices are neighbors, this problem reduces to the number of sequences of 4 vertices. The cyclic path then would just be the sequence starting with these 4 vertices and then ending with the first vertex again. How many sequences of length 4 can you make out of $n$ elements? We need the 4 vertices to be distinct, so there are $n$ choices for the first vertex, $n-1$ for the second, $n-2$ for the third, and $n-3$ for the fourth:
$$
n(n-1)(n-2)(n-3)
$$
But this overcounts because the same cycle can be written starting at any of its 4 vertices, and it can be traversed in either of 2 directions. Hence, each cycle is counted exactly $4 \cdot 2 = 8$ times, and the number of cycles in $K_n$ with exactly 4 distinct vertices is
$$
\begin{align}  
\frac{n(n-1)(n-2)(n-3)}{8}
\end{align}
$$

Since all verticies are connected, we just need to count the number of possible sequences of length 4 to get the total number of possible cycles and account for double counting. The number of sequences of length 4 is n(n-1)(n-2)(n-3). Each cycle gets counted 4x2 times like this (since there are 4 verticies that you can start from and you can go in one of two ways) so in total we have to divide by 8. This gets us 