0.963

> 0.25
>
> 0.30
>
> 0.35

0.037

> *Characteristic Limits in Bioassay*
>
> 0.032 0.968
>
> 0.05
>
> 0.10
>
> 0.15
>
> 0.20
>
> -10 -5 0 5 10 15 20 25
>
> 0.00
>
> Occupational Internal Dosimetry Georgia Institute of Technology July
> 28 -- August 1, 2025
>
> Density
>
> Net Counts
>
> "Well, it may be all right in practice, but it will never work in
> theory."
>
> Warren Buffett

# Overview

- Prior to starting radiological work, you will need to design a
  bioassay program, part of which is to select an analytical method

- After you perform bioassay and get the results, you will have to
  determine the significance of the results

- *Characteristic limits* help you to do this

# Scope

- This lecture is directed toward the health physicist who sends samples
  to an analytical lab and subsequently receives a report containing the
  results of the analysis along with an estimate of their uncertainty

  - Applicable to chemical and radiological analyses

- The discussion is based on published guidance that uses frequentist
  statistics as opposed to Bayesian statistics that are used in the
  latest ISO standards on the topic

# Detection Capability

> *A priori* statistically based estimate of detection capability - how
> much activity do I have to give you for you to reliably detect it?

- *Minimum detectable amount* (MDA) or Minimum detectable concentration
  (MDC)

- *Minimum detectable true activity*

- *Detection limit* LD

- *Lower limit of detection* LLD

- *Limit of detection* LOD

# Detection Decision

> *A posteriori* statistically based detection decision -- do I have
> analyte above background present in the sample?

- *Critical value* LC

- *Minimum significant measured activity*

- *Critical lev*el LC

- *Decision level DL*

- *Decision threshold*

# Quantification Capability

> *A priori* statistically based quantification limits -- how much
> activity do I have to give you for you to reliably quantify it?

- *Determination limit* LQ

- *Minimum quantifiable amount* MQA

# Uncertainty

> *A posteriori* estimates of the uncertainty in an analytical result -
> what is a plausible range of true values for the analyte results that
> are consistent with my measurements?

- Total propagated uncertainty (TPU)

- Combined standard uncertainty (csu)

- Uncertainty

- Limits of the coverage interval

# Outline of Lecture

- Part I: *A priori* characterization of a measurement process

  - Process-specific decision level (DL)

  - Minimum detectable amount (MDA)

  - Minimum quantifiable amout (MQA)

- Part II: *A posteriori* detection decisions

  - Sample-specific decision level (DL)

  - Coverage intervals (csu)

# Methods

- To determine the characteristic limits of an analyte (Pu- 239) in
  urine we will focus on using the methods of

  - Multiagency Radiological Laboratory Analytical Protocols Manual
    (MARLAP)

  - JCGM Evaluation of measurement data: Guide to Uncertainty in
    Measurement (GUM)

- Except for a few slides, we will use reported analytical results
  rather than raw counts

# Understand That ...

- The analytical process must be in statistical control (i.e., all
  variation is random) before it can be characterized or meaningful
  detection decisions can be made

- The terminology in this field is not standardized

- There is no unique solution to process characterization or detection
  decisions that is universally applicable to all situations

> Part I:
>
> *a priori* Characterization of a Measurement Process

# Process Characterization

- To decide if an analytical process is suitable for a particular
  application we need to characterize its ability to

  - Detect analyte

  - Quantify analyte

- This *a priori* characterization begins with how the measurement
  process responds when there is no analyte present in the sample

## Blank Distribution

- A *blank sample* contains no *analyte*

- As a result of random processes, we will get a range of results when
  we measure the amount of analyte in blank samples

- We want to characterize this variability in individual results when
  analyzing blanks

- To illustrate, let's look at the results for 200 urine blanks that
  were analyzed using the standard process for Pu- 239

