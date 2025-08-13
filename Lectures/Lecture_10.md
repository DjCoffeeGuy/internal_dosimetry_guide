# Random Thoughts

> ![](media/image1.jpeg){width="3.7307010061242343in"
> height="4.23195428696413in"}4/28/2025

Tom LaBone

> Occupational Interna l Dosimetry Georgia Ins titute of Technology July
> 28 -- Augus t 1, 2025

1

> "It ain\'t what you don\'t know that gets you into trouble. It\'s what
> you know for sure that just ain\'t so."
>
> Mark Twain
>
> "Now they will know why they are afraid of the dark. Now they learn
> why they fear the night."
>
> Thulsa Doom

# Overview

- In the next lecture we are going to dis cuss in detail how to
  calculate intakes by regress ing bioas say data on intake retention
  fractions

- Here I want to offer some random thoughts about problems associated
  with preparing the bioas say data and IRFs for the regress ion analys
  is

  - Uncertainty in in-vivo bioassay (chest counts)

  - The mythical 24-hour urine sample

  - Fecal samples

  - Nasal smears

  - Time of intake

  - Source Term

  - Biokinetic models

# Uncertainty in Chest Counts

- Let's briefly discuss the analytical uncertainty associated with a toy
  chest count for Cs-137

- Before using the chest counts to calculate intake we have to map
  biokinetic compartments to bioassay compartments

# Analytical Uncertainty

- *Guide to the Expression of Uncertainty in Measurement*, ISO/IEC Guide
  98, 1995.

  - referred to as the "GUM"

  - provides guidance on calculating and reporting the uncertainty in a
    measurement

- Quantifying Uncertainty in Analytical Measurement, EURACHEM/CITAC
  Guide CG 4, 2000

  - GUM methodology tailored to radiochemistry

- *Multi-Agency Radiological Laboratory Analytical Protocols Manual*

> (MARLAP), NUREG-1576

- Provides useful guidance on all aspects of analyzing samples

# Cs-137 Chest Counter

> This "chest counter" ...
>
> ...is calibrated with this phantom...

... and is used to count this person

# Measurand

- Measurand

  - a detailed description of a particular quantity that is determined
    by measurement

- The measurand here is taken to be

  - quantity of Cs-137 that is present in a set of [test]{.underline}
    lungs placed in a Livermore chest phantom with a 2 cm thick chest
    wall

  - as determined by a 8x8 inch NaI detector

    - collimated with 3 cm of lead

    - placed in contact with the midline of the chest at the height of
      the arm pits

    - calibrated with a NIST traceable Cs-137 [standard]{.underline}
      lung set

    - having a resolution for the 662 keV gamma of 10%

  - using the Abacos-2k spectrum analysis software with parameters
    specified elsewhere

A

> B
>
> Calibrated with these standard lungs in
>
> this phantom
>
> Now quantify these unknown lungs in the same phantom

# Influence Quantity

- Influence quantity

  - quantity that is not the measurand but affects the result of the
    measurement

  - e.g., the temperature at which the chest counts are made

- Influence quantities are eliminated by incorporating them into the
  definition of the measurand

- Note that it is not possible to eliminate or even identify all
  influence quantities

  - the goal is to account for the ones that significantly impact the
    measurement

# Corrected Result

- The measurement is performed and found to be 3700 Bq

  - this realized quantity, the [corrected result]{.underline}, should
    be viewed as being our best estimate of the measurand rather than
    [the]{.underline} measurand

- The corrected result is not the value of the measurand because of

  - random variation of observations

  - inadequate corrections of systematic effects

  - incomplete knowledge of the physical system

# Accuracy

- Accuracy of measurement

  - closeness of the agreement between the result of a measurement and a
    "true" value of the measurand

- The "true" value of the measurand is the result we might get from
  highly accurate instruments and a completely specified measurand

- The true value of a measurand is not knowable, so the accuracy is not
  knowable

  - accuracy is a qualitative term

# Errors

- The [error]{.underline} in a measurement is defined as

> *error = measured value -- true value*

- Since the true value is unknowable, the error is also unknowable

- Errors can be classified by how they influence the measurement

  - [random]{.underline} and [systematic]{.underline} errors

# Types of Errors

- Random errors result from random effects in the measurement

  - the magnitude and sign of a random error changes from measurement to
    measurement

  - measurements cannot be corrected for random errors

    - ...but random errors can be quantified and reduced

