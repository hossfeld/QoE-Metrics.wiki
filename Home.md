## QoE Beyond the MOS: Definition and Computation of QoE Metrics

While Quality of Experience (QoE) has advanced very significantly as a field in recent years, the methods used for analyzing it have not always kept pace. When QoE is studied, measured or estimated, practically all the literature deals with Mean Opinion Scores (MOS). The MOS provides a simple scalar value for QoE, but it has several limitations, some of which are made clear in its name: for many applications, just having a mean value is not sufficient. For service and content providers in particular, it is more interesting to have an idea of how the scores are distributed, so as to ensure that a certain portion of the user population is experiencing satisfactory levels of quality, thus reducing churn. In this article [1] we put forward the limitations of MOS, present other statistical tools that provide a much more comprehensive view of how quality is perceived by the users, and illustrate it all by analyzing the results of several subjective studies with these tools.

In this GIT repository [2], we provide a Matlab implementation of those QoE metrics. A definition of the QoE metrics can be found in [1], a detailed formal definition of the metrics in [3].

### Metrics for analyzing subjective user studies
* **MOS**: average user rating for one test condition
* **SOS**: user diversity for that test condition
* **SOS parameter a**: describes then the distribution of opinion scores for any given MOS value. Thus, the SOS parameter allows to model the entire distribution and then to derive measures such as quantiles. SOS parameter is scale independent
* **Entropy**: the uncertainty of the measurement system and the unpredictability of individual user ratings
* **Theta-Acceptability**: probability that the opinion score is above a certain threshold
* **%GoB**: the percentage of users rating Good-or-Better (%GoB)
* **%PoW**: the percentage of users rating Poor-or-Worse (%PoW) 
* **Quantile**: user rating of fraction of (satisfied, dissatfied)
* **Probability distribution**: complete information about the randomness in the opinion
 score.

### References
* [1] Tobias Hoßfeld, Poul E. Heegaard, Martín Varela, Sebastian Möller. ["QoE Beyond the MOS: An In-Depth Look at QoE via Better Metrics and their Relation to MOS".](http://link.springer.com/article/10.1007/s41233-016-0002-1)
Springer Quality and User Experience Journal, ISSN: 2366-0147 (electronic version), September 2016, DOI: 10.1007/s41233-016-0002-1, [author version](https://github.com/hossfeld/QoE-Metrics/blob/master/QoE-Beyond-the-MOS.pdf)
* [2] https://github.com/hossfeld/QoE-Metrics.git
* [3] Tobias Hoßfeld, Poul E. Heegaard, Martín Varela, Sebastian Möller.
"Formal Definition of QoE Metrics".
Arxiv arXiv:1607.00321 [cs.MM]. Online: http://arxiv.org/abs/1607.00321


