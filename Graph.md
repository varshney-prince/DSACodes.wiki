It is a network of nodes

![](https://cdn-media-1.freecodecamp.org/images/9KFiyFYi9bMktsJkMKLKaeJl31heUN9A-xrr)

![graph1](https://user-images.githubusercontent.com/62497419/199894614-24956eec-0fbc-4100-a2e0-4c96d337f50b.jpg)

![graph2](https://user-images.githubusercontent.com/62497419/199894668-6d33c40a-07df-4382-a657-ba71f12f6ce9.jpg)

## Storing a graph
1. Adjacency List - Array of ArrayList
2. Adjacency Matrix - 2D matrix

## Application of graph
1. Maps (Shortest Path)
2. Social Media
3. Delivery network (Shortest cyclic route)
4. Routing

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