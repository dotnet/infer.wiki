Here's a list of ideas for potential Infer.NET tasks. If you want to contribute to the framework, this is a great starting point.

* **Design an evaluation framework for probabilistic inference**, specifically implementations of message-passing (EP and VMP)
  * Outputs can be directly compared against another implementation, e.g. sampling. See previous work on black-box inference:
    * [Kernel-Based Just-In-Time Learning for Passing Expectation Propagation Messages](http://arxiv.org/abs/1503.02551)
    * [Just-In-Time Learning for Fast and Flexible Inference](http://papers.nips.cc/paper/5595-robust-logistic-regression-and-classification)
  * Alternatively, there are many ways to test without ground truth. For example:
    * Check output has correct sign
    * Check output is monotonic wrt input
    * Check output approaches a limit
    * Check that output falls within known bounds
    * Check output is symmetric
  * See the second part of [The Practice of Standards Formalization](https://youtu.be/m8OBOwTDH-Q?t=1264) (found many errors in C math libraries).
  * Instead of testing a function by executing it, one could analyze the source code. See [PLSE Seminar Series Eva Darulova "Programming with Numerical Uncertainties"](https://www.youtube.com/watch?v=vTrREwBgf3I&index=2&t=1218s&list=PLMc3Vq8Q6CgYjNarz8kDH7bITy4ozzHd2)
  * Success is measured by
    * Number of bugs found
    * Reducing the manual work needed to test new code
  * An important question is what API should be tested. Infer.NET tests tend to either invoke message operators (the Runtime API) or invoke the inference engine (the Compiler API). Tests at the engine level could in principle be ported to other inference frameworks.
  * [GPflow](https://github.com/GPflow/GPflow) claims to have very good tests

* **Implement papers via Infer.NET**. In each case, check that inference recovers true parameters on data sampled from the model.
  * Rank aggregation model (see Prototypes/Ordering).  Data is available.
  * Anomaly detection
  * Correlated Topic Model (see [forum](http://social.microsoft.com/Forums/en-US/b4b52999-bce4-4053-8a2a-6b11d8b89d4d/extending-lda?forum=infer.net)and [blog](https://dotnet.github.io/infer/userguide/The%20softmax%20factor.html))
  * "A new look at state-space models for neural data"
  * "Gaussian process regression with Student-t likelihood"
  * "Variational Inference for Heteroscedastic and Longitudinal Regression Models" (semiparametric regression)
  * Fast Approximate Inference for Longitudinal and Multilevel Data Analysis (semiparametric mixed regression)
  * "Semiparametric Regression Analysis via Infer.NET"