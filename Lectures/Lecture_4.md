[]{#_bookmark0 .anchor}Dose Coefficient Derivation

Why would I ever want to do this\...

Charles "Gus" Potter, PhD, CHP

DICE Internal Dosimetry Course

July 28--31, 2025

> [Committed Effective Dose](#_bookmark3)
>
> Outline

1

> [Numbers of disintegrations, U](#_bookmark8)

2

> [SEE factors](#_bookmark42)

3

> [Dose calculation](#_bookmark46)

4

> [ICRP-68 recycling example](#_bookmark50)

5

> Why ICRP-30, ^60^Co?
>
> ICRP-30 Appendix
>
> ![](media/image8.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} All elements included in ICRP-30 have
> the same set of models except for iodine.
>
> ![](media/image9.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} The ICRP-66 HRTM, ICRP-30 GI tract
>
> model, and 77 elements included in ICRP-68 all use catenary kinetics
> without
>
> recycling and can be solved using the same methdology.
>
> Appendix
>
> []{#_bookmark3 .anchor}[Committed Effective Dose](#_bookmark3)

[Committed Effective Dose](#_bookmark3)

Outline

1

> [Numbers of disintegrations, U](#_bookmark8)

2

> [SEE factors](#_bookmark42)

3

> [Dose calculation](#_bookmark46)

4

> [ICRP-68 recycling example](#_bookmark50)

5

*H*~50*,T*~ = 1*.*6 × 10^−10^ ∑∑\[*U~S~* ∑SEE(*T* ← *S*)*~i~* \]

[Committed Effective Dose](#_bookmark3)

> Committed effective dose
>
> *S j i j*
>
> *H*~50*,T*~ *Committed Equivalent Dose* to target tissue *T*
> accumulated over 50 years from time of intake
>
> *U~s~ Ultimate* number of disintegrations in source organ *S* over 50
> years from time of intake (more on next slide)
>
> SEE(*T* ← *S*)*~i~ Specific Effective Energy* from radiations emitting
> in source organ *S* interacting in
>
> target organ *T* , g

MeV

×transformation

> (more later)

SEE(*T* ← *S*)*j* = ∑ [*Y~i~ E~i~* AF(*T* ← *S*)*Q~i~*]{.underline}

> *~i~ M~T~*
>
> ![](media/image14.png){width="2.7650612423447067in"
> height="2.149359142607174in"}*A*(*t* ) = *λN* = *λN*(0) e^−*kt*^

[Committed Effective Dose](#_bookmark3)

> Number of disintegrations is the integral of the activity.
>
> *U*~S~ = ∫0 *A*(*t* ) d*t*

50 yr

50 yr

> = ∫0
>
> =
>
> *λN*(0) e^−*kt*^
>
> 50 yr

**II**

> e−*kt*

*λN*(0) −*k*

> **II**0

= *[λ]{.underline} N*(0)(1 − e^−*k*(50^ ^yr)^)

*k*

As *k* (50 yr) → ∞*, U*~S~ → *[λ]{.underline}*

*k*

*U*~S~ = *[λ]{.underline} N*(0)(1 − e^−*k*(50^ ^yr)^)

[Committed Effective Dose](#_bookmark3)

> Skrable's Dragon (as coined by Tom LaBone)

*k*

As *k* (50 yr) → ∞*, U*~S~ → *[λ]{.underline}*

*k*

> For second compartment of two compartment chain:

*U*~S~ = *A*~1~(0)*k*~1*,*2~

> 1 − e−*k*~1~×50 y 1 − e−*k*~2~×50 y
>
> *k*~2~ − *k*~1~ *k*~1~ − *k*~2~

\[ + \]

As *k* (50 yr) → ∞*, U*~S~ → [*k*1*,*2 *λ*]{.underline} , or

*k*~1~*k*~2~

*U*S = [*k*1*,*2 *λ*]{.underline}

> *k*~1~ *k*~2~

![](media/image1.jpeg){width="0.40625in" height="0.19531167979002625in"}

*U* =

*[k]{.underline} [k]{.underline}*

[1*,*2]{.underline} [2]{.underline}

[*,*3]{.underline} [3*,*4]{.underline}

*[k]{.underline}*

*[λ]{.underline}*

S

*k*~1~ *k*~2~ *k*~3~

*. . .*

*k~n~*

> ![](media/image15.png){width="2.855in" height="1.555in"}
>
> T=50 years
>
> Half-Time 1-exp(-kT) (years)

[Committed Effective Dose](#_bookmark3)

What is infinity?

> 5.3 0.999
>
> 11.6 0.950
>
> 14.8 0.900
>
> 18.3 0.850
>
> 21.6 0.800
>
> Longest model half times in ICRP-30:
> ![](media/image16.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} Lung: 500 days
>
> ![](media/image17.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} GI: 24 hours
>
> ![](media/image18.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} Systemic: Depends on element,
> radiological half-life may limit
>
> []{#_bookmark8 .anchor}[Committed Effective Dose](#_bookmark3)

[Numbers of disintegrations, U](#_bookmark8)

Outline

1

> [Numbers of disintegrations, U](#_bookmark8)

2

> [SEE factors](#_bookmark42)

3

> [Dose calculation](#_bookmark46)

4

> [ICRP-68 recycling example](#_bookmark50)

5

> []{#_bookmark9 .anchor}![](media/image20.jpeg){width="4.60125in"
> height="2.0775in"}
>
> (b,1) 2*.*006 × 10^−5^

(c,s) 8*.*023 × 10^−4^

+---------------+------------+-----------------------------------------+
| > Comp (i)    | > T~i~ (d) | > Path k~i,j~                           |
|               |            | >                                       |
|               |            | > (i,j) (s^-1^)                         |
+===============+============+:========================================+
| a             | > 0.01     | > (a,s) 8*.*023 × 10^−4^                |
+---------------+------------+-----------------------------------------+
| b             | > 0.40     |                                         |
+---------------+------------+-----------------------------------------+
| c             | > 0.01     |                                         |
+---------------+------------+-----------------------------------------+
| d             | > 0.20     |                                         |
+---------------+------------+-----------------------------------------+
| e             | > 50       |                                         |
+---------------+------------+-----------------------------------------+
| f             | 1.0        |                                         |
+---------------+------------+-----------------------------------------+
| g             | > 50       |                                         |
+---------------+------------+-----------------------------------------+
| h             | > 50       |                                         |
+---------------+------------+-----------------------------------------+
| i             | 50         |                                         |
+---------------+------------+-----------------------------------------+
| j             | n/a        | > --- ---                               |
+---------------+------------+-----------------------------------------+

> (d,1) 4*.*011 × 10^−5^

(e,s) 1*.*605 × 10^−7^

> (f,d) 8*.*023 × 10^−6^

(g,d) 1*.*605 × 10^−7^

> (h,i) 1 605 10^−7^

*.* ×

> (g,s) 1*.*605 × 10^−7^

![](media/image21.jpeg){width="3.0077832458442693in"
height="2.358319116360455in"}[]{#_bookmark13 .anchor}*k*2*,s*

> *[λ]{.underline}*
>
> *λ*~SI~ + *λ*~B~

[B]{.underline} = *f*~1~

> *λ*B = [*λ*SI*f*1]{.underline}

1 − *f*~1~

> =(6*.*944 × 10^−5^)(0*.*05)

= 1 − 0*.*05

> 3*.*655 × 10^−6^

Comp T~i~ Path k~i,j~

\(i\) (d) (i,j) (s^-1^)

> ln 2

1

> 24
>
> [ln 2]{.underline}

2

> 6
>
> ln 2×24

3

> 13

4 [ln 2×24]{.underline}

> (1,2) 2*.*778 × 10^−4^
>
> (2,s) 3 655 10^−6^

(2,3) 6*.*944 × 10^−5^

*.* ×

> (3,4) 2*.*137 × 10^−5^
>
> (4,5) 1*.*157 × 10^−5^

[24]{.underline}

> []{#_bookmark16 .anchor}Therefore, of cobalt entering the transfer
> com- partment a fraction 0.5 is assumed to go directly to excretion,
> 0.05 to the liver, and 0.45 to all other organs and tissues of the
> body amongst which it is assumed to be uniformly distributed. Of
> cobalt translocated from the transfer compart- ment to any tissue of
> the body, fractions 0.6, 0.2, and 0.2 are assumed to be retained with
> biologi- cal half-lives of 6, 60, and 800 days respectively. Cobalt is
> assumed to be retained in the transfer compartment with a half-life of
> 0.5 days.

+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| > transfer                                                                                                                                                                                                                                    |
| >                                                                                                                                                                                                                                             |
| > 0.5 d                                                                                                                                                                                                                                       |
+:==============+:==============+:==============+:==============+:==============+:==============+:==============+:==============+:==============+:==============+:==============+:==============+:==============+:==============+:==============+
|                                               | > 0.05                                                                                                        | > 0.45                                                        | > 0.5         |
|                                               |                                                                                                               |                                                               |               |
|                                               | ′Ι′                                                                                                           | ′Ι′                                                           | ′Ι′           |
+-----------------------------------------------+-----------------------------------------------+---------------+-----------------------------------------------+-----------------------------------------------+---------------+               |
| > liver (u)                                                                                   |               | > other (v)                                                                                   |               |               |
+-------------------------------+-------------------------------+-------------------------------+               +-------------------------------+-------------------------------+-------------------------------+               |               |
| > 0.6                         | > 0.2                         | > 0.2                         |               | > 0.6                         | > 0.2                         | > 0.2                         |               |               |
| >                             | >                             | >                             |               | >                             | >                             | >                             |               |               |
| > u~1~                        | > u~2~                        | > u~3~                        |               | > v~1~                        | > v~2~                        | > v~3~                        |               |               |
+---------------+---------------+---------------+---------------+---------------+---------------+---------------+---------------+---------------+---------------+---------------+---------------+---------------+---------------+               |
|               | ′Ι′                           | ′Ι′                           | ′Ι′                                           | ′Ι′                           | ′Ι′                           | ′Ι′                           |               |
+---------------+-------------------------------+-------------------------------+-----------------------------------------------+-------------------------------+-------------------------------+-------------------------------+---------------+
| > systemic excreta (o)                                                                                                                                                                                                                        |
+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

> Path Equation k
>
> (i,j) (s^-1^)
>
> (s,all) [^ln(2)^]{.underline} 1*.*695 × 10^−5^

(0*.*5 d)(86400 s/d)

> Path Equation k
>
> (i,j) (s^-1^)
>
> (s,u) *k~s~*(0*.*05) 8*.*023 × 10^−7^
>
> (s,u1,o) [ln(2)]{.underline}
>
> 1*.*337 × 10^−6^
>
> (s,u ) *k* (0*.*6) 4*.*814 × 10^−7^
>
> (6 d)(86400 s/d)

1.  *s,u*

(s,u~2~) *k~s,u~*(

1*.*605 × 10^−7^

(60 d)(86400 s/d)

> 0 2)

*.*

(800 d)(86400 s/d)

> (s,u2,o) [ln(2)]{.underline}
>
> 1*.*337 × 10^−7^
>
> (s,u ) *k* (0*.*2) 1*.*605 × 10^−7^

3

*s,u*

> (s,u3,o) [ln(2)]{.underline}
>
> 1*.*003 × 10^−8^
>
> (s,v) *k~s~*(0*.*45) 7*.*220 × 10^−6^

(s,v~1~) *k~s,v~* (0*.*6) 4*.*332 × 10^−6^

1*.*337 × 10^−7^

> (s,v1,o) [ln(2)]{.underline}
>
> 1*.*337 × 10^−6^
>
> (s,v ) *k*
>
> (0*.*2) 1*.*444 × 10^−6^

2,o

> (60 d)(86400 s/d)

2.  *s,v*

(s,v

> (6 d)(86400 s/d)

) [ln(2)]{.underline}

(s,v~3~) *k~s,v~* (

*.*

1*.*444 × 10^−^

(800 d)(86400 s/d)

> 0 2)
>
> 6 (s,v3,o) [ln(2)]{.underline}
>
> 1*.*003 × 10^−8^
>
> (s,o) *k~s~*(0*.*5) 8*.*023 × 10^−6^

Using *Skrable's dragon*, only applies if *k* 50y .

× → ∞

Longest half time in ^60^Co model is 800 d.

1 − e(−*kT* ) = 0*.*999999864

Assume 1 Bq intake.

> 4*.*170 × 10^−9^ s^−1^

5*.*271 y)(365 d/y) × (86400 s/d)

*λ* = (

> ln(2) =

*A* = *Nλ*

*N*(0) = *[A]{.underline}* = [1 Bq]{.underline} = 239*,* 813*,* 795
atoms

> ![](media/image1.jpeg){width="0.4094477252843395in"
> height="0.19684930008748908in"}*λ* 4*.*170 × 10−9 s−1

Comp. a, N-P region to transfer

*N~a~*(0) = *N*(0)*D~NP~ F~a~* = (2*.*398 × 10^8^)(0*.*3)(0*.*1) =
7*.*194 × 10^6^

> *U* = *N* (0) *[λ]{.underline}*
>
> = 7 194 × 106 4*.*170 × 10^−9^
>
> = 37
>
> *a a ka .*
>
> (4*.*170 × 10−9 + 8*.*023 × 10−4)
>
> [Respiratory System](#_bookmark9)

Comp. b, N-P region to stomach

*N~b~*(0) = *N*(0)*D~NP~ F~b~* = (2*.*398 × 10^8^)(0*.*3)(0*.*9) =
6*.*475 × 10^7^

> *U* = *N* (0) *[λ]{.underline}*
>
> = 6 475 × 106 4*.*170 × 10^−9^
>
> = 13 462
>
> *b b kb .*
>
> (4*.*170 × 10−9 + 2*.*006 × 10−5) *,*

Comp. c, T-B region to transfer

*N~c~*(0) = *N*(0)*D~T~* ~−*B*~*F~c~* = (2*.*398 × 10^8^)(0*.*08)(0*.*5)
= 9*.*593 × 10^6^

> *U* = *N* (0) *[λ]{.underline}*
>
> = 9 593 × 106 4*.*170 × 10^−9^
>
> = 50
>
> *c c kc .*
>
> (4*.*170 × 10−9 + 8*.*023 × 10−4)
>
> [Respiratory System](#_bookmark9)

Skipping d*. . .*

Comp. e, P region to transfer

*N~e~*(0) = *N*(0)*D~P~ F~e~* = (2*.*398 × 10^8^)(0*.*25)(0*.*15) =
8*.*993 × 10^6^

> *U* = *N* (0) *[λ]{.underline}*
>
> = 8 993 × 106 4*.*170 × 10^−9^
>
> = 227 796

e.  *e ke .*

> (4*.*170 × 10−9 + 1*.*605 × 10−7) *,*
>
> [Respiratory System](#_bookmark9)

Comp. f, P region to T-B region (fast)

*N~f~* (0) = *N*(0)*D~P~ F~f~* = (2*.*398 × 10^8^)(0*.*25)(0*.*4) =
2*.*398 × 10^7^

> *U* = *N* (0) *[λ]{.underline}* = 2 398 × 10^7^ 4*.*170 × 10−9
>
> = 12 458

f.  *f kf .*

> (4*.*170 × 10−9 + 8*.*023 × 10−6) *,*

Comp. g, P region to T-B region (slow)

*N~g~*(0) = *N*(0)*D~P~ F~g~* = (2*.*398 × 10^8^)(0*.*25)(0*.*4) =
2*.*398 × 10^7^

> *U* = *N* (0) *[λ]{.underline}*
>
> = 2 398 × 107 4*.*170 × 10^−9^
>
> = 607 457

g.  *g kg .*

> (4*.*170 × 10−9 + 1*.*605 × 10−7) *,*

Back to d

Comp. d, T-B, P→T-B regions to stomach

*N~d~* (0) = *N*(0)*D~TB~F~d~* = (2*.*398 × 10^8^)(0*.*08)(0*.*5) =
9*.*593 × 10^6^

*U~d~* =*N~d~* (0) *[λ]{.underline}*

> \+ *Uf [kf ,d]{.underline}* + *Ug [kg,d]{.underline}*
>
> *k~d~ k~d~ k~d~*
>
> [*N~d~* (0)*λ* + *U~f~ k~f~ ~,d~* + *U~g~k~g,d~*]{.underline}

=

> *k~d~*
>
> *U* (9*.*593 × 10^6^)(4*.*170 × 10^−9^) + (12*,* 458)(8*.*023 ×
> 10^−^6) + (607*,* 457)(1*.*605 × 10^−^7)

=

> *d* (4*.*170 × 10−9 + 4*.*011 × 10−5)
>
> *U~d~* = 5918
>
> [Respiratory System](#_bookmark9)

Comp. h, P region to lymph nodes

*N~h~*(0) = *N*(0)*D~P~ F~h~* = (2*.*398 × 10^8^)(0*.*25)(0*.*05) =
2*.*998 × 10^6^

> *U* = *N* (0) *[λ]{.underline}*
>
> = 2 998 × 106 4*.*170 × 10^−9^
>
> = 75 932

h.  *h kh .*

> (4*.*170 × 10−9 + 1*.*605 × 10−7) *,*
>
> [Respiratory System](#_bookmark9)

*U* = *U*

> Comp. i, lymph nodes to transfer
>
> *[k~h,i~]{.underline}* = 75 932 1*.*605 × 10^−7^
>
> = 74 009

i.  *h ki*

> *,* (4*.*170 × 10−9 + 1*.*605 × 10−7) *,*

+---------------------------------------+------------------------------+
| Compartment                           | > U                          |
+=======================================+==============================+
| a                                     | > 37                         |
+---------------------------------------+------------------------------+
| b                                     | > 13,459                     |
+---------------------------------------+------------------------------+
| c                                     | > 50                         |
+---------------------------------------+------------------------------+
| d                                     | > 5,918                      |
+---------------------------------------+------------------------------+
| e                                     | > 227,796                    |
+---------------------------------------+------------------------------+
| f                                     | > 12,458                     |
+---------------------------------------+------------------------------+
| g                                     | > 607,457                    |
+---------------------------------------+------------------------------+
| h                                     | > 759,32                     |
+---------------------------------------+------------------------------+
| i                                     | > 74,009                     |
+---------------------------------------+------------------------------+
| j                                     | > na                         |
+---------------------------------------+------------------------------+
| Lung (c--j)                           | > 1,003,621                  |
+---------------------------------------+------------------------------+
| Total (a--j)                          | > 1,017,118                  |
+---------------------------------------+------------------------------+

Comp. 1, stomach to small intestine

*U*1 =*Ub [kb,]{.underline}*[1]{.underline} + *Ud
[kd,]{.underline}*[1]{.underline}

> *k*~1~ *k*~1~
>
> [*kb,*1*Ub* + *kd,*1*Ud*]{.underline}

=

> *k*~1~

*U* = (2*.*006 × 10^−5^)(13459) + (4*.*011 × 10^−5^)(5918) = 1 826

> 1 (4*.*170 × 10−9 + 2*.*778 × 10−4) *,*
>
> [Gastrointestinal Tract](#_bookmark13)
>
> Comp. 2, small intestine to transfer, upper large intestine
>
> *U*2 = *U*1 [*k*1*,*2]{.underline}

*k*~2~

> *U* = 1 826 2*.*778 × 10^−4^
>
> = 6 940
>
> 2 *,* (4*.*170 × 10−9 + 6*.*944 × 10−5 + 3*.*655 × 10−6) *,*
>
> Comp. 3, upper large intestine to lower large intestine

*U*3 = *U*2 [*k*2*,*3]{.underline}

*k*~3~

> *U* = 6 940 6*.*944 × 10^−5^
>
> = 22 550
>
> 3 *,* (4*.*170 × 10−9 + 2*.*137 × 10−5) *,*

Comp. 4, lower large intestine to feces

*U*4 = *U*3 [*k*3*,*4]{.underline}

*k*~4~

> *U* = 22 550 2*.*137 × 10^−5^
>
> = 41 616
>
> 4 *,* (4*.*170 × 10−9 + 1*.*157 × 10−5) *,*
>
> Comp. 5, feces---decay only

*U*5 = *U*4 [*k*4*,*5]{.underline}

*k*~5~

*U* = 41 6161*.*157 × 10−5 = 115 509 962

> 5 *.* 4*.*170 × 10−9 *, ,*

  -----------------------------------------------------------------------
  Compartment                          U
  ------------------------------------ ----------------------------------
  1                                    1,826

  2                                    6,940

  3                                    22,550

  4                                    41,616

  GI Total                             72,932

  5                                    115,509,962
  -----------------------------------------------------------------------

![](media/image22.jpeg){width="2.409012467191601in"
height="2.8919116360454944in"}

> Transfer compartment pathways:
> ![](media/image23.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} a → s
>
> ![](media/image24.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} c → s
> ![](media/image25.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} e → s
>
> ![](media/image26.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} h → i → s
>
> ![](media/image27.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} b → 1 → 2 → s
> ![](media/image28.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} d → 1 → 2 → s
>
> ![](media/image29.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} f → d → 1 → 2 → s
>
> ![](media/image30.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} g → d → 1 → 2 → s

=

> Note: If *f*~1~ 1 absorption from the GI tract is directly out of the
> stomach.

*Us* = *[ka,s]{.underline} Ua* + *[kc,s]{.underline} Uc* +
*[ke,s]{.underline} Ue* + *[ki,s]{.underline} Ui* +
[*k*2*,s*]{.underline} *U*2

> *ks ks ks ks ks*
>
> [*ka,s Ua* + *kc,s Uc* + *ke,s Ue* + *ki,s Ui* + *k*2*,s
> U*2]{.underline}

=

> *k~s~*
>
> *U* =(8*.*023 × 10^−4^)(37) + (8*.*023 × 10^−4^)(50) + (1*.*605 ×
> 10^−7^)(227*,* 796) +

( 4*.*170 × 10−9 + 1*.*605 × 10−5

*s*

> \+ 1*.*605 × 10^−7^)(74009) + (3*.*655 × 10^−6^)(6940) = 8 959
>
> 4*.*170 × 10−9 + 1*.*605 × 10−5 *,*
>
> *U* = [*ks,u*1]{.underline} *U*
>
> Comp. u, liver
>
> = 4*.*814 × 10^−7^
>
> (8 959) = 3 215
>
> *u*1 *ku*1 *s*
>
> 4*.*170 × 10−9 + 1*.*337 × 10−6 *, ,*
>
> *U* = [*ks,u*2]{.underline} *U*
>
> = 1*.*605 × 10^−7^
>
> (8 959) = 10 426
>
> *u*2 *ku*2 *s*
>
> 4*.*170 × 10−9 + 1*.*337 × 10−7 *, ,*
>
> *U* = [*ks,u*3]{.underline} *U*
>
> = 1*.*605 × 10^−7^
>
> (8 959) = 101 248
>
> *u*3 *ku*3 *s*
>
> 4*.*170 × 10−9 + 1*.*003 × 10−8 *, ,*
>
> *U~u~* = 114*,* 889
>
> [Systemic Metabolism](#_bookmark16)
>
> *U* = [*ks,v* 1]{.underline} *U*
>
> Comp. v other
>
> = 4*.*332 × 10^−6^
>
> (8 959) = 28 938

*v* 1 *k~v~*~1~ *^s^* 4*.*170 × 10−9 + 1*.*337 × 10−6 *, ,*

> *U* = [*ks,v* 2]{.underline} *U*
>
> = 1*.*444 × 10^−6^
>
> (8 959) = 93 834

*v* 2 *k~v~*~2~ *^s^* 4*.*170 × 10−9 + 1*.*337 × 10−7 *, ,*

> *U* = [*ks,v* 3]{.underline} *U*
>
> = 1*.*444 × 10^−6^
>
> (8 959) = 911 228
>
> *v* 3 *kv* 3 *s*
>
> 4*.*170 × 10−9 + 1*.*003 × 10−8 *, ,*
>
> *U~v~* = 1*,* 034*,* 000

Systemic excretion

*U*0 = [*ku*1*,o*]{.underline} *Uu*1 + [*ku*2*,o*]{.underline} *Uu*2 +
[*ku*3*,o*]{.underline} *Uu*3 = [*ku*1*,o Uu*1 + *ku*2*,o Uu*2 +
*ku*3*,o Uu*3]{.underline}

> *k~o~ k~o~ k~o~ k~o~*
>
> liver *U* = (1*.*337 × 10^−6^)(3*,* 125) + (1*.*337 × 10^−7^)(10*,*
> 426) + (1*.*003 × 10^−8^)(101*,* 248) = 114 889
>
> *o*
>
> other *U~o~*
>
> 4*.*170 × 10−9 *,*
>
> =(1*.*337 × 10^−6^)(28*,* 938) + (1*.*337 × 10^−7^)(93*,* 834) +
> (1*.*003 × 10^−8^)(911*,* 228)

= 4*.*170 × 10−9

> 14*,* 479*,* 175

transfer *U* = *[ks,o]{.underline} U* = (8*.*023 × 10−6)(8959) = 17 236
860

*o ko*

> *s* 4*.*170 × 10−9 *, ,*
>
> *U~o~* = 33*,* 324*,* 832
>
> Compartment U
>
> s 8,959
>
> u 1,608,797
>
> v 11,479,175

sys. total 1,157,848

o 33,324,832

Checking atom balance

Deposition *D* = (*D~NP~* + *D~T~* ~−*B*~ + *T~P~* )*N*(0) = (0*.*3 +
0*.*08 + 0*.*5)(239*,* 813*,* 795) = 151*,* 082*,* 691

  -----------------------------------------------------------------------
  Respiratory system                         1,017,118
  ------------------------------------------ ----------------------------
  Gastrointestinal tract                     72,932

  Systemic                                   1,157,848

  Excretion                                  148,834,794

  Total                                      151,082,691
  -----------------------------------------------------------------------

> Transfer compartment disintegrations are apportioned to organs/tissue
> by mass.
>
> Adjustments
>
> Transformations are removed from liver and
>
> *U*(transfer → liver) =*U*
>
> [*m*liver]{.underline}

*s m*total body

> added to other to obtain total body amount based on mass.
>
> *U* transfer other *U [m]{.underline}*[other]{.underline}

( → ) = *~s~*

*m*total body

> *U*(liver → total body) = [*U*other]{.underline} *m*~liver~
>
> =27*,* 521

*m*other

+---------+--------+------------+-------------+--------+---------+-----------+
| > Organ | Mass   | Adjustment | > U         |        | > Organ | U         |
+:========+========+:===========+:============+:=======+:========+===========+
| > total | 70,000 |            |             |        | > liver | 87,599    |
| > body  | g      |            |             |        |         |           |
+---------+--------+------------+-------------+--------+---------+-----------+
| > liver | 1800 g | 230        | > 115,119   |        | > total | 1,070,249 |
|         |        |            |             |        | > body  |           |
+---------+--------+------------+-------------+--------+---------+-----------+
| > other | 68,200 | 8729       | > 1,042,728 |        |         |           |
|         | g      |            |             |        |         |           |
+---------+--------+------------+-------------+--------+---------+-----------+

Source organ disintegrations

+---------------------------------------------+------------------------+
| > organ/tissue                              | > U                    |
+:============================================+========================+
| > lung                                      | > 1,003,621            |
+---------------------------------------------+------------------------+
| > stomach                                   | > 1,826                |
+---------------------------------------------+------------------------+
| > small intestine                           | > 6,940                |
+---------------------------------------------+------------------------+
| > upper large intestine                     | > 22,550               |
+---------------------------------------------+------------------------+
| > lower large intestine                     | > 41,616               |
+---------------------------------------------+------------------------+
| > liver                                     | > 87,599               |
+---------------------------------------------+------------------------+
| > total body                                | > 1,070,249            |
+---------------------------------------------+------------------------+

> [Disintegrations](file://localhost/C:/Users/CAPot/Dropbox/Internal_Dose/DICE_Class_2025/Lecture_4/Co_example.xlsx)
>
> []{#_bookmark42 .anchor}[Committed Effective Dose](#_bookmark3)

[SEE factors](#_bookmark42)

Outline

1

> [Numbers of disintegrations, U](#_bookmark8)

2

> [SEE factors](#_bookmark42)

3

> [Dose calculation](#_bookmark46)

4

> [ICRP-68 recycling example](#_bookmark50)

5

> SEE factors: Specific Effective Energy, g

MeV

×transformation

SEE(*T* ← *S*)*j* = ∑ [*Y~i~ E~i~* AF(*T* ← *S*)*Q~i~*]{.underline}

> *~i~ M~T~*
>
> *Y~i~* = yield of radiations of type *i* per transformations of
> radionuclide *j E~i~* = average or unique energy of radiation i in MeV

( ← )

> AF *T S ~i~* = fraction of energy absorbed in target organ *T* per
> emission of radi- ation *i* in *S*
>
> *Q~i~* = quality factor appropriate for radiation of type *i M~T~* =
> mass of target organ in g

![](media/image31.jpeg){width="3.1490365266841644in"
height="2.652956036745407in"}

> ![](media/image32.jpeg){width="2.57in" height="1.2925in"}
>
> Decay diagram and energies from ICRP-38 Specific absorbed fractions
> from ICRP-23
>
> ![](media/image33.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} ICRP-23 values are *specific* absorbed
> fractions, [^AF(*T*^ ^←*S*)^]{.underline}

*M*

> *T*
>
> ![](media/image34.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} absorbed fractions for α, β are
> typically 1 except for bone (not an issue for Co)
>
> ![](media/image35.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} for TB as source organ, fraction of β
> energy is *[^M^T]{.underline}* for each target T, *M~T~* divides out
> when this

*MTB*

> is substituted into SEE equation leaving *[^Y^i Ei]{.underline}*

∝

*M*

*TB*

> ![](media/image36.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} since AF e^−*µx*^ , logarithmic
> interpolation is appropriate and appears to have been used by ICRP
>
> [SEE
> Factors](file://localhost/C:/Users/CAPot/Dropbox/Internal_Dose/DICE_Class_2025/Lecture_4/Co_example.xlsx)
>
> []{#_bookmark46 .anchor}[Committed Effective Dose](#_bookmark3)

[Dose calculation](#_bookmark46)

Outline

1

> [Numbers of disintegrations, U](#_bookmark8)

2

> [SEE factors](#_bookmark42)

3

> [Dose calculation](#_bookmark46)

4

> [ICRP-68 recycling example](#_bookmark50)

5

Dose calculation, 1 Bq intake, dose coefficient in ^[Sv]{.underline}^

> [Dose calculation](#_bookmark46)

Bq

*H*~50*,T*~ = 1*.*6 × 10^−10^ ∑∑\[*U~S~* ∑ *SEE* (*T* ← *S*)*~i~* \]

S.  *j i j*

> calculate H~50~ for every target and source

1

> sum H~50~ over each target resulting in committed dose equivalents for
> each target tissue multiply H~50~ by weighting factors as appropriate

2

3

> sum weighted target doses to get committed effective dose equivalent

4

> [Dose
> calculation](file://localhost/C:/Users/CAPot/Dropbox/Internal_Dose/DICE_Class_2025/Lecture_4/Co_example.xlsx)

(CEDE =) ∑ *w~T~ H*~50*,T*~ = 1*.*6 × 10^−10^*w~T~* ∑∑\[*U~S~* ∑ *SEE*
(*T* ← *S*)*~i~* \]

T.  *S j i j*

> a value *w~T~* of 0.06 is applicable to each of the five organs or
> tissues of this remainder receiving the greatest dose equivalents and
> the exposure of all other tissues in this group is neglected

ICRP Publication 30, Annals of the ICRP Vol. 2, No. 3--4

> significant target: *w~T~ H*~50*,T*~ ≥ 0*.*1(*w~T~ H*~50*,T*~ )*~max~*
>
> "Remainder" is the name given*. . .*

(a) the metabolic model;

ICRP Publication 30, Supplement 1, Annals of the ICRP Vol. 3, No. 1--4

> [Dose calculation](#_bookmark46)
>
> Did the ICRP do what it says?

(b) the GI tract model; and

(c) the table of weighting factors

> The committed dose equivalent assigned to the "Remainder" is the
> maximum committed dose equivalent in any target organ or tissue*. .
> .*, which is not included in (a), (b), and (c) above. . . a weighting
> factor of 0.6, 0.12, 0.18, 0.24, or 0.30 is given*. . .* determined by
> the number of target organs and tissues. . . , which are not
> eliminated under the 10% rule or included in (a), (b), and
>
> (c)*. . .*
>
> Charles "Gus" Potter, PhD, CHP (DICE Internal Dosimetry Course) [Dose
> Coefficient Derivation](#_bookmark0) July 28--31, 2025 46 / 53

Resulting quantities, ALI and DAC

> [Dose calculation](#_bookmark46)

*.* ×

> Dose conversion, ICRP-30 rule 8 89 10^−9^ Sv/Bq Dose conversion,
> ICRP-30 supplement rule 7*.*64 × 10^−9^ Sv/Bq

ALI, 0.05/DC 6*.*6 × 10^6^ Bq

> DAC, ALI/2400 m^3^ 2700 Bq/m^3^

50*,T .* ×

> Maximum H 3 6 10^−8^, lung
>
> ALI, 0.5/DC(lung) 1*.*4 × 10^7^
>
> []{#_bookmark50 .anchor}[Committed Effective Dose](#_bookmark3)

[ICRP-68 recycling example](#_bookmark50)

Outline

1

> [Numbers of disintegrations, U](#_bookmark8)

2

> [SEE factors](#_bookmark42)

3

> [Dose calculation](#_bookmark46)

4

> [ICRP-68 recycling example](#_bookmark50)

5

> ![](media/image46.jpeg){width="3.4966655730533684in"
> height="2.1333333333333333in"}
> ![](media/image47.png){width="2.2968744531933507in"
> height="1.9979166666666666in"}
>
> ![](media/image48.jpeg){width="2.8634372265966754in"
> height="1.725624453193351in"}
> ![](media/image49.jpeg){width="2.894478346456693in" height="0.6475in"}
>
> ![](media/image50.jpeg){width="2.908124453193351in"
> height="2.7328116797900264in"}

*U* = *N* (0) ∏ *k*

*n*−1

> *λ*(1− e−*kj* 50 y)
>
> ∑ *[k~j~]{.underline}*

*n*

∏

> S 1

*p*=1

> *p,p*+1
>
> *j*=1
>
> *n p*=1*,p*≠*j*

(*k~p~* − *k~j~* )

= *n* ⎡⎢

> ∏*n*−1 *kp,p*+1 ⎤⎥ *λ*(1 − e−*kj* 50 y)
>
> *U*~S~ *N*~1~(0) ∑⎢
>
> *p*=1
>
> *n*

⎥

> *j*=1 ⎢⎣ ∏*p*=1*,p*≠*j* (*kp* − *kj* ) ⎥⎦ *kj*
>
> *U* = *N*(0) ∑*^n^ C λ*(1 − e*γj* 50 *y* )
>
> (Eigenvalues are negative.)
>
> S *j*

*j*=1

> −*γ~j~*

[Am R
script](file://localhost/C:/Users/CAPot/Dropbox/Internal_Dose/DICE_Class_2025/Lecture_4/Am_script_full_names.R)

[Am DCF
calculation](file://localhost/C:/Users/CAPot/Dropbox/Internal_Dose/DICE_Class_2025/Lecture_4/Us_final_TW.xlsx)

> ![](media/image52.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} It is possible to calculate dose
> coefficients, although you likely will never have to.

[ICRP-68 recycling example](#_bookmark50)

Summary

> ![](media/image53.png){width="6.1804461942257215e-2in"
> height="6.1804461942257215e-2in"} Unusual circumstances such as
> wounds, punctures
>
> ![](media/image54.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} Kinetics are simple for ICRP-30, much
> of ICRP-60 (68) ![](media/image55.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} More complex models require
> code/application
>
> ![](media/image56.png){width="6.1804461942257215e-2in"
> height="6.1804461942257215e-2in"} Eigenvalue/eigenvector methods
>
> ![](media/image57.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} DCFs determined from OIR system using
> the same methodology
