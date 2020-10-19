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