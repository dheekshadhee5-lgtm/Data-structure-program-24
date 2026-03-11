# Data-structure-program-24
#include<stdio.h>
Int queue[10],front=-1,rear=-
1;
Int visited[10];
Int graph[10][10],n;
Void bfs(int v)
{
 Int I;
 Printf(“%d “,v);
 Visited[v]=1;
 Queue[++rear]=v;
 While(front!=rear)
 {
 V=queue[++front];Printf(“%d “,i);
 Visited[i]=1;
 Queue[++rear]=I;
 }
 }
 }
}
Int main()
{
 Int I,j,start;
 Printf(“Enter number of 
users: “);
 Scanf(“%d”,&n);
 Printf(“Enter adjacency 
matrix:\n”);
 For(i=1;i<=n;i++)
 For(j=1;j<=n;j++)
 
Scanf(“%d”,&graph[i][j]);
 Printf(“Enter starting user:
 Enter number of users: 4
Enter adjacency matrix:
0 1 1 0
1 0 1 1
1 1 0 0
0 1 0 0
Enter starting user: 1
BFS Traversal:
1 2 3 4
