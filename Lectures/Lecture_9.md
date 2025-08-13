## Thomas LaBone

> Occupational Internal Dosimetry Georgia Institute of Technology July
> 28 -- August 1, 2025
>
> 5/5/2025 ^1^
>
> "Those are my principles, and if you don\'t like them\... well, I have
> others"
>
> Groucho Marx

# Recap of Course to This Point

- Thus far we have

  - Defined biokinetic and dosimetric models for materials of interest

  - Become familiar with internal dose regulatory requirements

  - Reviewed the types of bioassay available for us to use

  - Defined characteristic limits

  - Established bioassay and air monitoring programs appropriate for our
    operations

- Now we have "positive" bioassay results from

  - A known event

  - Out of the blue

- What do we do now?

# Outline for the Rest of the Course

- In this lecture we will discuss some of the high-level principles of
  evaluating incidents involving exposure to radioactive materials

- In the next lecture, we move on to a detailed discussion of fitting
  intake models to bioassay data

  - An intake model consists of all the assumptions you used to estimate
    the intake from the bioassay data, which includes the biokinetic
    model

- In the final lecture, we explore how to implement basic intake model
  calculations in a spreadsheet and R script, using the examples from
  the second lecture

- The final lecture is followed by a workshop, where the class will
  evaluate interesting sets of bioassay data using spreadsheets, R,
  IMBA, or whatever

# ![](media/image1.png){width="10.128759842519685in" height="5.614857830271216in"}Phases of an Intake Evaluation

> Emergent Phase

### Did an intake take place?

- What indicators lead us to recognize this?

- What is the general magnitude of the event?

<!-- -->

- Should a *special bioassay* program be prescribed?

  - If so, what kind?

### What intervention is needed?

- Work restrictions, medical treatment, etc.

<!-- -->

- It is important to promptly discover the intake because

  - Bioassay data are time sensitive. You can only collect data today,
    never yesterday or tomorrow

  - The signature of the intake tends to be strongest shortly after the
    event

  - Therapeutic measures are usually most effective when administered
    shortly after the intake

  - Intakes detected by routine bioassay are usually MUCH more difficult
    to evaluate

# Confirmed Intake

- Bioassay results \>DL do not necessarily indicate that an intake has
  occurred

- So, when is an intake officially an intake?

  - *Rules of engagement*

- For example, the "two strike rule" declares an intake when a bioassay
  result above the DL is associated with a known event, where the known
  event is

  - An incident involving radioactive material, or

  - A routine bioassay above the DL

- Note that a confirmed intake may result in a dose that is less than
  the recording level

> ![](media/image2.png){width="2.180015310586177in"
> height="0.4843744531933508in"}

![](media/image3.png){width="0.46766951006124236in"
height="1.5682228783902012in"}**Intake**

> **No Intake**
>
> **Intake No Intake**

+-----------------------------------+-----------------------------------+
| > **Correct**                     | > **Incorrect**                   |
|                                   | >                                 |
|                                   | > missed intake                   |
+:=================================:+===================================+
| > **Incorrect**                   | > **Correct**                     |
| >                                 |                                   |
| > phantom intake                  |                                   |
+-----------------------------------+-----------------------------------+

> the bane of your existence
>
> the cat that did not get up the tree

# Have a Plan

- Rules of engagement are intended to minimize the occurrence of both
  phantom and missed intakes

- To control the risks of incorrect conclusions and to deflect the
  naysayers and interveners, try to follow a consistent documented
  protocol for deciding whether or not an intake has occurred

  - You are most likely responsible for developing and implementing the
    technical basis used to confirm an intake

- Remember that

  - intakes are usually bad news,

  - no one likes the bearer of bad news, and

  - while they don't often kill the messenger, they do maim them
    occasionally

# Active Phase

- Iterative process of developing a model to explain the available data
  and then collecting more data

  - Follow-up bioassay program

- The purpose of the follow-up bioassay program is to

  - adequately define the excretion/retention curves, and

  - provide new data to test the predictive power of your current model

- Remember that as long as you collect data your existing evaluation can
  potentially be shown to be "wrong"

- This phase lasts until you are satisfied that you have an acceptable
  estimate of the dose or no more data are available (for whatever
  reason)

- Can last for days or years

# Stakeholders

> Management
>
> Bioassay Lab
>
> Regulators
>
> Internal Dosimetrist
>
> Auditors
>
> Workers
>
> RadCon Group
>
> Key Points

- In the Emergent and Active phases, \~80%, of your work involves
  interactions with the stakeholders and \~20% on the technical aspects
  of the evaluation

