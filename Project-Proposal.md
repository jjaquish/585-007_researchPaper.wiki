# 585 Project Proposal
## By Travis Conley, Mitchell T. Dennis, and Jack T. A. Jaquish
**Q:** What is the problem you are solving?

**A:** The problem we plan to focus on is the problem of mitigating cascading failures in a power grid. While this topic is explored frequently in contemporary research, the grid itself is commonly represented with a homogeneous, unweighted graph. Beyond that, the cascading failures themselves typically consider load redistribution upon failure in an utterly linearly divided fashion. We seek to represent a power-grid network in a manner that takes into account the inherent heterogeneity of the true grid without becoming too complex to remain manageable. Further, we seek to model more realistic load-redistribution and consider this in terms of mitigation of cascading failures.

**Q:** What data will you use (how will you get it)?

**A:** We will need data on power grid networks, suitable for constructing a network representation. We will need to either find a data set that already contains the information we need, or we can use other methods researched by other papers to determine some of the characteristics of the networks we’ll be using. Alternatives include the IEEE networks such as IEEE 300, the US power grid network originally used by Watts and Strogatz, etc.

**Q:** How will you do the project?

**A:** We plan to split the work evenly between the three of us, having each person contribute through literature review,  mathematical modeling, data collection and analysis, etc. We plan to have every team member directly participate in each and every non-trivial part of the project regardless of perceived specialties. We plan to meet frequently both in person and via other messages such as group calls, and will be keeping the relevant files to the project in a cloud-based storage medium for ease of access amongst the group.

**Q:** Which algorithms/techniques/models you plan to use/develop?

**A:** The DC Power Flow Model is a linear model and considered acceptable due to the improvements in calculation time. The AC Power Flow is a quadratic model and, while more accurate, uses a considerable amount of computation. We will use the DC Model unless we find ourselves with extra time and capacity to use the AC Model. In addition, we will use multiple methods of measuring centrality including betweenness centrality. We plan to use Kirchhoff’s laws to help model power flow, especially in the event of power flow redistribution due to a line failure.

**Q:** How will you evaluate, measure success?

**A:** Since our intention is to use a more realistic power flow model than what we see similar papers use, we will be partially successful if our model is capable of more accurately predicting how cascading failure will propagate.. We would be completely successful if we could then suggest ways for the power grid to be better protected against cascading failure using our new model.

**Q:** What do you expect to submit/accomplish by the end of the Semester?

**A:** We expect to submit a paper that is either complete, or near completion on the mitigation of cascading failures. We hope that this paper at a minimum achieves interested results, and ideally is worthy of being published. We are committed to putting in however much work is necessary to accomplish this task.
