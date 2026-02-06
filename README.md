# Git Practice

## Article
- [MapReduce: Simplified Data Processing on Large Clusters (OSDI 2004)](https://static.googleusercontent.com/media/research.google.com/en//archive/mapreduce-osdi04.pdf)

## Why I found it interesting
This paper introduces the MapReduce programming model, which significantly simplifies large-scale data processing by abstracting away complex details such as parallelization, fault tolerance, and data distribution. I found it interesting how the authors managed to reduce a difficult distributed systems problem into two simple functional primitives: `map` and `reduce`.

What stood out to me most is how practical the design is. Instead of focusing on theoretical elegance, the system is built around real production constraints at Google, such as machine failures and massive data sizes. This paper helped me better understand how many modern big data systems are rooted in engineering trade-offs rather than purely academic ideas.
Comment from Rohan Ahmad (ra4059)

I found this article interesting because it demonstrates how large-scale systems require careful engineering design. In particular, the ideas discussed connect strongly to modern distributed computing and highlight the importance of maintainability in software engineering.