- Systematic errors results from systematic effects in the measurement

  - the magnitude and sign of a systematic error is constant from
    measurement to measurement

  - measurements can be corrected for known systematic errors

    - ...but the correction introduces additional random errors

# Uncertainty

- It is not very useful to say "the test lung set contains 3700 Bq of
  Cs-137 with an unknown error"

- So, let us use a quantity that can be estimated to use in place of
  error - uncertainty

  - *Uncertainty* is a parameter associated with a measurement that
    characterizes the dispersion of values that can reasonably be
    attributed to the measurand

  - The GUM gives a detailed methodology for calculating the uncertainty

# So What is Uncertainty?

- Uncertainty is usually presented as an interval in which we are
  reasonably confident the best value of the measurand lies, consistent
  with presently available knowledge

  - Professional judgment usually plays a large role in the estimation
    of uncertainty

  - Uncertainty as defined in the GUM can be viewed as a formal way for
    the analyst to convey his beliefs to the customer

# Analytical Uncertainty

- According to GUM

  - The reported result is a point estimate of the best estimate of the
    measurand

  - The uncertainty is a "credible" interval around the point estimate

- You should ask for and be given results and uncertainties based on the
  GUM methodology

- You should have an idea of what is included in the analytical
  uncertainty

  - get the uncertainty budget

- In the case of the [unknown]{.underline} lungs, the best estimate of
  the measurand was reported to be (3700 ± 370) Bq

  - the combined standard uncertainty is 370 Bq

> Coverage Interval

Combined standard uncertainty \~ 68% coverage interval

3700

> ± 370
>
> = (3330, 4070)
>
> Expanded uncertainty \~95% coverage interval

### 3700

> ± (2 × 370)

###  = (2960, 4440)

> I am \~95% certain that the true value of the measurand is in the
> interval from 2960 Bq to 4440 Bq
>
> A

B

> Calibrated with these standard lungs in
>
> this phantom
>
> These unknown lungs contain 3700±370 Bq,
>
> combined standard uncertainty

# Bioassay Compartment

- The analytical uncertainty is the uncertainty associated with counting
  the phantom

- Now, assume we do a "chest count" of an individual at t = 10 days
  after an acute exposure and a result of (3700 ± 370) Bq of Cs-137 is
  reported

- The [bioassay compartment]{.underline} is defined to be what the
  detector is seeing when it looks at the person

  - What is the measurand here?

  - Is it the same for the phantom and the person?

  - What is included in the uncertainty?

A

> Calibrated with these standard lungs in
>
> this phantom
>
> This person has a reported [chest]{.underline} burden of 3700±370 Bq,
> combined standard uncertainty

# Uncertainty in Bioassay

- Uncertainties reported with chest counts are often just the analytical
  uncertainty

  - You should check on what is included in the reported uncertainty

- The measurand for the person is usually assumed to be the same as the
  measurand for the phantom, which may be grossly incorrect

  - e.g., Cs-137 in the person is likely to have different distribution
    than the Cs-137 in the phantom

- There are uncertainties in the chest count above and beyond the
  analytical uncertainty

# Mapping Uncertainty

> ICRP 30 Cs-137 Biokinetic Model
>
> How is the 3700 Bq distributed in the model and what is the associated
> uncertainty?

**C2**

**Urine**

**a**

NP

**b**

**S**

**blood**

**c** ~TB~ **d**

**C110**

**SI**

**e**

**f**

**i**

lymph

**ULI**

P

**h**

**g**

**j LLI**

**Feces**

> This person has a reported [chest]{.underline} burden of 3700±1100 Bq,
> combined standard uncertainty
>
> *mchest*
>
> ICRP 30 Cesium-137 Biokinetic Model
>
> (*t* )
>
> = ∑ *mk* (*t*
>
> *k* =*c*

**C2**

**Urine**

**a**

NP

**b**

**S**

**blood**

**c**

TB

**d**

**C110**

**SI**

**e**

**f**

**i**

**ULI**

P

lymph

**h**

**g**

**j LLI**

)

**Feces**

*j*

> NUREG CR/4884 IRF
>
> for Class D 1 μm AMAD Cs-137
>
> *m* (10)
>
> = 8.96 ×10^−7^

# Really Big Intake?

> *M* (10)
>
> = 3700 *Bq*
>
> *m* (10)
>
> = 8.96 ×10^−7^
>
> *I* = 3700 *Bq*
>
> = 4.13×10^9^ *Bq*
>
> 8.96 ×10^−7^