> Pu-239 in Urine (mBq/
>
> Blanks
>
> 50
>
> 100
>
> Sample
>
> 150
>
> 200
>
> 15
>
> -0.3 -0.1 0.1 0.3
>
> 0

- These urine blanks were analyzed exactly like "real" urine samples,
  and were counted on a number of different detectors, processed by a
  number of different technicians, had a variety of chemical recoveries,
  etc.

- In other words, these blanks reflect the variability that is inherent
  in the entire measurement process of real urine samples

Empirical Cumulative Distribution

- When we order the results from smallest to largest we are calculating
  the *order statistics* of the sample

> -- For example, the minimum value is the first order statistic

- The *cumulative fraction fi* (or cumulative probability) for the *ith*
  result is given by

*fi* =

*i*

> 200

- A plot of the order statistics versus the cumulative fraction gives
  the *empirical cumulative distribution*

## ECD Plot

> Pu-239 in Urine (mB
>
> -0.1
>
> 0.1
>
> 0.3
>
> N = 200
>
> 0.0 0.2 0.4 0.6 0.8 1.0
>
> Cumulative Fraction
>
> -0.3

# Normal Probability Plot

- ![](media/image7.png){width="3.2604155730533684in"
  height="3.4791655730533684in"}Change scale on the X axis from
  cumulative probability to standard normal quantiles

- Fit a line to the data to estimate the slope and intercept

> Cumulative Probability
>
> Pu-239 in Urine (mBq/
>
> 0.01 0.05 0.1 0.2 0.3 0.5 0.7 0.8 0.9 0.95 0.99
>
> 0.2
>
> intercept = -0.0025
>
> 0.1
>
> slope = 0.0931
>
> 0.0
>
> *X* = [1]{.underline} *n x*

∑

*i*

> *n i*=1
>
> = −0.0025

*s* = [1]{.underline} *^n^*

> -0.2
>
> -0.1

∑

*n* −1 ~*i*=1~

> ( *xi*
>
> − *X* )2
>
> = 0.0927
>
> -2 -1 0 1 2

# All for What?

- We now know that the blanks are, for all intents and purposes,
  normally distributed because the data in the probability plot are fit
  well with a straight line

  - This is useful information!

- The parameters of the normal distribution can be estimated from the
  slope and intercept of the regression line or with the usual
  estimators

# Normal PDF

> Probability Density
>
> 1
>
> 2
>
> 3
>
> 4
>
> *f* (*x*) = *σ*

1

> 2*π* exp −



( *x* − *μ* )2 

> 
>
> 2*σ* 2
>
> 
>
> 
>
> 
>
> *σ*ˆ = *s* = 0.093
>
> *μ*ˆ = *X* = 0
>
> -0.5 0.0 0.5 1.0 1.5
>
> Pu-239 in Urine (mBq/L)
>
> 0

# The Good Part

- We now have a PDF for blanks that allows us to calculate the
  probability of observing a blank containing Pu-239 above (or below) a
  specified level

- Thus, we can calculate the level of Pu-239 in the next blank analyzed
  that is "extreme" enough to make us think that it is not actually a
  blank

- This *extreme level* will be formally established using a [null
  hypothesis test (NHT)]{.underline}

## Specifics of the NHT

- Null hypothesis

  - There is no analyte in the sample, H~0~: C=0

- Alternate Hypothesis

  - There is analyte in the sample, Ha: C\>0

- Test Statistic

  - The concentration C of analyte in the sample

- Rejection Region

  - Levels of analyte that will cause us to reject the null hypothesis
    (more details in a bit)

> ![](media/image13.png){width="2.215696631671041in"
> height="0.3674989063867017in"}
>
> **Analyte No Analyte**

+-----------------------------------+-----------------------------------+
| > **Correct**                     | > **Incorrect**                   |
| >                                 | >                                 |
| > ***sensitivity***               | > ***false negative***            |
+:=================================:+===================================+
| > **Incorrect** *false positive*  | > **Correct**                     |
| > p = α                           | >                                 |
|                                   | > ***specificity***               |
+-----------------------------------+-----------------------------------+

> ![](media/image14.png){width="0.4759022309711286in"
> height="1.2014304461942258in"}**Analyte**
>
> **No Analyte**

- Type I Error

<!-- -->

- You conclude that there is analyte present when in fact there is none

- False Positive

# Null Hypothesis Test

- This is called a [one-sided]{.underline} NHT because we are only
  concerned with extreme results that are above zero

- The NHT can be performed with an [interval]{.underline} or a [critical
  value]{.underline}

- Both approaches are entirely equivalent ways of performing this test

# Statistical Intervals

- Confidence interval

  - Describes the probability that a random interval will contain a
    fixed parameter

- Prediction interval

  - Describes the probability that the next random sample will be within
    a fixed interval

95% One-Sided Prediction Interval

> Probability Density
>
> *μ*ˆ +1.645*σ*ˆ
>
> 3
>
> 4
>
> 95% Prediction Interval (−∞, 0.1530)
>
> 2
>
> Probability of 0.95
>
> α = 1 -- 0.95 = 0.05
>
> 1
>
> Probability of α = 0.05
>
> 0
>
> -0.5 0.0 0.5 1.0 1.5

# One Sided Interval

- If we are not concerned with the unknown sample containing less Pu-239
  than the blanks, we can focus on the upper prediction limit

- In this case, if we analyze an unknown sample and the concentration of
  Pu-239 is above the 95% prediction interval we can claim, with a
  probability of α = 0.05 of being wrong, that the sample is not a blank

  - The sample contains Pu-239 above the level found in the blanks

- The significance level α = 0.05 is the false positive rate

# Critical Value

- Another way of looking at this is to say that there is a 5%
  probability that the next single blank we analyze will have a Pu-239
  concentration greater than 0.1530 mBq/L

  - The 0.1530 mBq/L is the [critical value]{.underline}

- If we analyze an unknown sample and the concentration of Pu-239 is
  equal to or greater than the critical value we can claim, with a
  probability α = 0.05 of being wrong, that the sample is not a blank

  - The sample contains Pu-239 above the level found in blanks

- The significance level α = 0.05 is the false positive rate

## Critical Value

> Probability Density
>
> 4
>
> Probability of 0.95
>
> α = 1 -- 0.95 = 0.05
>
> (1.645)(0.093) = 0.15 mBq/L

α= 0.05

> 1
>
> 2
>
> 3
>
> -0.5 0.0 0.5 1.0 1.5
>
> 0
>
> Pu-239 in Urine (mBq/L)

# Selecting Alpha

- The significance level α represents the positive rate under the null
  (i.e., the *false positive rate*) and it is chosen by the subject
  matter expert (you), not the statistician

- The choice of α is based on the cost of a false positive, and as we
  shall see, it is tied to the false negative rate

- Typically, α = 0.05 or α = 0.01 are chosen based on convention

# Decision Level

- In radiobioassay, the critical value is often called the [decision
  level]{.underline} (DL) per ANSI N13.30-2011

  - *Decision Level* (DL): The number of counts measured or final
    instrument measurement of a quantity of analyte at or above which a
    decision is made that the analyte is definitely present

  - "definitely present", which is somewhat ambiguous, means that the
    analyte is deemed to be present with a given probability of being
    wrong

- Characteristic limits like the DL can be based on either

  - The [signal]{.underline} (e.g., net counts)

  - The [reported result]{.underline} (e.g., the reported mBq/L)

# Types of Decision Levels

- We want to differentiate between

  - A process specific or *a priori* DL (being discussed now), which is
    defined for a process and may or may not be applicable to a specific
    sample to make a detection decision

  - A sample specific or *a posteriori* DL (discussed later) is defined
    and applied to a specific sample to make a detection decision

# Embellishments

- What we have just done is somewhat of a simplification because we are
  assuming that we [know]{.underline} the mean and standard deviation of
  the population (we are estimating them from a sample of n=200 blanks)

- A small number of blank samples (i.e., n=10) warrant refinements in
  the calculation that make the prediction interval wider and hence the
  DL larger

# What is a Detect?

- In most derivations of DL using continuous distributions like the
  normal, a detect is

> *P* ( *X* ≥ *DL*) = *P* ( *X* \> *DL*) = *α*
>
> because *P(X = DL) = 0*

- In derivations that use discrete distributions like the Poisson and
  cases were X and DL are given in 1 or 2 significant digits this is not
  necessarily true and a false positive rate of exactly α may not be
  achievable

# Limitation of DL

- The DL is derived under the assumption (the null hypothesis) that
  there is no analyte present

- Therefore, the DL can not tell us anything about the risk of deciding
  that analyte is [not]{.underline} present when indeed it is (a [false
  negative]{.underline})

- Controlling the risk of a false negative is addressed next

> ![](media/image17.png){width="2.2219870953630796in" height="0.375in"}
>
> **Analyte No Analyte**

+-----------------------------------+-----------------------------------+
| > **Correct**                     | > **Incorrect** *false negative*  |
| >                                 | > p = β                           |
| > ***sensitivity***               |                                   |
+:=================================:+===================================+
| > **Incorrect** *false positive*  | > **Correct**                     |
| > p = α                           | >                                 |
|                                   | > ***specificity***               |
+-----------------------------------+-----------------------------------+

> ![](media/image18.png){width="0.4759022309711286in"
> height="1.2014304461942258in"}**Analyte**
>
> **No Analyte**

- Type II Error

  - You conclude that there is no analyte present when in fact there is

  - False negative

# MDA

- The probability of a false negative is a function of the amount of
  analyte in the sample

- In this section we will derive a quantity of analyte in a sample that
  has a high probability of being detected, i.e., a high probability of
  giving an analytical result above the decision level

- This quantity goes by a number of different names, but is usually
  referred to as the [Minimum]{.underline} [Detectable
  Amount]{.underline} (MDA) in radiobioassay

# Spikes

- Samples containing a known amount of analyte are referred to as
  *spikes*

- To begin, we are going to analyze 200 urine spikes that contain a
  level of Pu-239 that is in the general ballpark of the MDA (0.67
  mBq/L)

- These spikes were counted on a number of different detectors,
  processed by a number of different technicians, had a variety of
  chemical recoveries, etc.

## ECD of Spikes

> Pu-239 in Urine (mBq/
>
> N = 200
>
> 1.0
>
> 0.67 mBq/L
>
> 0.5

DL = 0.15 mBq/L

> 0.0
>
> p = 0
>
> 0.0 0.2 0.4 0.6 0.8 1.0
>
> Cumulative Probability
>
> Pu-239 in Urine (mBq/
>
> 0.01 0.05 0.1 0.2 0.3 0.5 0.7 0.8 0.9 0.95 0.99
>
> 1.2
>
> intercept = 0.652
>
> 1.0
>
> slope = 0.179
>
> 0.6
>
> 0.8
>
> *X* = [1]{.underline} *n x*

∑

*i*

*n i*=1

> = 0.652

*s* = [1]{.underline} *^n^*

> 0.2
>
> 0.4

∑

*n* −1 ~*i*=1~

> ( *xi*
>
> − *X* )2
>
> = 0.1778
>
> -2 -1 0 1 2

Spike and Blank Distributions

> Probability Density
>
> 4
>
> Note that the distribution widens (the standard deviation increases)
> as the concentration increases
>
> 0.67 mBq/L
>
> 1
>
> 2
>
> 3
>
> -0.5 0.0 0.5 1.0 1.5
>
> 0

False Negative Rate

> Probability Density
>
> 4

α= 0.05

> 3

0.67 m

> 2
>
> α= 0.0026
>
> 1
>
> 0.0 0.1 0.2 0.3 0.4 0.5 0.6 0.7
>
> 0
>
> ![](media/image22.png){width="2.2116951006124235in" height="0.375in"}
>
> **Analyte No Analyte**

+-------------+------------------+-------------+-----------------------------------+
|             | > **Correct      |             | > **Incorrect** *false negative*  |
|             | > *Sensitivity*  |             | > p = β                           |
|             | > p = 1 - β**    |             |                                   |
+:===========:+:================:+:===========:+===================================+
| > **Incorrect** *false positive* p = α       | > **Correct**                     |
|                                              | >                                 |
|                                              | > ***specificity***               |
+----------------------------------------------+-----------------------------------+

> ![](media/image23.png){width="0.4759022309711286in"
> height="1.2014304461942258in"}**Analyte**
>
> **No Analyte**

- Power of a Test = Sensitivity

> -- Probability that you correctly conclude that there [is]{.underline}
> analyte present

## Power

> Probability Density
>
> 4

1 α α= 0.9974

> 3

0.67 m

> 1
>
> 2
>
> 0.0 0.1 0.2 0.3 0.4 0.5 0.6 0.7
>
> 0

## Things that Determine Power

- Size of the effect

  - How far above background is the true amount of analyte in the
    sample?

- The standard deviation of the blank and spike distributions

  - Large standard deviation gives low power

- The α and β selected

  - In the long run, how often can we afford to be wrong?

# HPS N13.30-2011 MDA

- *Minimum Detectable Amount (MDA): The smallest amount (activity or
  mass) of an analyte in a sample that will be detected with a
  probability β of non-detection (Type II error) while accepting a
  probability α of erroneously deciding that a positive (non-zero)
  quantity of analyte is present in an appropriate blank sample (Type I
  error).*

> Minimum Detectable Amount

- The MDA is

  - the amount of analyte in a sample that would produce results below
    the DL a fraction β = 0.05 of the time over the long run

  - the amount of analyte in the sample that provides a *statistical
    power* equal to 1 -- β = 0.95

  - used to characterize the detection capabilities of the
    [process]{.underline}

# Path Forward

- When there is 0.67 mBq/L of Pu-239 in the sample we have a false
  negative rate of

> β = 0.0026

- We would like to find the concentration of Pu- 239 in a sample that
  has a false negative rate

> β = 0.05

- We know right off the bat that the MDA is less than 0.67 mBq/L

## Calculating the MDA

- Thus, we want to find the concentration of Pu where α = β = 0.05

- The only trick here is to define a function that describes how the
  variance or standard deviation changes as a function of the
  concentration

> -- You can do this empirically or theoretically

# Variance Function

- The variance function (or standard deviation function) can be
  determined

  - empirically by measuring replicate samples at a range of analyte
    levels and fitting a model to the sample variances (*top down*)

  - theoretically by performing error propagation on the measured
    analyte (*bottom up*)

# Top-Down Standard Deviation

- In a top-down estimate of variance we estimate the variance for at
  least two concentrations of analyte using replicate samples

  - Blanks

  - Spikes in the neighborhood of MDA

- Obtain the variance function from a regression of variance on true
  concentration

## Top Down Variance

> Observed Variance
>
> 0.040
>
> Spikes
>
> 0.030
>
> Blanks
>
> 0.010
>
> 0.020
>
> *s*^2^ ( *x*)
>
> = 0.03159x + 0.008603

## Top Down Standard Deviation

> 0.20
>
> 0.25

*s* ( *x*) =

> Observed Standard De
>
> 0.05
>
> 0.10
>
> 0.15
>
> 0.03159x + 0.008603

## Bottom-Up Standard Deviation

- To derive the bottom-up standard deviation function, let's use the
  Poisson/Normal approximate solution to the two-count problem

- First define the following counts:

  - Background counts Cb - counts from detector alone

  - Sample counts Cs - background counts plus any counts from
    radioactivity in sample

  - Net counts Cnet - sample counts minus the background counts

> Poisson/Normal Approach
>
> This is the calculated net count This is the true net count
>
> *Cnet*
>
> = *Cs*
>
> − *Cb*
>
> = (*Cnet*′

- *Cb*′

> ) − *Cb*
>
> These are two different realizations of the background
>
> *Cnet*
>
> = *Cs*
>
> − *Cb*
>
> = (*Cnet*′

- *Cb*′

> ) − *Cb*
>
> *s*^2^ = *s*^2^ ′ + *s*^2^ + *s*^2^
>
> *net net b*′ *b*
>
> *s*^2^ = *C* ′ + *C* ′ + *C s*^2^ = *C* + 2*C*

*net net b b*

> Use Poisson statistics to estimate variance of the net counts and make
> appropriate substitutions
>
> *net net b*

# Conversion to Activity

> *k* = *TREVA* = (1350 min)(0.8)(0.4)(1*liter*)(1)
>
> *k* = 25.92

####  *liter* mBq

> *Conc* = *Cnet mBq*

#### *k liter*

> *s*^2^ = *C* + 2*C*
>
> *net net b*
>
> *s*^2^ = *kConc* + 2*C*
>
> *net b*
>
> *snet* =
>
> *kConc* + 2*Cb*
>
> *s* (*Conc*) =
>
> *snet* = 1

*k k*

> *kConc* + 2*Cb*
>
> *Conc* + 2*Cb*
>
> *k*
>
> *k* 2
>
> *s* (*Conc*) =
>
> *s* (*Conc*) =
>
> *Conc* + 2*Cb*
>
> *k*
>
> *k* 2
>
> 0.03858*Conc* + 0.002977*Cb*
>
> Cb=3
>
> 
>
> *s*  *Conc*

=

> *mBq*

##### *liter*

> 
>
> 
>
> *mBq*

##### *liter*

>  

*s*  *Conc mBq*  =





*liter* 



0.03858*Conc* + 0.008931 *mBq*

*liter*

## Bottom Up Standard Deviation

> Standard Deviation
>
> 0.15
>
> 0.25

*s* ( *x*) =

0.03858x + 0.008931

> 0.0 0.2 0.4 0.6 0.8 1.0
>
> Pu-239 in Urine (mBq/L)
>
> 0.05

# Variance Functions

- These are examples of simple top-down and bottom-up variance functions

- In practice the calculations can be much more complex, e.g.

  - ISO 11843-2 regression using GLS

  - Full-blown GUM error analysis

- We will use the simple bottom-up variance function in this lecture

## MDA Calculation

> 0.15

*β* ( *x*) =

> Probability
>
> 0.10
>
> *Fx* (*DL*, *x*, *s* ( *x*))
>
> Cumulative normal distribution function
>
> *β* ( *x*) = *α*
>
> The value of X at which
>
> β(X) equals α is the MDA
>
> *α* = 0.05
>
> 0.00
>
> 0.05
>
> 0.3 0.4 0.5 0.6 0.7

# Solution to β(x)=α

> *CMDA CMDA*
>
> 2*Cb*
>
> = 1.645*sb*

### = 1.645

> 2*Cb*

+1.645*sMDA*

### +1.645

> *CMDA* + 2*Cb*
>
> *CMDA*
>
> *Cb*
>
> 2.71 is rounded to 3 in some guidance

###  = (2)(1.645)

> +1.645^2^
>
> *CMDA*

###  = 4.65

> \+ 2.71
>
> MDA Animation

*CMDA*

> = 4.65
>
> \+ 2.71

*CMDA*

> = 4.65
>
> \+ 2.71

*CMDA*

> 3
>
> = 10.764
>
> MDA=
>
> *CMDA*
>
> = 0.42
>
> *mBq*
>
> *k liter*
>
> *Cb*
>
> 0.95 long-run probability of correctly rejecting the null hypothesis
> if sample contains 0.42 mBq/L of Pu-239
>
> Conc = 0.42 mBq Power = 0.95
>
> Probability Density
>
> 3
>
> 4
>
> MDA
>
> 1
>
> 2
>
> -0.5 0.0 0.5 1.0 1.5
>
> 0
>
> Pu-239 in Urine (mBq/L)

# How to Use the MDA

- The MDA is used to help decide whether or not a given analytical
  method is suitable for a particular purpose

- For example, the MDA is one factor used to calculate the minimum
  detectable dose (MDD) for a monitoring program, which is compared to
  the USDOE 100 mrem CED monitoring threshold

## How [Not]{.underline} To Use The MDA

- The MDA characterizes the detection capability of a process

- The MDA should not be compared to a sample result to decide if the
  sample contains analyte above background

- Therefore, avoid saying that a result is "less than the MDA"

# Misuse of MDA

- A common error is using the MDA to make *a posteriori* detection
  decisions

- ANSI/HPS N13.30-2011 is pretty clear about this:

  - *The decision level shall be used to judge whether a net result has
    a statistically significant difference from the expected background
    result. The MDA shall not be used for this purpose.*

- What is the real problem with using the MDA as the DL?

> What False Positive Rate Do You Want?
>
> Probability Density
>
> 4
>
> 1.645σ
>
> DL α = 5.56E-6

MDA

> α = 0.05
>
> 1
>
> 2
>
> 3
>
> 4.394σ
>
> 0.0 0.1 0.2 0.3 0.4
>
> 0

## How Much Proof Do You Need?

- If you use the DL for a detection decision you are requiring a 1.645σ
  signal before you claim you have detected analyte -- A false positive
  every 20 samples, (1/ α) on the average

- If you use the MDA for a detection decision you are requiring a 4.4σ
  signal before you claim you have detected analyte

  - A false positive every 184,756 samples, on the average

- In the search for the Higgs boson, the physicists at CERN required a
  5σ signal before they claimed they had detected the "God Particle"

  - A false positive every 3,488,556 events, on the average

# The Fix

- The misuse of the DL and MDA has been endemic in health physics for
  over 50 years and continues to this day

- These problems can be avoided if we

  - Use statistically based characteristic limits

  - Properly state our design α and β

  - Verify the α and β actually achieved

## Multiple Comparisons: Recounts

- The MDA is often derived as just discussed with specified values of α
  and β based on a single count, but in the actual analytical process
  positive results are recounted

- Such recounts impact the [family-wise]{.underline} error rates (false
  positive and false negative rates) associated with the DL and MDA

- Let's take a look at what a typical *Pennant Rule*

> does to the family-wise error rates

# Pennant Rule

- In a *best two out of three* Pennant Rule, one counts the sample, and

  - If the sample is positive, it is recounted

  - If the recount is positive, the sample is deemed to contain analyte

  - If the recount is negative, the sample is recounted again

  - If the second recount is positive, the sample is deemed to contain
    analyte

- The *family-wise error rates* can be calculated knowing the error
  rates for each step and the recount scheme

> No Analyte False Positive Rate

✹

> Analyte at MDA False Negative Rate
>
> *α* = 0.05

0.05

\+

0.05

0.05

\-

❶

❸

\-

\+

0.05

0.95

❷

\-

> *β* = 0.05

0.05

> \+
>
> ❶
>
> \-
>
> ❷

\-

> 0.95
>
> 0.05
>
> ❸ +
>
> ✹ ✹ ✹
>
> 0.95
>
> 0.05^2^
>
> \+ (0.05)(0.95)(0.05) = 0.004875
>
> 0.05 + (0.95)(0.05)(0.05) = 0.05238

# Truth in Advertising

- When the MDA is reported the lab should

  - specify whether or not positives are recounted, and if they are,
    specify how they are recounted

  - report the family-wise error rates for the counting scheme that is
    being used

- Consumers beware, because this may not be clearly specified in
  practice

> Selecting Error Rates for DL/MDA

- There is no law that says you have to select

> a false detect/non-detect rates of 0.05 for your detection decisions

- Your choice should be based on convention and the cost of making Type
  I & II errors

- However, you should clearly state what false detect rate you are using
  and it should describe the false detect rate for the entire analytical
  process

> -- Family-wise error rate

## Cost of False Detects

- The *derived action level* for radionuclides like Pu, Am, and Cm
  measured by alpha spec in urine usually coincides with the detection
  level

- I have estimated (a SWAG) the *monetary* cost of a false detect urine
  result for one of these analytes can easily be on the order of
  \$10,000

  - What is the billing rate for your vice president?

- For this reason, we would like to use an analytical method that has a
  false detect rate of less than 5% for these analytes

# Multiple Comparisons: Analyses

- ![\_1_0781EF140781EB58006D7A9F852571E1](media/image37.png){width="1.8471587926509185in"
  height="2.9972222222222222in"}Perform analyses on a urine sample for
  four analytes

> -- Pu-238 & Pu-239/240
>
> -- Am-241 & Cm-244

- Each analyte has a 2.5% false detect rate (k=1.96)

- What is the false detect rate for the [sample]{.underline}?

> Repeat 107 times and tally the number of times there are

- 4 detects

- 3 detects

- 2 detects

- 1 detects

- 0 detects

> Cm-244
>
> Sample positive if uniform random number is greater than 0.975
>
> Am-241
>
> Sample positive if uniform random number is greater than 0.975

Pu-239

Sample positive if uniform random number is greater than 0.975

> Pu-238
>
> Sample positive if uniform random number is greater than 0.975
>
> Monte Carlo simulation where the probability of a false detect is
> 0.025 per analysis for each of the 4 analyses
>
> What is the false detect rate for the sample?
>
> Fraction of Time
>
> 0.4
>
> 0.6
>
> 0.8
>
> 1.0

0.9035155

0.0928528

0.0035704 0.0000607 0.00000

> In a Monte-Carlo simulation, \~9.6% of the time one or more of the
> four analytes were detected
>
> The [family-wise]{.underline} false detect rate is \~9.6%
>
> 0 1 2 3 4
>
> 0.0
>
> 0.2
>
> Family-wise Error Correction Methods

- If you perform a statistical test multiple times on the same data, the
  false positive and false negative rates will change from those stated
  for the test

- The error rates of the multiple tests are referred to as the
  *family-wise* error rates

- The family-wise error rates can be calculated by a variety of methods
  including

  - Bonferroni

  - Šidák

  - Benjamini--Hochberg

> *α* 2 Probability of getting a false detect for one nuclide
>
> (1− *α*![](media/image42.png){width="0.1355194663167104in"
> height="0.38450021872265966in"}2) Probability of [not]{.underline}
> getting a false detect for one nuclide
>
> (1− *α*![](media/image43.png){width="0.1355194663167104in"
> height="0.38450021872265966in"}2)4 Probability of [not]{.underline}
> getting a false detect for 4 nuclides
>
> 1− (1− *α*![](media/image42.png){width="0.1355194663167104in"
> height="0.38450021872265966in"}2)4 Probability of getting [at least
> one]{.underline} false detect for 4 nuclides
>
> 1− (1− *α*![](media/image42.png){width="0.1355194663167104in"
> height="0.38450021872265966in"}2)4 = 0.025 Probability 0.025 of
> getting [at least one]{.underline} false detect for 4 nuclides
>
> *α* 2 = 0.006308927
>
> k = qnorm(1− *α*![](media/image42.png){width="0.1355194663167104in"
> height="0.38450021872265966in"}2) = 2.494377
>
> **Šidák Correction**

84

> 0.0
>
> 0.2
>
> 0.4
>
> 0.9749670
>
> In a Monte-Carlo simulation, \~2.5% of the time one or more of the
> four analytes were detected with the Šidák correction (detect rate of
> 0.63% per analysis)
>
> The [family-wise]{.underline} false detect rate is \~2.5%
>
> Fraction of Time
>
> 0.6
>
> 0.8
>
> 1.0

+-------+---+---------------+---------------------------+--------------+
|       |   | > 0.02480     | > 28 0.0002292            | > 0.000001   |
+=======+===+===============+:=========================:+==============+
| > 0   |   | > 1           | 2                         | > 3          |
+-------+---+---------------+---------------------------+--------------+

# Šidák Correction

- To keep the sample-specific (family-wise) false detect rate to 2.5%,
  we need have a nuclide-specific false detect rate of 0.63%

- To get this nuclide-specific false detect rate, use 2.494σ instead of
  1.960σ

- You need to perform this correction to the expansion factor when you
  specify the analyses you plan to perform on a sample (not after you
  run the sample)

- The false detect rate you advertise for the analysis should be the
  family-wise false detect rate

# Sample-Specific MDA

- An MDA calculated for a sample after the sample is analyzed is called
  a [sample-specific MDA]{.underline} or *[a posteriori]{.underline}*
  MDA

- In statistics, the sample-specific MDA would be referred to as a
  post-hoc power analysis

- The use of a sample-specific MDA is frowned on by MARLAP because

  - of the high probability of it being misused to make detection
    decisions

  - it provides no additional information about the result beyond what
    is given in the point estimate and uncertainty

# Detection vs Quantification

- The DL and MDA address our ability to detect an analyte

- Although we stand a good chance of [detecting]{.underline} the analyte
  at the MDA, our ability to precisely [quantify]{.underline} it at that
  level is poor

- So, next we want to define a level of analyte at which we can quantify
  it with acceptable precision

# Minimum Quantifiable Amount

- The ratio of the csu to the result is called the relative standard
  deviation (RSD) or coefficient of variation (CV)

- The amount of analyte that a process can measure with an RSD of 10% is
  referred to as the minimum quantifiable amount (MQA) or Minimum
  Quantifiable Concentration (MQC) for that process

- The MQA is relevant when we are more concerned with our ability to
  quantify the analyte than we are with our ability to detect it

## Relative Standard Deviation

> Relative Standard De
>
> 0
>
> 2
>
> 4
>
> 6
>
> 8
>
> 10
>
> *sr*

( )

*x* =

[*s*(*x*)]{.underline} *x*

MQA Animation

> *x* \> 0
>
> 0.0 0.2 0.4 0.6 0.8 1.0

![A picture containing text, diagram, plot, line Description
automatically generated](media/image44.jpeg){width="9.383665791776028in"
height="5.63in"}

# Application of MQA

- Draft Regulatory Guide DG-8051, March 2012

  - Proposed revision of Regulatory Guide 8.22,

> [Bioassay at Uranium Mills]{.underline}

- *The uranium urinalyses sensitivity and detection shall be achieved at
  a minimum quantifiable concentration (MQC) of less than 15 μg/L.*

<!-- -->

- Not in final 2014 version of reg guide. I have not seen MQC mentioned
  since

> Part II:
>
> *a posteriori* (sample-specific) Detection Decisions

*a priori* Decisions

- In the previous section we developed a process- specific DL to use in
  the derivation of a process- specific MDA

- Both are *a priori* characteristic limits, and they give us an idea of
  how our measurement process will respond to future samples containing
  various amounts of analyte

> *a posteriori* Decisions

- Now assume that we have analyzed a sample and have a point estimate of
  the quantity of analyte in the sample

- We want to know if this result is significantly greater than zero

  - Does the sample contain the analyte?

- This is an *a posteriori* detection decision

> Is the measured Pu-239 in the sample far enough above 0 for us to
> conclude that the sample contains Pu-239?

# Detection Decision

- In the *a posteriori* detection decision we define the *distribution
  of the blank* and perform a NHT to decide if the *point estimate of
  the result* is statistically greater than zero (use DL)

- The general idea of the *a posteriori* test is similar to the *a
  priori* test, but the DL is tailored to the result in question

Critical Value (DL)

> Not Detected

*DL* = 0.7

Result = 0.55

> Probability of α = 0.05
>
> Probability of 1- α = 0.95

*A Posteriori* DL

- The standard deviation of the background s(0) in the *a posteriori* DL
  calculation

  - can be the s(0) from the *a priori* calculations, or more typically

  - an s(0) that incorporates sample specific information (when it is
    available)

- In this example, s(0) is based on the specific alpha counter on which
  the sample was counted and sample specific parameters (e.g., chemical
  recovery)

# Estimation

- The result and its associated uncertainty are our best estimate of the
  quantity of analyte in the sample

  - Referred to as an *interval estimate*

- Once we have the interval estimate of the true quantity, the
  distribution of the background is somewhat irrelevant because
  everything we know about the result is incorporated into its interval
  estimate

# Statistical Intervals

- Confidence interval (frequentist)

  - Describes the probability that a random interval will contain a
    fixed parameter

- Credible interval (Bayes)

  - Describes the probability that a random parameter will be in a fixed
    interval

- Coverage interval (GUM)

  - Calculated like a confidence interval and interpreted like a
    credible interval (state of knowledge)

# Estimation vs Testing

- Another way to perform the detection decision is to construct a
  coverage interval for the result using its reported GUM *combined
  standard uncertainty*

- If zero is less than the coverage interval, we conclude that zero is
  not a plausible value for the measured activity and declare a detect

# GUM

- JCGM 100, *Guide to the Expression of Uncertainty in Measurement*

  - provides guidance on calculating and reporting the uncertainty in a
    measurement

  - referred to as the "GUM"

  - ISO 1995 GUM with minor corrections

- JCGM 104, *Evaluation of Measurement Data -- An Introduction to the
  "Guide to the Expression of Uncertainty in Measurement"*

  - Concise summary of the GUM

> Functional Relationship

(*rg*

=

> *C*

- *rb* )

> ![](media/image47.png){width="4.042162073490814in"
> height="4.555975503062117in"}*k* ⋅ *E* ⋅*V* ⋅ *R* ⋅ *A*

# Uncertainty

- *Combined standard uncertainty* (csu) aka *total propagated
  uncertainty* (TPU) based on the GUM is supplied by the lab

 ∂*C* 

2

>  ∂*C* 2
>
>  ∂*C* 2
>
> *u* (*C*)^2^

*c*

> =  ∂*r* 
>
> *u*(*rg* )
>
> \+  ∂*r* 
>
> *u*(*rs* )
>
> \+  ∂*r* 
>
> *u*(*rb* ) +

 *g* 

2

2

2

>  *s*   *b* 

 ∂*C* 2

>  ∂*C* 2
>
>  ∂*C* 2
>
>  ∂*C* 2
>
>   *u*(*E*)^2^
>
> \+  
>
> *u*(*V* )^2^
>
> \+  
>
> *u*(*R*)^2^
>
> \+  
>
> *u*( *A*)^2^

 ∂*E*

>   ∂*V*
>
>   ∂*R*  
>
> ∂*A* 

# Reported Results

- The analytical lab should give you results and uncertainties based on
  the GUM, which includes a clear explanation of what the uncertainty
  includes and how it is calculated

![](media/image48.jpeg){width="8.496622922134733in"
height="1.4998950131233595in"}

95% Two-Sided Coverage Interval

> Not Detected
>
> 95% Coverage Interval
>
> (-0.0543,1.15)
>
> Probability of α/2 = 0.025
>
> Probability of 0.95

90% Two-Sided Coverage Interval

> Detected
>
> 90% Coverage Interval
>
> (0.0428,1.06)
>
> Probability of α/2 = 0.05
>
> Probability of 0.9

## Coverage Factor

- The combined standard uncertainty is multiplied by a [coverage
  factor]{.underline} *k* to create a two-sided *expanded coverage
  interval*

  - k = 1.645 for probability of 0.05 in each tail (90% interval)

  - k = 1.960 for probability of 0.025 in each tail (95% interval)

  - k = 2.326 for probability of 0.01 in each tail (98% interval)

# P-Value

- An alternative to specifying the coverage factor is to report the
  p-value

> -- Number of csu a result of zero is below the point estimate,
> expressed as the probability of seeing a value of the result at least
> as extreme as zero

- Compare p-value to the desired significance level to make the
  detection decision

P-Value

> Not Detected at 2.5% significance level
>
> Detected at 5% significance level

## DL Versus CI

- We feel that a [two-sided coverage interval]{.underline} (using the
  coverage factor of your choice) should be used for the *a posteriori*
  detection decision instead of a decision level because

  - Sample coverage intervals are more informative and useful than
    decision levels based on backgrounds

  - You are less likely to confuse a coverage interval with an *a
    priori*

> DL or MDA

- The guidance on how to construct coverage intervals is more consistent
  than the guidance on how to construct decision levels

- Real-life complications (like recounts of detects) are easier to
  handle with coverage intervals

## Summary of Procedure

- Get point estimate and combined standard uncertainty for the analyte
  from the lab report

> -- Understand as best you can what is included in the csu

- Decide on coverage factor and calculate the two-sided coverage
  interval

- If the coverage interval is greater than zero, then the sample
  contains analyte

- If zero is in the coverage interval (or possibly to the right of the
  coverage interval), then the sample does not contain analyte (more on
  this in a minute)

# Examples

- To illustrate how coverage intervals are used in practice, we will
  make detection decisions for 6 analyses using two-sided 90% coverage
  intervals

- These analyses were performed on real (unknown) fecal samples by a
  reputable lab

> Am-241 and Pu-239 Fecal Bioassay by Alpha-Spec
>
> Activity (mBq)
>
> -1.0
>
> 0.0
>
> 0.5
>
> 1.0
>
> 1.5

48 Pu

17 Am

2 Am

19 Am

49 Am

51 Pu

Point estimate and GUM 90% coverage interval

(k = 1.645)

> The Result and csu were reported by the lab
>
> 90% GUM
>
> coverage interval
>
> Not Detected
>
> 5% upper tail

![A picture containing text, diagram, plot, line Description
automatically generated](media/image59.jpeg){width="8.950471347331584in"
height="5.116969597550306in"}

> Not Detected (barely)

![A picture containing text, diagram, plot, line Description
automatically generated](media/image60.jpeg){width="8.950471347331584in"
height="5.116969597550306in"}

> Detected

![A picture containing text, diagram, line, plot Description
automatically generated](media/image61.jpeg){width="8.950471347331584in"
height="5.116969597550306in"}

> Detected

![A picture containing text, diagram, line, plot Description
automatically generated](media/image62.jpeg){width="8.950471347331584in"
height="5.116969597550306in"}

> Not Detected

# Recounts and Reruns

- It is a common practice to *recount* a sample if it is decided that it
  contains analyte

- If additional aliquots of the sample are available, one might also
  consider *rerunning* the sample

- Guidance on *a posteriori* detection decisions for recounts and reruns
  is scarce, but coverage intervals offer an elegant solution

# SRS IDTBM (sic)

![SRS Figure](media/image63.png){width="6.39885498687664in"
height="3.7275in"}

Example

- Assume we set up an analysis procedure where we analyze the sample and
  reanalyze it (recount or rerun) if the coverage interval is greater
  than zero

> -- The sample is reanalyzed to detect non-statistical glitches in the
> first analysis!

- When the sample is reanalyzed the final interval estimate is the
  weighted mean of the two results and the standard error of weighted
  mean

![A picture containing text, diagram, plot, line Description
automatically generated](media/image64.jpeg){width="8.950471347331584in"
height="5.116969597550306in"}

> Detected

![A diagram of a normal distribution Description automatically generated
with low confidence](media/image65.jpeg){width="8.950471347331584in"
height="5.116969597550306in"}

> Not Detected
>
> Weighted Mean Concentration and Standard Error of the Mean
>
> *C*1 =

###### 0.694

>  *C*1
>
>  *u*2
>
> *C* 
>
> *u*2 

\+ 2

> *u* = 0.283
>
> *Cm* =
>
>  1 2 

######  = 0.525

> 1  1

 *u*2

> 1 
>
> *u*2 

\+

> *C*2 =
>
> *u*2 =

######  0.400

0.243



> *um* =

 1

>  1



> *u*

2

\+

1 −1

> *u*
>
> 2 

2



> 1 2 
>
> = 0.184

![A diagram of a normal distribution Description automatically generated
with low confidence](media/image66.jpeg){width="8.950471347331584in"
height="5.116969597550306in"}

> Detected

# Advice

- Multiple results (recounts or reruns) for a given analyte in a given
  sample should be averaged using a weighted mean and the uncertainty in
  the weighed mean calculated with a weighted standard error of the mean

- The weighted mean and weighted standard error are then used to
  construct the coverage interval that is used to make the final
  detection decision

- The protocol you use for recounts and reruns should be predefined and
  consistently applied

  - Don't decide "on the fly" when to do recounts or reruns

> *The use of the reported sample TPU for the detection decision is the
> recommend approach since it is more sample specific and is easy to
> implement by both the laboratory and the data user. This approach
> avoids much effort and confusion. Therefore, we have dubbed it
> "Utopian Statistics".*
>
> Rucker 2001

# Censoring Data

- Results reported exclusively as "less than the DL" are referred to as

> *censored* data

- According to the IUPAC

  - A result falling below DL, triggering the decision \"not detected\"
    should not be construed as demonstrating analyte absence

  - Reporting such a result as "zero" or as "\<DL" is not recommended;
    the estimated value and its uncertainty should always be reported

- No laboratory should be reporting censored analytical results to the
  end user

- The use of coverage intervals does not logically lead to censoring of
  results

# Practical Significance

- *Statistical significance* (what we have been calculating) is not the
  same as *practical significance* (which is what we really want to
  know)

  - Statistical significance: Is the amount of analyte in the sample
    different than 0?

  - Practical significance: So what? Does the difference (the *effect
    size*) affect decisions and actions that I take?

- Practical significance is a domain-specific decision, not a
  statistical decision

> Same statistical significance (3σ signal) Different practical
> significance
>
> ![PracSig](media/image67.jpeg){width="6.593332239720035in"
> height="4.343907480314961in"}159 mrem CED
>
> 0.009 mrem CED
>
> Absence of Proof is not Proof of Absence

- Zero may be in the coverage interval, i.e., zero is a plausible value
  of the quantity of analyte in the sample, because

  - There is indeed no analyte present in the sample

  - The uncertainty in the result is too large to exclude zero

- We usually don't know which of these is the reason for zero being
  plausible

- This is why, in general, why we can't say that we have demonstrated
  the absence of analyte

> Zero is plausible ...
>
> Probability Density
>
> 3
>
> 4
>
> Probability Density
>
> 4
>
> 5
>
> ... but it is not for the same result with a smaller uncertainty
>
> -0.4 -0.2 0.0 0.2 0.4
>
> 0
>
> 1
>
> 2
>
> 0
>
> 1
>
> 2
>
> 3
>
> Pu-239 in Urine (m
>
> -0.4 -0.2 0.0 0.2 0.4
>
> Pu-239 in Urine (m

# Summary

- There is no unique, best way to calculate characteristic limits that
  applies to all situations

- When characteristic limits are presented, they should always be
  accompanied by a detailed explanation of how they are calculated

> -- What false detect rate are you trying to achieve?

- The process-specific MDA applies to an analytical method and is a
  measure of the statistical power of that method

<!-- -->

- The MDA should not be used to decide if a specific sample contains
  analyte

- The coverage interval based on the GUM *csu* applies to a specific
  result and is used to decide if the sample contains analyte

- Always report the point estimates with associated GUM uncertainties
  and don't censor data with either the DL or MDA (or anything)

- Look at your data and monitor your false detect and false non-detect
  rates to ensure that you are getting what you asked for

# Example

- Let's look at the actual reports from the analytical lab to see how
  coverage intervals are used in practice

> Uncertainty based on net counting uncertainty alone
>
> Uncertainty based on net counting uncertainty

\+

> all other significant
>
> First Count
>
> 0.0134 ±
>
> (0.0027, 0.0241)
>
> 2 × *csu* = 0.0107
>
> 0.0107
>
> \~95% CI
>
> Recount
>
> 2 × *csu* = 0.00919

\~95% CI

> 0.00773 ±
>
> (−0.0015, 0.0169)
>
> 0.00919

Weighted Mean and SEM

> *C* = 0.0134
>
>  *C*1
>
>  *u*2
>
> *C* 
>
> *u*2 

\+ 2

> 1 *C* =
>
>  1 2 
>
> = 0.0101
>
> *u* = 0.0107 / 2
>
> *^m^*  1 1 
>
> 1  *u*2
>
> \+ *u*2 
>
> *C*2 =
>
> *u*2 =
>
> 0.00773

0.00919 / 2

> \~95% CI
>
> (0.00317, 0.01711)
>
> *um* =
>
>  1 2
>
> 
>
> = 0.0035

 1

 *u*1



> \+

2

1 −1

*u*2 

~2~ 