- The details of that 80% and what constitutes "success" are likely to
  be very different from site to site and company to company

  - This contributes to why everyone seems to have a different approach
    to internal dosimetry

- Terminal evaluations like those we will perform in this course, while
  useful for teaching the technical aspects of internal dosimetry, only
  address 20% of the challenges you will face

# Follow-up in Active Phase

- Simply assign a dose using the existing data

  - relatively low doses combined with no indications of "other"
    problems

- Obtain additional bioassay data and perhaps do some field
  investigations before assigning a dose

  - doses in excess of the investigation level or some indications of
    other problems

- Push the panic button

  - doses that are of regulatory/corporate interest or an indication of
    significant problems

# Advice on Special Bioassay

- Special (for-cause) bioassay is required when an intake has the
  potential to deliver a dose in excess of the monitoring level

  - In practice, special bioassay is typically prescribed when we
    suspect that an intake has occurred (because we don't know the dose
    yet)

- Stick to the "tried and true" bioassay methods that you routinely use

  - Avoid using unfamiliar techniques that you have little experience
    interpreting

- Know what you are looking for (i.e., know your source term)

- Be sure to monitor the primary excretion routes

- Collect *corroborative* data

- Do not underestimate how important the results of the "test" are to
  the individual

- Recognize that stakeholders often have little appreciation for how
  long the internal dose evaluation will take

- Don't ask the question if you can't handle the answer

# Advice on Medical Intervention

- The role of the internal dosimetrist is to

  - calculate/guesstimate dose,

  - be familiar with the pros/cons of the available therapeutic
    measures, and

  - provide advice and support to the physician

- The decision to proceed with therapeutic measures is between the
  physician and the patient

- Define your lane and stay in it

# Terminal Phase

- The collection of data has ceased (the experiment is over), but the
  analysis continues (sometimes for decades)

- Examples include

  - Dose reevaluations

  - Dose reconstructions

  - Compensation evaluation

  - Epidemiology evaluations

  - Internal dose exercises

# Internal Dose Exercises

- A terminal evaluation performed to illustrate a concept, further
  science, or train internal dosimetrists

- Exercises are not realistic because

  - You get nice, neat, sanitized bioassay data and you can't ask for
    more

  - Data are received all at once, not over time

  - You may not get much ancillary data

  - The excellence of your science takes precedence over personalities
    and politics

- In real cases there is no uniquely right answer

- The vast majority of cases you evaluate will be nowhere as exciting or
  interesting as the ones you see published in the literature or
  presented at meetings

# Evaluation Guidance

- IAEA Report 37 *Methods for Assessing Occupational Radiation Doses Due
  to Intakes of Radionuclides*

- *Guidelines for the Estimation of Committed Doses from Incorporation
  Monitoring Data,* EURADOS Report 2013-01

- ISO 27048:2011, *Dose assessment for the monitoring of workers for
  internal radiation exposure*

- *A Step-by-Step Procedure to Aid the Assessment of Intake and Doses
  from Measurement
  Data*![](media/image4.png){width="8.833333333333333e-2in"
  height="1.666557305336833e-2in"}Marsh et al.

- *ICRP Supporting Guidance Document Interpretation of Bioassay Data,*

> 2/21/2007 Draft
>
> ISO/ICRP Dose Assessment Principles

- Harmonization

  - by following the procedures any two assessors should obtain the same
    estimate of dose from a given data set or at least understand why
    differences have occurred

- Accuracy

  - the "best" estimate of dose should be obtained from the available
    data

- Proportionality

  - the effort applied to the evaluation should be proportionate to the
    dose -- the lower the dose, the simpler the process should be

  - Levels of Task

# Auxiliary Principles

- Transparency and consistency

  - your assumptions and methodology should be obvious to the educated
    observer and your evaluations should be consistent

- Reproducibility

  - other internal dosimetrists don't necessarily have to agree with
    your evaluation, but they should be able to reproduce it

- The acid test is that your future self should be able to understand
  the technical basis of the evaluation and be able to reproduce it

# Reproducible Research

- You need to document your intake evaluation so that your calculations
  are transparent and can be reconstructed in the future by another
  internal dosimetrist

  - models, methods, and assumptions

  - all bioassay data and supporting information

  - give intake(s), effective dose, and organ doses

  - have the report reviewed, sign it, and date it

  - apply the proportionality principle

# V&V

- Develop the solution on a similar problem with a known answer
  (benchmark)

- Use the two-method, two-program approach