## What is going on here?

TB

**e**

**d**

**f**

**i**

lymph

**ULI**

P

**a**

**blood**

**c**

**g**

**j LLI**

NP

**Feces**

**h**

**C2**

**b**

**SI**

**S**

**C110**

**Urine**

> There is no Cs-137 remaining in the lungs at *t* = 10 days and the
> "chest counter" is seeing some portion of *C110* and *C2* and not just
> the lung biokinetic compartment

# Mapping Error

- At this point we are assuming that the biokinetic model has no
  uncertainty

- However, as a result of associating the chest count result with the
  wrong compartments of the biokinetic model we have generated an
  incorrect intake estimate

- Note that the uncertainty reported for the intake does not accurately
  reflect the enormity of our crime

  - There is a large uncertainty in our uncertainty

- To calculate the intake we need to properly "map" (associate)
  biokinetic compartments to the bioassay compartment

# Reasonable Adjustment

> The DOE bomab phantom has 16970 grams out of 58705 grams in the thorax
> bottle
>
> Thus \~0.289 of the Cs-137 in the systemic whole body is in the view
> of the "chest" counter

*m* (10)

> = 8.96 ×10^−7^
>
> \+ (0.289 × 0.543)

*m* (10)

> = 0.157

*I* = 3700 *Bq*

0.157

> = 23570 *Bq*
>
> Too easy? OK, map these biokinetic and bioassay compartments
>
> ICRP 68 Co-60 Biokinetic Model Compartments
>
> St SI ULI LLI
>
> blood C6 C60 C800 UBC
>
> TAI1 TAI2 TAI3
>
> Tbb1 Tbb2 Tbbseq TBB1 TBB2
>
> TBBseq TET2
>
> TETseq TLNet TLNth
>
> AI1 AI2 AI3
>
> bb1 bb2 bbseq BB1 BB2
>
> BBseq ET2
>
> ETseq ET1
>
> LNet LNth

# Questions to Think About

- If I calibrate my system, and then count a different set of lungs in
  the phantom, what is the uncertainty in the lung burden?

- If I count a person, what is the uncertainty in the chest burden?

- What is the uncertainty when I partition the person's chest burden
  into biokinetic compartments?

- How do the biokinetic compartments match up over time with what is
  happening in the real person?

# Excretion IRFs

- Excretion IRFs are usually defined for a specific time interval rather
  than a point in time

  - Instantaneous excretion (e.g., spot urine sample)

  - Incremental Excretion (e.g., 24-hour urine sample)

  - Cumulative Excretion (e.g., consecutive 24-hour urine samples)

- If the excretion pathway is explicitly included in the biokinetic
  model then excretion is just another compartment

- If not, we must apply excretion fractions (e.g., fu and ff) or
  excretion ratios (e.g., the urinary to fecal excretion ratio) to
  systemic compartments

# The Mythical 24-hour Urine Sample

- Practically all urinary excretion IRFs are expressed in terms of
  excretion over a given length of time, usually 24-hours

- The means the activity in urine samples must be interpreted in terms
  of time rather than concentration

- This can be done via

  - Timed sample

  - Simulated 24-hour sample

  - Normalize by volume of urine excreted in a day

  - Normalize by creatinine, specific gravity, osmolarity et cetera of
    urine

# Timed Urine Samples

![](media/image14.png){width="12.356555118110236in" height="2.8875in"}

> Pros and Cons

- Simply stated, timed urine samples are the gold standard against which
  all other methods are compared

- Timed sample collection is intrusive, which often results in
  improperly collected samples

- Usually gives excretion of the analyte over weird time intervals that
  must be massaged into integral days or paired with custom IRFs (which
  gives weird plots)

- For these reasons, the Holy Grail of bioassay has been finding a way
  to look at a urine sample and figure out the time interval over which
  it was excreted

# Normalize by Volume

- Urine is often collected by volume and converted to 24-hour excretion
  by application of Reference Man (ICRP 23) or Reference Person
  (ICRP 89) daily urine output

1*Bq*  1.4 *L* 

> = 1.4 *Bq* /
>
> *day*

 *L*  

> *day* 
>
>  

# Pros and Cons

- Normalization by volume is very popular because it is quick and simple

