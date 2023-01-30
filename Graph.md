It is a network of nodes

![](https://cdn-media-1.freecodecamp.org/images/9KFiyFYi9bMktsJkMKLKaeJl31heUN9A-xrr)

![graph1](https://user-images.githubusercontent.com/62497419/199894614-24956eec-0fbc-4100-a2e0-4c96d337f50b.jpg)

![graph2](https://user-images.githubusercontent.com/62497419/199894668-6d33c40a-07df-4382-a657-ba71f12f6ce9.jpg)

## Storing a graph
1. Adjacency List - Array of ArrayList
2. Adjacency Matrix - 2D matrix

![](https://i.ytimg.com/vi/4R7chuhzq7k/maxresdefault.jpg)

## Application of graph
1. Maps (Shortest Path)
2. Social Media
3. Delivery network (Shortest cyclic route)
4. Routing

## Questions
[Questions List](https://takeuforward.org/strivers-a2z-dsa-course/strivers-a2z-dsa-course-sheet-2/)
## Depth first Search (DFS)
![](https://www.codesdope.com/staticroot/images/algorithm/dfs.gif)

 ```java
  public static void dfs(ArrayList<Edge>[] graph ){
        boolean vis[] = new boolean[graph.length];
        for(int i=0;i<graph.length;i++){
            if(!vis[i]){
                bfsUtil(graph, vis);
            }
        }
    }

    public static void dfsUtil(ArrayList<Edge>[] graph , int curr, boolean[] vis){
        System.out.print(curr+" ");
        vis[curr]=true;

        for(int i=0;i<graph[curr].size();i++){
            Edge e =graph[curr].get(i);
            if(!vis[e.des]){
                dfsUtil(graph,e.des,vis);
            }
        }
    }
```
### Applications of Depth First Search
* Detecting cycle in a graph , Path Finding , Topological Sorting , To test if a graph is bipartite , Finding Strongly Connected Components of a graph 
* Web crawlers: Depth-first search can be used in the implementation of web crawlers to explore the links on a website.
* Model checking: Depth-first search can be used in model checking, which is the process of checking that a model of a system meets a certain set of properties

## BFS
![](https://www.codesdope.com/staticroot/images/algorithm/bfs.gif)

```java
   public static void bfs(ArrayList<Edge>[] graph){
        boolean vis[] = new boolean[graph.length];
        for(int i=0;i<graph.length;i++){
            if(!vis[i]){
                bfsUtil(graph, vis);
            }
        }
    }

    public static void bfsUtil(ArrayList<Edge>[] graph,boolean[] vis){
        Queue<Integer> q = new LinkedList<>();
        
        q.add(0);

        while(!q.isEmpty()){
            int curr = q.remove();
            if(!vis[curr]){
                System.out.println(curr);
                vis[curr]=true;
                for(int i=0;i<graph[curr].size();i++){
                    Edge e = graph[curr].get(i);
                    q.add(e.des);
                }
            }
        }

    }
```
## Cycle Detection
![](https://inginious.org/course/competitive-programming/graphs-dfs/tree.gif)
```java
  public static boolean detectCycle(ArrayList<Edge>[] graph){
        boolean vis[] = new boolean[graph.length];
        for(int i=0;i<graph.length;i++){
            if(!vis[i]){
                if(detectCycleUtil(graph, vis, i, -1)){
                    return true;
                }
            }
        }

        return false;

    }
    public static boolean detectCycleUtil(ArrayList<Edge>[] graph , boolean[] vis,int curr,int parent ){

        vis[curr]=true;
        for(int i=0;i<graph[curr].size();i++){
            Edge e =graph[curr].get(i);
            if(!vis[e.des] && detectCycleUtil(graph, vis, e.des, curr)){
                return true;
            }
            else if(vis[e.des] && e.des!=parent){
                return true;
            }

        }

        return false;

    }
```

## Bipartite graph
```java
  public static boolean isBipartite(ArrayList<Edge>[] graph){
        int[] col = new int[graph.length];

        for(int i=0;i<col.length;i++){
            col[i]=-1;
        }

        Queue<Integer> q = new LinkedList<>();

        for(int i=0 ; i<graph.length;i++){
            if(col[i]==-1){
                q.add(i);
                col[i]=0;
                while(!q.isEmpty()){
                    int curr = q.remove();
                    for(int j=0;j<graph[curr].size();j++){
                        Edge e =graph[curr].get(j);

                        if(col[e.des]==-1){
                            int nextCol=col[curr]==0?1:0;
                            col[e.des]=nextCol;
                            q.add(e.des);
                        }
                        else if(col[e.des]==col[curr]){
                            return false;
                        }
                    }
                }
            }
        }

        return true;

    }
```