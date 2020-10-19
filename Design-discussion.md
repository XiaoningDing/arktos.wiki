* **Are scale-out and scale-up mutually exclusive?**

  No, they can work together.

  If we deploy many many small partitions, the resource utilization won't be good.  Scale-up can help increase the size of a single partition,  and further improve improve resource utilization.

  But on the other hand

* **Will the scale-out design add more workloads to scheduler?**

  No, schedulers have same workload as they have in the scale-up design.

  In fact, in the scale-out design we can also move scheduler instances together. These probably will improve resource utilization, but we have to carefully design it to ensure failure resilience.

  In both scale-out and scale-up design, we need multi instances of schedulers, scheduling optimizations (like sampling and conflict reducing). This is determined by the number of pods and nodes, not scale-up or scale-out.

* **Will the scale-out design add more workloads to kubelet?**

  No. It's same. A kubelet still talks to multiple API Server partitions **on demand**.

* Will the API gateway become bottleneck?

  No. API gateway has multiple identical instances. Instances can be added or removed any time based on traffic loads.
  All API gateway instances share a same storage backend (probably just another etcd cluster). The store only persists tenant and cluster mapping.
  If we do a simply calculation, let's say we support 1000 partitions (1K each) and 1 million tenant mappings (32 bytes each), the totally in-memory cache is just 33M.

* **Can API gateway handle internal traffic as well?**

  Maybe. In that case, multiple tenant partitions become transparent to kubelet or controllers. 

* **Some other optimizations**

  * In-memory heart-beat processing?

  