- The volume of urine excreted per day is assumed to be constant for a
  given person and for all people under all levels of hydration, which
  is not true

- The excretion rate of the analyte is assumed to be constant over a
  day, which may not true

- The IRFs you are using may not be 24-hour incremental IRFs

  - the "per day" can be an instantaneous excretion rate or a mean
    excretion rate

# Constant Volume Assumption

![](media/image16.png){width="9.503389107611548in"
height="5.176248906386702in"}

> Kim, E. M. *Determination of Time Interval of Urine Sample by
> Measuring* 37
>
> *Creatinine in Urine* WSRC-ESH-HPT-950007, 1/11/1995.

# Constant Excretion Rate Assumption

m(1)=2.34E-2

> Potter

38

> ![A graph with a red line Description automatically generated with low
> confidence](media/image18.png){width="11.47363735783027in"
> height="6.007774496937882in"}Constant Excretion Rate Assumption
>
> Assume that the excretion rate and daily urine volume of a person are
> described exactly by the ICRP uranium urinary excretion model
>
> *qu* (*t* )

39

> True 24-hour Urine Sample
>
>  
>
>  *q* (1) − *q* (0) 
>
>  *u u*  =
>
> 0.0166 *Bq* / *L*
>
>   *L*  

(1*day* )1.4

> *day*  
>
>    

40

Shift Urine Sample

>  
>
>  *q* (0.5) − *q* (0) 
>
>  *u u*  = 0.0296 *Bq* / *L*
>
>   *L*  
>
> (0.5 *day* )1.4 *day*  
>
>    

Spot Urine Sample

 

 *q* (0.1) − *q* (0.05) 

>  *[u u]{.underline}*  = 0.0614 *Bq* / *L*

  *L*  

(0.05 *day* )1.4 *day*  

   

Calculate the intake from the concentration assuming 1.4 L of urine

excreted per day. The intake you get from the 24-hour urine sample

(0.0166*Bq* / *L*)(1.4 *L*)

> *I* = =

0.0234

> 0.99 *Bq*
>
> The intake you get from the "spot" urine sample
>
> (0.0614*Bq* / *L*)(1.4 *L*)
>
> *I* = =

0.0234

> 3.67 *Bq*
>
> The intake is overestimated if you use the spot urine sample like it
> was a 24-hour urine sample. When would this type of error be
> negligible?

Instantaneous Urine

![A picture containing text, line, diagram, plot Description
automatically generated](media/image24.png){width="11.47363735783027in"
height="6.007781058617673in"}*q**u*

> (*t* )

*qu* (*t* )

> *qu* (*t* )
>
> Instantaneous versus Incremental IRF
>
> Instantaneous Urine
>
> CINDY Output
>
> eu(0.1)

0

0

> = 3.053× 1 − 2
>
> eu(1)

0

0

0

> = 1.361× 1 − 2
>
> ∆eu(1)
>
> = 2.133× 1 − 2
>
> eu(10)

0

0

> = 1.118× 1 − 3
>
> ∆eu(10)
>
> = 1.165× 1 − 3
>
> eu(100)
>
> = 1.620× 1 − 4
>
> ∆eu(100)
>
> = 1.628× 1 − 4
>
> Incremental Urine

# Simulated 24-hour Urine Samples

- Collect all urine voided between 0.5 to 1 hour before retiring at
  night through the first voiding after getting up in the morning for
  two consecutive nights

- The total excretion collected over the two days is an approximate
  24-hour urine sample

> Me thods and Mode ls of the Hanford Inte rnal Dosimetry Progra m,
> PNNL-MA-860, PNNL-15614, Rev. 1 (2009)

# Simulated 24-hour Urine Samples

![A picture containing text, line, diagram, plot Description
automatically generated](media/image26.jpeg){width="9.570909886264216in"
height="5.233333333333333in"}

47

> Diurnal Urinary Volume and Uranium Output in Uranium Workers and
> Unexposed Controls, Medley et al. 1994

# Normalization with Creatinine

- Creatinine is a product of muscle and protein metabolis m that is
  excreted at a constant rate (more or less) by the body

- Concentration in urine readily measured

- Frequently mentioned in the literature as the best endogenous

> material for estimating the time interval associated with a specific
> urine sample

- But, numerous studies have shown cons iderable variability in the time
  of a urine sample predicted with creatinine

> "... the simplest answer to the question of how best to evaluate the
> completeness of urine collected in this study appeared to emerge: just
> ask the volunteers." (Harris 2000)