- If you have someone who can provide a useful peer review, use them

  - These people are few and far between

  - You can share credit but not blame

- Dimensional Analysis

- Does the answer make sense?

- Remember, an answer is correct only if it can be reproduced by others

# Harmonization

- A number of internal dose intercomparisons performed over the last 30
  years have shown that even competent dosimetrists using similar models
  and methods on the same data frequently end up with very different
  dose estimates

  - Researcher degrees of freedom

- The discord in assessments bothers some people (like the ICRP), so the
  ICRP is making efforts to harmonize internal dose estimates focus on
  developing a structured protocol for evaluating data

## 2005 IDEAS/IAEA Intercomparison

- ![](media/image5.png){width="7.50248687664042in"
  height="4.686793525809274in"}Well defined Am-241 Case with good data

# DICE Case 23A: Plutonium Wound

![](media/image6.png){width="11.051266404199476in"
height="4.9546872265966755in"}

> Accuracy

- The only objective measure of the accuracy of your dose assessment is
  how well your predictions agree with the observed data and with future
  data

- "Reasonable" modifications to the biokinetic models are encouraged to
  improve the agreement

- However, if you use a set of bioassay data to select and modify a
  biokinetic model and then fit the same set of data with that model

  - you will probably get a nice fit of the model to the data,

  - you will probably underestimate the uncertainty in the estimated
    intake,

  - and, as a result, you may not be very successful in predicting
    future bioassay results

- So, a good fit to the data does not necessarily mean what you think it
  means

  - We will discuss this shortly

# Accurate versus Best

- We probably will never know how accurate our dose estimates are

- However, the "best" estimate of dose is the result of

  - Using a variety of different types of timely data

    - urine, feces, in-vivo, air monitoring, etc.

  - Working with high-quality analytical measurements with reasonable
    estimates of uncertainty

  - Having access to biokinetic models designed for the evaluation of
    bioassay data

  - Achieving realistic mapping of bioassay data to compartments in the
    biokinetic model

  - Achieving good agreement between the predictions of the model and
    the observed data

  - Having good fortune

# Proportionality

- The time, effort, and money you expend on an evaluation should be
  commensurate with the magnitude of the expected dose and the
  complexity of the case

- "Levels of task" based on these criteria have been proposed to help
  guide the level of effort

- Note that stakeholder level of concern can (and frequently does) trump
  these criteria

## ISO Levels of Task (similar to IDEAS)

- Level 0

  - \<10 mrem CED

  - No evaluation necessary (like 10CFR835)

- Level 1

  - 10 mrem - 100 mrem CED

  - Simple evaluation using standard model parameters

  - Don't worry about the goodness of fit

- Level 2

  - 100 mrem -- 600 mrem CED

  - Modify material parameters (e.g. AMAD or solubility Type)

  - Try to obtain a good fit, but don't fuss over it

- Level 3

  - \>600 mrem CED

  - Tweak the models to your hearts content

  - Fuss over the fit

ISO 27048

IDEAS Guidelines

# Modified ISO Protocol

1)  Assemble data and review case narrative.

    - Establish t=0 for data

    - What radionuclides are involved? Could there be other
      radionuclides present that we are not being told about?

    - How reliable are the bioassay measurements? Are uncertainties
      given?

    - How should the bioassay be mapped to biokinetic compartments?

2)  Review the biokinetic models for the radionuclides of interest

    - Look at OIR discussion even if you are using ICRP 30 or 68 models

3)  Specify route and pattern of intake(s)

    - Inhalation versus ingestion (versus wound)

    - Acute versus chronic (intermittent)

    - Any "historical" intakes?

4)  Perform preliminary evaluation using "weapon of choice" and default
    model parameters

5)  Is the fit acceptable?

    - Examine scatter and residual plots

    - Consider results of statistical tests

    - Are there any outliers?

6)  If the fit is acceptable (applying the principle of
    *proportionality*), formalize the evaluation, assign the dose, and
    call it a day

7)  If the fit is unacceptable (applying the principle of
    *proportionality*), begin the process of *[tweaking]{.underline}*
    the model, data, and fits (maybe, maybe not)

# Communications

- Define your lane

  - Do you want to talk with a worker about the health effects of an
    occupational dose?

  - Do you want to recommend work restrictions?

  - Do you want to recommend chelation or tissue excisions?

- Establish command and control that regulates the dissimilation of
  information during an event

  - The worker hears new information first

- Don't ask the question if you can't handle the answer

- Worker concern is not a function of dose

- Some workers could not care less about the whole shebang whereas
  others are inconsolable