# Fecal Samples

- Can be very problematic to determine the time interval associated with
  a given void

- Uncertainties associated with normalization techniques (e.g., dry
  weight & Reference Man) are not well defined and are likely to be
  rather large

- Radioactive material in fecal samples can be difficult to accurately
  quantify

# Bingham Fecal Data

- An individual was exposed to Pu-239 in the 1960's while working at the
  UK AWE Aldermaston Facility

- Starting 15 years after the intake, sets of 4-5 consecutive daily
  fecal samples were collected annually

  - individual was removed from work while samples were collected

- Illustrates variability in fecal excretion rate and ash weight in a
  specific individual

> As sessment of Dose from Faecal Me asurement Data, Bingha m et al.,
> 2007 50

Variability of Fecal Excretion Rate

Gross Alpha

> Alpha Spec

# Ash Weight of Daily Fecal Samples

![A picture containing text, diagram, line, screenshot Description
automatically generated](media/image28.png){width="10.17698709536308in"
height="5.007916666666667in"}

![A picture containing text, diagram, line, plot Description
automatically generated](media/image29.png){width="10.262498906386702in"
height="5.049998906386701in"}Ligia Daily Fecal Ash Weight

> 130 single-day fecal samples (130 workers)
>
> Uncertainty on Fecal Analys is on Dose As sessment, Ligia et al, 2007
> 53

# ![](media/image30.jpeg){width="1.8314720034995626in" height="1.9125437445319335in"}Corn Time

- "Constipation occurs when bowel movements become difficult or less
  frequent. The normal length of time between bowel movements ranges
  widely from person to person. Some people have bowel movements three
  times a day; others, only one or two times a week." -- WebMD

- "Corn time" is the length of time in days after ingestion of an
  indigestible material required for the material to appear in a fecal
  sample

# GI Tract Model Problems

- ![](media/image31.png){width="4.286887576552931in"
  height="4.227688101487314in"}The ICRP 30 and ICRP 100 GI tract
  biokinetic models both use first order kinetics to describe the
  movement of material in the GI tract

- These models are not well suited to predict the content of a
  particular fecal sample with reasonable accuracy because fecal
  excretion follows slug-flow kinetics, not first-order kinetics

  - Person A and Person B are exposed to enriched Type S uranium

    - Person A has a corn time of Tc = 10 hours

    - Person B has a corn time of Tc = 4 days

  - Both individuals submit a fecal sample 36 hours after the event

<!-- -->

- What fecal IRF are you going to select to evaluate the fecal sample
  from Person A?

- How about Person B?

- What would be the impact of just using the standard fecal IRF?

# I Don't Know

- I don't know the answers to all these questions, but I suspect that
  the activity in Person B's sample is not representative of his intake

- All the fecal excretion for 7-10 days after an incident can be
  "pooled" and evaluated as a single incremental sample in an effort to
  minimize the impact of corn time and model kinetics

- These problems make the evaluation of fecal samples after an incident
  difficult

# ![](media/image33.jpeg){width="3.6235575240594926in" height="2.339786745406824in"}Hot Dog Syndrome

- Ahand survey can see \~500 dpm alpha

- Person does not wash hands after working with plutonium

- Person goes to cafeteria and eats a hot dog

- 10% of plutonium contamination was transferred to hot dog

- 50 dpm of plutonium shows up in routine fecal sample

- Moral of the story: Be very careful when collecting fecal samples at
  work

# Insoluble Fecal Samples

- Activity in a fecal sample may not have ever dissolved in the
  digestive process and can be resistant to standard radiochemical
  procedures meant to get it into solution

- If the activity does not get into solution it cannot be quantified by
  destructive tests

  - Tracers don't help here

  - Extremely aggressive digestion methods (e.g., KF fusion) may be
    needed

# Routine versus Special Fecal Samples

- Variability in corn time, Hot Dog Syndrome, limitations of the GI
  tract biokinetic model, and potential insolubility of inhaled material
  make the meaningful interpretation of [routine]{.underline} fecal
  samples containing materials like the actinides difficult at best

- [Special]{.underline} fecal samples collected after a known event are
  more useful than routine samples if they are collected over a number
  of days, analyzed properly, and the cumulative excretion modeled

# Summary

- Schemes that normalize measured urine volume or creatinine or whatever
  to estimate the time interval associated with a urine sample will
  inevitably introduce considerable uncertainty into the intake
  calculation

- The best way to collect a 24-hour urine sample is to collect a 24-hour
  urine sample

- Schemes used to normalize fecal samples have problems similar to those
  encountered with urine samples

- Interpretation of fecal samples poses special problems

# ![](media/image34.jpeg){width="4.079912510936133in" height="2.9149507874015748in"}Nasal Smears

> Silkwood (1983)
>
> Karen: Yeah, you know, it's terrible what they do when they scrub a
> person. Carl: I been through it. It ain't s'bad.
>
> Gilda: Did she have just external or was it internal? Karen: Just
> external, they said.
>
> Gilda: Well, did they give her a nasal smear? That's how they tell
> about the internal.

## SRS 5Q1.2-203 5.8.1

Nasal/Saliva Survey

> ![A picture containing text, diagram, line, screenshot Description
> automatically
> generated](media/image36.jpeg){width="9.395130139982502in"
> height="5.368124453193351in"}
>
> ![A picture containing text, diagram, screenshot, line Description
> automatically
> generated](media/image37.jpeg){width="9.544259623797025in"
> height="5.453333333333333in"}
>
> LaBone and Findley 2004 65
>
> 95% Prediction Interval for CEDE from Nasal Smears
>
> 1.0E-03
>
> 1.0E-02
>
> 1.0E-01
>
> 1.0E-01
>
> 1.0E+00
>
> 1.0E+01
>
> **LANL SRS**
>
> CEDE (mSv)
>
> 1.0E+00
>
> 1.0E+01
>
> 1.0E+02
>
> CEDE (mSv)
>
> 1.0E+02
>
> 1.0E+03
>
> 1.0E+04

95% Prediction Interval

1.0E-01

1.0E+00

1.0E+01

1.0E+02

Nasal Smear (Bq)

1.030 Bq

95% Prediction Interval

1.0E-01

1.0E+00

1.0E+01

1.0E+02

1.0E+03

Nasal Smear (Bq)

1.083 Bq

> (0.004121, 0.1604, 6.245) (0.1543, 12.78, 1059)

# Nasal Smears

- There is no useful quantitative relationship between the amount of
  activity on a nasal smear and the intake/CEDE ultimately assigned

  - the variability too large

- Nasal smears can be used to trigger follow-up bioassay programs

  - a high nasal smear is a clear trigger for follow-up actions

  - but, the absence of activity on a nasal smear is a poor indicator of
    whether or not the person had an intake

# Time of Intake Not Known

- Positive bioassay not associated with a known event are problematic

- In a terminal evaluation we often assume

  - Intake occurred at the midpoint between last bioassay and this
    positive bioassay

  - Chronic intake

- In an evolving evaluation just go figure out the most probable time of
  intake!

- To determine when the potential for intakes was highest you can

  - Interview the person, RadCon, and managers to see what the person
    was doing

  - Review activity logs, survey logs, and radiation work permits
    associated with work

## ![](media/image40.png){width="3.667775590551181in" height="3.3350349956255467in"}Know Your Source Term

> What uncertainty would have resulted if the material was Type S Cs-137
> and we had assumed Type F Cs-137?

# OIR Plutonium Biokinetic Model

![A picture containing text, diagram, plan, schematic Description
automatically generated](media/image42.png){width="4.946283902012248in"
height="3.7333333333333334in"}![](media/image43.png){width="4.872110673665792in"
height="4.446666666666666in"}

70

> Pu Model.pdf

# Tweaking

> Forward Problem Inverse Problem Inverse/Forward

![A picture containing text, font, circle, screenshot Description
automatically generated](media/image44.png){width="2.9382884951881016in"
height="3.81625in"}![A diagram of a model Description automatically
generated with low
confidence](media/image45.jpeg){width="2.9023523622047245in"
height="3.661874453193351in"}![A picture containing text, diagram, font,
circle Description automatically
generated](media/image46.jpeg){width="3.632580927384077in"
height="4.703748906386702in"}

71

# Summary

- It takes cons iderable expertis e to create biokinetic models like
  those offered by the ICRP

- Even then, an ICRP biokinetic model is at best an

> approximation of what is really happening in the body

- The ICRP models wrong, but they are useful for occupational internal
  dos imetry

- As we will dis cuss later, tread lightly in any efforts to

> modify the ICRP models to achieve better fit the data from a specific
> individual
