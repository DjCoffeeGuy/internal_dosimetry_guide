Compartmental Analysis

Like I wanted to do math today*. . .*

Charles "Gus" Potter, PhD, CHP

DICE Internal Dosimetry Course

July 28--31, 2025

> [First Order Linear Differential Equations](#_bookmark4)
> ![](media/image3.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Single-compartmental
> model](#_bookmark8)
>
> Outline

1

> ![](media/image4.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Systems of
> compartments](#_bookmark13)
>
> ![](media/image5.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Eigenvalues and
> Eigenvectors](#_bookmark18)
>
> [Examples and their solutions](#_bookmark25)
> ![](media/image7.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Two-compartment:
> Tritium](#_bookmark26)

2

> ![](media/image8.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Iodine---three compartments with
> recycling.](#_bookmark35)
> ![](media/image9.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Catenary kinetics and retention
> function](#_bookmark40)
>
> [Continuous Intake](#_bookmark44)

3

> *k* ►
>
> Rate constants describe decay or movement of material.
>
> *N*(*t* )
>
> λ: radioactive decay constant.
>
> *A*(*t* ) = *A*(0) e^−*λt*^
>
> *λ* = *ln*(2)

*T*

> T: radioactive half-life
>
> *K~i~* : biological removal from compartment *i*
>
> *A~i~* (*t* ) = *A~i~* (0) e^−*K*^*i t*

*Ki* = *ln*(2)

*T~i~*

> *T~i~* : removal half life (biological half-life)

![](media/image1.jpeg){width="0.4094477252843395in"
height="0.19684930008748908in"}*k~i~* : total removal from compartment
*i λ K~i~*

= +

*k~i,j~* : translocation rate constant from compartment *i* to
compartment *j*

*k* ►

> The ICRP has used compartmental modeling since the first determination
> of MPCs prior to ICRP-2
>
> *N*(*t* )
>
> Single compartment (ICRP-2)
>
> **/**
>
> /
>
> *N*~2~(*t* )
>
> *N*~1~(*t* )

*k*2*,*3

◄

i,.

*k*3*,*1

*k*~3~

> *N*~3~(*t* )
>
> / ►
>
> *k k*

**/**

> *k*2// ►
>
> 1 1*,*2

**/** **/**

+-------------------------+-----------------+-------------------------+
| > *N*~1~(*t* )          | > /             | > *N*~2~(*t* )          |
|                         | >               |                         |
|                         | > / ►           |                         |
|                         +-----------------+                         |
|                         | > *k*1\"\"      |                         |
|                         | > *k*1*,*2      |                         |
|                         | >               |                         |
|                         | > \"\"          |                         |
+=========================+=================+=========================+

/

> **\"\"**R
>
> Multi-compartment (ICRP-30)
>
> [/ ►]{.underline}
>
> *k*2\"\" *k*2*,*3
>
> \"\"
>
> **\"\"**R /
>
> /
>
> /�/Recycling (ICRP-30 and forward)
>
> []{#_bookmark4 .anchor}[First Order Linear Differential
> Equations](#_bookmark4)
> ![](media/image11.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Single-compartmental
> model](#_bookmark8)

[First Order Linear Differential Equations](#_bookmark4)

Outline

1

> ![](media/image12.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Systems of
> compartments](#_bookmark13)
>
> ![](media/image13.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Eigenvalues and
> Eigenvectors](#_bookmark18)
>
> [Examples and their solutions](#_bookmark25)
> ![](media/image15.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Two-compartment:
> Tritium](#_bookmark26)

2

> ![](media/image16.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Iodine---three compartments with
> recycling.](#_bookmark35)
> ![](media/image17.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Catenary kinetics and retention
> function](#_bookmark40)
>
> [Continuous Intake](#_bookmark44)

3

Linear differential equations are of the form:

The linear operator *L* is defined as:

> [First Order Linear Differential Equations](#_bookmark4)
>
> Linear differential equations are functions of equations and their
> derivatives.

where *L* is a *linear operator*, *f* (

*Ly* (*t* ) = *f* (*t* )

solving.

*t* ) is a given function and *y* (

*t* ) is the function for which we are

*L* (

*n*

*y* ) ≡

d *y*

> d*tn*

*n*

\+ *A*~1~(

*t* )

d *y*

> d*tn*−1

*n*−1

\+ ⋯ + *A* (

[d*y*]{.underline}

*n* 1

−

*t* ) + *A* (

d*t*

*n*

where *n* is the *order* of the equation and the functions *A~i~* are
arbitrary functions.

*t* )

*y*

> []{#_bookmark7 .anchor}A first-order linear differential equation
> where n=1 is of the form:
>
> [First Order Linear Differential Equations](#_bookmark4)
>
> The generalized equation for first-order linear DQs is more complex
> than is needed for internal dosimetry systems.
>
> [d*y*]{.underline} + *A*(*t* )*y* = *f* (*t* )

d*t*

> or, in terms of x,
>
> where the general solution is:
>
> with C as a constant, and
>
> *y* ^′^ + *p*(*x* )*y* = *q*(*x* )
>
> *y* = ∫ *u*(*x* )*q*(*x* ) d*x* + *C*

*u*(*x* )

> *u*(*x* ) = exp (∫ *p*(*x* ) d*x* )
>
> ![](media/image1.jpeg){width="0.40781167979002625in"
> height="0.1822911198600175in"}
>
> []{#_bookmark8 .anchor}[First Order Linear Differential
> Equations](#_bookmark4)
> ![](media/image3.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Single-compartmental
> model](#_bookmark8)

[First Order Linear Differential Equations](#_bookmark4)
[Single-compartmental model](#_bookmark8)

Outline

1

> ![](media/image12.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Systems of
> compartments](#_bookmark13)
>
> ![](media/image13.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Eigenvalues and
> Eigenvectors](#_bookmark18)
>
> [Examples and their solutions](#_bookmark25)
> ![](media/image15.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Two-compartment:
> Tritium](#_bookmark26)

2

> ![](media/image16.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Iodine---three compartments with
> recycling.](#_bookmark35)
> ![](media/image17.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Catenary kinetics and retention
> function](#_bookmark40)
>
> [Continuous Intake](#_bookmark44)

3

> *k*~1~ ►
>
> [First Order Linear Differential Equations](#_bookmark4)
> [Single-compartmental model](#_bookmark8)
>
> Example: A single compartment model where the rate of change is
> proportional to the magnitude (see slide 3).
>
> *N*~1~(*t* )
>
> The constant *k*~1~ defines the probability of one of a population of
> atoms removed from the system per unit time:
>
> [d*N*1]{.underline} = −*k*~1~*N*~1~

d*t*

> Conceptually, this means that the number of atoms per unit time is
> decreasing proportionally to the number of atoms in the population.
> This can be rewritten:
>
> [d*N*1]{.underline} + *k*~1~*N*~1~ = 0

d*t*

> Substituting:
>
> *u*(*x* ) = exp (∫ *p*(*x* ) d*x* )
>
> *y* = ∫ *u*(*x* )*q*(*x* ) d*x* + *C*

*u*(*x* )

> *p*(*t* ) = *k*~1~ *q*(*t* ) = 0

*u*(*t* ) = exp (∫ *k*~1~ d*t* ) = e*^k^*1 *t*

> [First Order Linear Differential Equations](#_bookmark4)
> [Single-compartmental model](#_bookmark8)
>
> This can be (easily?) solved using the general solution from slide
> [7.](#_bookmark7)
>
> *u*(*t* ) = exp (∫ *k*~1~ d*t* ) = exp(*k*~1~*t* )
>
> *N* = ∫ e*^k^*1 *t* × (0) d*t* + *C*

e*k*~1~*t*

> ![](media/image1.jpeg){width="0.40625in"
> height="0.19531167979002625in"}
>
> *N* = *C* e^−*k*^1 *t*
>
> *k*~1~ ►
>
> [First Order Linear Differential Equations](#_bookmark4)
> [Single-compartmental model](#_bookmark8)
>
> The arbitrary constant *C* is determined by application of boundary
> conditions.
>
> *N*~1~(*t* )
>
> Boundary conditions define known values at a particular instance in
> time or space: At time *t* 0, we define a number of atoms *N*~1~ =
> *N*~1~(0):

=

> *N*1 0 *C* e−*k*~1~(0)

( ) =

> *N*~1~(0) = *C*
>
> Therefore,
>
> *N*~1~ = *N*~1~(0) e^−*k*^1 *t*
>
> ![](media/image1.jpeg){width="0.40625in"
> height="0.19531167979002625in"}
>
> **/** **/**
>
> [First Order Linear Differential Equations](#_bookmark4)
> [Single-compartmental model](#_bookmark8)
>
> Compartment content is determined by solving the combined rate of
> atoms entering and exiting for number of atoms.

+-------------------------+-----------------+-------------------------+
| > *N*~1~(*t* )          | > /             | > *N*~2~(*t* )          |
|                         | >               |                         |
|                         | > / ►           |                         |
|                         +-----------------+                         |
|                         | > *k*1\"\"      |                         |
|                         | > *k*1*,*2      |                         |
|                         | >               |                         |
|                         | > \"\"          |                         |
+=========================+=================+=========================+

> /

**\"\"**R

> [/ ►]{.underline}
>
> *k*2\"\" *k*2*,*3

\"\"

> **\"\"**R

d*t ^,^*

d*N*2(*t* ) = *k*~1~ ~2~*N*~1~(*t* ) − *k*~2~*N*~2~(*t* )

> = -
>
> rate in which they exit by all pathways.
>
> rate that atoms enter---from compartment 1 in this case
>
> rate of change of number of atoms in compartment 2
>
> []{#_bookmark13 .anchor}[First Order Linear Differential
> Equations](#_bookmark4)
> ![](media/image11.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Single-compartmental
> model](#_bookmark8)

[First Order Linear Differential Equations](#_bookmark4) [Systems of
compartments](#_bookmark13)

Outline

1

> ![](media/image4.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Systems of
> compartments](#_bookmark13)
>
> ![](media/image13.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Eigenvalues and
> Eigenvectors](#_bookmark18)
>
> [Examples and their solutions](#_bookmark25)
> ![](media/image15.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Two-compartment:
> Tritium](#_bookmark26)

2

> ![](media/image16.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Iodine---three compartments with
> recycling.](#_bookmark35)
> ![](media/image17.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Catenary kinetics and retention
> function](#_bookmark40)
>
> [Continuous Intake](#_bookmark44)

3

![](media/image1.jpeg){width="0.40625in" height="0.19531167979002625in"}

[First Order Linear Differential Equations](#_bookmark4) [Systems of
compartments](#_bookmark13)

Harry Bateman

> ![](media/image21.jpeg){width="1.7795833333333333in"
> height="2.25413823272091in"}Bateman, H. (1910). "The solution of a
> system of differential equations occurring in the theory of
> radioactive transformations." Proceedings of the Cambridge
> Philosophical Soci- ety, 15, 423--427
>
> []{#_bookmark16 .anchor}**/** **/**
>
> [First Order Linear Differential Equations](#_bookmark4) [Systems of
> compartments](#_bookmark13)
>
> A *system* of compartments and equations mathematical represents all
> compartments.

+-------------------------+-----------------+-------------------------+
| > *N*~1~(*t* )          | > /             | > *N*~2~(*t* )          |
|                         | >               |                         |
|                         | > / ►           |                         |
|                         +-----------------+                         |
|                         | > *k*1\"\"      |                         |
|                         | > *k*1*,*2      |                         |
|                         | >               |                         |
|                         | > \"\"          |                         |
+=========================+=================+=========================+

> /
>
> d*N*1(*t* ) = −*k*~1~*N*~1~(*t* )

d*t*

**\"\"**R

> [/ ►]{.underline}
>
> *k*2\"\" *k*2*,*3

\"\"

> **\"\"**R
>
> *N*^′^ = −*k N*

1

1

1

> d*N*~2~(*t* )
>
> *k N* (*t* ) − *k N* (*t* )
>
> *N*′ = *k*1*,*2*N*1 − *k*2*N*2

d*t* =

> 1*,*2 1
>
> 2 2 2
>
> *N*~2~(*t* ) = [*k*1*,*2]{.underline} ( e^−*k*^1 *t* − e^−*k*^2 *t* )

*k*~2~ − *k*~1~

> **/** **/**
>
> [First Order Linear Differential Equations](#_bookmark4) [Systems of
> compartments](#_bookmark13)
>
> The system on slide [15](#_bookmark16) can be rewritten in matrix
> form.

+-------------------------+-----------------+-------------------------+
| > *N*~1~(*t* )          | > /             | > *N*~2~(*t* )          |
|                         | >               |                         |
|                         | > / ►           |                         |
|                         +-----------------+                         |
|                         | > *k*1\"\"      |                         |
|                         | > *k*1*,*2      |                         |
|                         | >               |                         |
|                         | > \"\"          |                         |
+=========================+=================+=========================+

> /

**\"\"**R

> (*N*′ ) = (−*k*1 0 )(*N*1)
>
> [/ ►]{.underline}
>
> *k*2\"\" *k*2*,*3
>
> \"\"
>
> **\"\"**R

1

> ′ *k*1*,*2 −*k*2 *N*2

*N*

2

**N**^′^ = **kN**

> []{#_bookmark18 .anchor}[First Order Linear Differential
> Equations](#_bookmark4)
> ![](media/image11.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Single-compartmental
> model](#_bookmark8)

[First Order Linear Differential Equations](#_bookmark4) [Eigenvalues
and Eigenvectors](#_bookmark18)

Outline

1

> ![](media/image12.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Systems of
> compartments](#_bookmark13)
>
> ![](media/image5.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Eigenvalues and
> Eigenvectors](#_bookmark18)
>
> [Examples and their solutions](#_bookmark25)
> ![](media/image15.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Two-compartment:
> Tritium](#_bookmark26)

2

> ![](media/image16.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Iodine---three compartments with
> recycling.](#_bookmark35)
> ![](media/image17.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Catenary kinetics and retention
> function](#_bookmark40)
>
> [Continuous Intake](#_bookmark44)

3

> []{#_bookmark20 .anchor}We can define eigenvalues *γ* and eigenvectors
> **v** for a matrix **k** such that:
>
> [First Order Linear Differential Equations](#_bookmark4) [Eigenvalues
> and Eigenvectors](#_bookmark18)
>
> There is a matrix solution for a system where characteristic
> parameters, *eigenvalues* and *eigenvectors*, are used.

**kv** = *γ***v**

> where *γ* is a scalar quantity (eigenvalue) and **v** is a vector
> quantity corresponding to *γ*
>
> (eigenvector) with the number of elements equal to the number of rows
> (or columns) of the matrix:

( − =

> **kv** *γ***v 0 k** − *γ***I**)**v** = **0**
>
> This only has nonzero solutions if:
>
> det(**k** − *γ***I**) = 0
>
> The number of eigenvalues and eigenvectors is the same as the number
> of compartments in the system. The solutions are of the form:
>
> [First Order Linear Differential Equations](#_bookmark4) [Eigenvalues
> and Eigenvectors](#_bookmark18)
>
> Eigenvalues and eigenvectors are used to provide a solution to the
> sytem.

*v*21

*N*(*t* ) = *c*~1~ (*v*11) e*^γ^*1 *t* + *c*~2~ (*v*12) e*^γ^*2 *t*

> or
>
> *v*22

*N*~1~(*t* ) = *c*~1~*v*~11~ e*^γ^*1 *t* + *c*~2~*v*~12~ e*^γ^*2 *t*

*N*~2~(*t* ) = *c*~1~*v*~21~ e*^γ^*1 *t* + *c*~2~*v*~22~ e*^γ^*2 *t*

> Coefficients *ci* are determined from boundary conditions

det(**k** − *γ***I**) = 0

> [First Order Linear Differential Equations](#_bookmark4) [Eigenvalues
> and Eigenvectors](#_bookmark18)
>
> Eigenvalues can be determined by solving for the determinant of the
> last equation on slide [18](#_bookmark20)
>
> det (*k*1*,*1 − *γ k*1*,*2

*k*2*,*1 *k*2*,*2 − *γ*

> ) = 0
>
> = (*k*~1*,*1~ − *γ*) (*k*~2*,*2~ − *γ*) − *k*~2*,*1~*k*~2*,*2~
>
> *γ*2 + *k*1*,*1*k*2*,*2 − *k*1*,*1*γ* − *k*2*,*2*γ* − *k*2*,*1*k*1*,*2
> = 0
>
> *γ*2 − (*k*1*,*1 + *k*2*,*2) *γ* + (*k*1*,*1*k*2*,*2 −
> *k*2*,*1*k*1*,*2) = 0

[]{#_bookmark24 .anchor}0 *ax* ^2^ *bx c*

> [First Order Linear Differential Equations](#_bookmark4) [Eigenvalues
> and Eigenvectors](#_bookmark18)
>
> For two compartments one can use the binomial theorem.

= + +

> For such a binomial, two solutions exist and are defined as:

−*b* ± √*b*2 − 4*ac*

> *γ* = 2*a*
>
> *γ* = − (*k*~1*,*1~ + *k*~2*,*2~) ±

2(1)

√(*k*1*,*1 + *k*2*,*2)2 − 4(1) (*k*1*,*1*k*2*,*2 − *k*1*,*2*k*2*,*1)

> []{#_bookmark25 .anchor}[First Order Linear Differential
> Equations](#_bookmark4)
> ![](media/image11.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Single-compartmental
> model](#_bookmark8)

[Examples and their solutions](#_bookmark25)

Outline

1

> ![](media/image12.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Systems of
> compartments](#_bookmark13)
>
> ![](media/image13.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Eigenvalues and
> Eigenvectors](#_bookmark18)
>
> [Examples and their solutions](#_bookmark25)
> ![](media/image15.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Two-compartment:
> Tritium](#_bookmark26)

2

> ![](media/image16.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Iodine---three compartments with
> recycling.](#_bookmark35)
> ![](media/image17.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Catenary kinetics and retention
> function](#_bookmark40)
>
> [Continuous Intake](#_bookmark44)

3

> []{#_bookmark26 .anchor}[First Order Linear Differential
> Equations](#_bookmark4)
> ![](media/image11.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Single-compartmental
> model](#_bookmark8)

[Examples and their solutions](#_bookmark25) [Two-compartment:
Tritium](#_bookmark26)

Outline

1

> ![](media/image12.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Systems of
> compartments](#_bookmark13)
>
> ![](media/image13.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Eigenvalues and
> Eigenvectors](#_bookmark18)
>
> [Examples and their solutions](#_bookmark25)
> ![](media/image7.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Two-compartment:
> Tritium](#_bookmark26)

2

> ![](media/image16.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Iodine---three compartments with
> recycling.](#_bookmark35)
> ![](media/image17.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Catenary kinetics and retention
> function](#_bookmark40)
>
> [Continuous Intake](#_bookmark44)

3

**/** λ

[Examples and their solutions](#_bookmark25) [Two-compartment:
Tritium](#_bookmark26)

> Tritium example---two compartments (ICRP-30).

+-------------------------+-----------------+-------------------------+
| > Body Water (1)        | > /             | > Excreta (2)           |
|                         | >               |                         |
|                         | > / ►           |                         |
|                         +-----------------+                         |
|                         | > *k*1 *k*1*,*2 |                         |
+=========================+=================+=========================+

> **/** λ

/

> [►]{.underline}/
>
> *k*~2~

+------------------+--------------------+-----------------------------+
| > Pathway        | > Half Time        | > Rate Constant             |
+==================+:==================:+:===========================:+
|                  | > \(d\)            | > (d^−1^)                   |
+------------------+--------------------+-----------------------------+
| > k1*,*2         | > 10               | > 0*.*0693                  |
+------------------+--------------------+-----------------------------+

> λ 4480 1*.*55 10^−4^

×

> *k*~1~ 0*.*0695
>
> *k*~2~ 1*.*55 × 10^−4^

Term Equation Value

[Examples and their solutions](#_bookmark25) [Two-compartment:
Tritium](#_bookmark26)

a 1 1

[1*,*1]{.underline} [2*,*2 −]{.underline} *[.]{.underline}*

[b k]{.underline} [+ k]{.underline} [0]{.underline} [0695]{.underline}

> c -(k~1*,*1~ k~2*,*2~ - k~1*,*2~ k~2*,*1~) 1*.*08 × 10^−5^
>
> Substituting into the binomial equation on slide [21,](#_bookmark24)
> the eigenvalues are:
>
> *γ*~1~ = − 0*.*0695
>
> *γ*~2~ = − 1*.*55 × 10^−4^
>
> These values are equal to *k*~1~ and *k*~2~ as expected.

(**k** − *γ***I**)**v** = **0**

[Examples and their solutions](#_bookmark25) [Two-compartment:
Tritium](#_bookmark26)

> Eigenvectors are determined by solving the penultimate equation on
> slide [18.](#_bookmark20)
>
> *k* 0

(− ~1~ − *γ*

> *k*~1*,*2~ −*k*~2~ − *γ*

*v*21

((− ~1~ − *γ*) ~11~

)(*v*11) = 0

> *k v* 0
>
> *k*~1*,*2~*v*~11~ (−*k*~2~ − *γ*)*v*~21~

0

) = (0)

> *k v* 0

[Examples and their solutions](#_bookmark25) [Two-compartment:
Tritium](#_bookmark26)

> Eigenvectors are substituted.

((− ~1~ − *γ*) ~11~

> *k*~1*,*2~*v*~11~ (−*k*~2~ − *γ*)*v*~21~

*γ*~1~ = −*k*~1~

(−*k*~1~ + *k*~1~) *v*~11~ = 0

0 = 0

This is true for any number.

) = (0)

> *k*~1*,*2~*v*~11~ + (−*k*~2~ + *k*~1~) *v*~21~ = 0

0

> (−*k*~2~ + *k*~1~) *v*~21~ = −*k*~1*,*2~*v*~11~

*v*21 = [*k*1*,*2]{.underline}

*v*~11~ = 1

*v*~1~ = *c*~1~

1

[*k*1*,*2]{.underline}

(

)

*k*~2~−*k*~1~

*k*~2~ − *k*~1~

(−*k*~1~

> − *k*~2~) *v*~11~
>
> *k v* 0
>
> *k*~1*,*2~*v*~11~ (−*k*~2~ − *γ*)*v*~21~

[Examples and their solutions](#_bookmark25) [Two-compartment:
Tritium](#_bookmark26)

((− ~1~ − *γ*) ~11~

> *γ*~2~ = −*k*~2~
>
> = 0

) = (0)

> *k*~1*,*2~*v*~11~ + (−*k*~2~ + *k*~2~) *v*~21~ = 0

0

> *v*~11~ = 0

*v*~11~ = 0

> *v*~2~ = *c*~2~ (0)

1

> This does not define *v*~21~, so *v*~21~ can be any number.
>
> *v*~21~ = 1
>
> −1 (*N*~1~(0)) = *c*

Boundary conditions

[Examples and their solutions](#_bookmark25) [Two-compartment:
Tritium](#_bookmark26)

> To calculate *c*~1~*, c*~2~*,* boundary conditions are applied.

*N* (

at *t* -0:

*N* (

1

*t N* (

1

0

2

*t* ) = 0

)

*N*(*t* ) = *c*~1~ ( 1 ) e*^γ^*1 *t* + *c*~2~ (0) e*^γ^*2 *t*

> ( 1 ) + *c*
>
> 1
>
> \(0\)
>
> 0 ^1^ −1 ^2^ 1
>
> *N*(*t* ) = *c*~1~
>
> 1
>
> [*k*1*,*2]{.underline}

(

> *k*~2~−*k*~1~

) e*^γ^*1 *t* + *c*~2~

\(0\) e*^γ^*2 *t*

> *N*~1~(0) = *c*~1~ + 0 *c*~2~ *N*~2~(0) = −*c*~1~ + *c*~2~
>
> [*k*~1*,*2~]{.underline} = [0*.*0693]{.underline} = −1

1

> *c*~1~ = *c*~2~ = *N*~1~(0)
>
> *k*~2~ − *k*~1~ 1*.*55 × 10−4 − 0*.*0695
>
> −1 1

Final equations:

In terms of activity (*A* = *Nλ*):

[Examples and their solutions](#_bookmark25) [Two-compartment:
Tritium](#_bookmark26)

*N*(*t* ) = *N*~1~(0) ( 1 ) e*^γ^*1 *t* + *N*~1~(0) (0) e*^γ^*2 *t*

> *N*~2~(*t* ) =*N*~1~(0) ( e^−*k*^2 *t* − e^−*k*^1 *t* )
>
> *N*~1~(*t* ) =*N*~1~(0) e^−*k*^1 *t*
>
> *A*~2~(*t* ) =*A*~1~(0) ( e^−*k*^2 *t* − e^−*k*^1 *t* )
>
> *A*~1~(*t* ) =*A*~1~(0) e^−*k*^1 *t*
>
> [R
> Code](file://localhost/C:/Users/CAPot/Dropbox/Internal_Dose/DICE_Class_2025/Lecture_2/H-3_Example.R)
>
> Tritiated water is quickly incorporated into body fluids, whether
> inhaled or ingested.

[Examples and their solutions](#_bookmark25) [Two-compartment:
Tritium](#_bookmark26)

> Activity equations can be used to find intake.
>
> *A*~1~(*t* ) = *A*~1~(0) (e^−*k*^1 *t* = activity) of ^3^H in body
> water

*A*~2~(*t*

*A*~1~(0)

e−*k*~2~*t* − e−*k*~1~*t*

= activity of ^3^H in all urine excreted since t=0

> To find intake from spot sample of urine:
>
> ![](media/image26.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} volume of body water in reference man
> = 42 l
>
> ![](media/image27.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} concentration of ^3^H in body water
> \[^3^H\]~bw~(*t* ) = [*^A^*1 (*t*)]{.underline}

42 l

> ![](media/image28.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"}assumption: concentration of ^3^H in
> urine \[^3^H\]~u~(*t* ) = \[^3^H\]~bw~(*t* ) at time *t*

\[3*H*\] (*t* ) = *A*~1~(*t* ) = *A*~1~(0) e^−*k*^1 *t*

c

42 l

42 l

intake = *A* (0) = \[3*H*\]c(*t* ) × 42 l

1

e−*k*~1~*t*

> []{#_bookmark35 .anchor}[First Order Linear Differential
> Equations](#_bookmark4)
> ![](media/image11.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Single-compartmental
> model](#_bookmark8)

[Examples and their solutions](#_bookmark25) [Iodine---three
compartments with recycling.](#_bookmark35)

Outline

1

> ![](media/image12.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Systems of
> compartments](#_bookmark13)
>
> ![](media/image13.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Eigenvalues and
> Eigenvectors](#_bookmark18)
>
> [Examples and their solutions](#_bookmark25)
> ![](media/image15.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Two-compartment:
> Tritium](#_bookmark26)

2

> ![](media/image8.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Iodine---three compartments with
> recycling.](#_bookmark35)
> ![](media/image17.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Catenary kinetics and retention
> function](#_bookmark40)
>
> [Continuous Intake](#_bookmark44)

3

> 0.3 ►
>
> [Examples and their solutions](#_bookmark25) [Iodine---three
> compartments with recycling.](#_bookmark35)
>
> Recycling kinetics---compartments loop
>
> Thyroid T = 80 d
>
> Blood
>
> T = 0.25 d
>
> \"\"I\"\"

\"\"

/

> 0.9 //
>
> d*Nblood* (*t* ) =*kROB blood NROB* (*t* ) − *kblood Nblood* (*t* )
>
> \"\"
>
> \"\" /�/

+---------------------------------------------------------------------------+
| > Rest of Body                                                            |
| >                                                                         |
| > T = 12 d                                                                |
+=====================================+=====================================+
|                                     | > 0.1                               |
|                                     |                                     |
|                                     | .,.                                 |
+-------------------------------------+-------------------------------------+

*,*

> d*Nthyroid* (*t* ) =

d*t*

d*t*

*kblood,thyroid Nblood*

> ( ) − ( )

*t*

*kthyroid Nthyroid*

*t*

> 0.7

d*t*

> .,.
>
> d*N~ROB~*(*t* ) =*k*

*thyroid,ROB*

*Nthyroid*

(*t* ) − *k~ROB~*

![](media/image1.jpeg){width="0.4094477252843395in"
height="0.19684930008748908in"}*NROB*

(*t* )

> ′

⎛ *N*

> *blood*

(*t* ) ⎞

> ⎛ −*kblood* 0 *kROB,blood* ⎞ ⎛ *Nblood* ⎞

⎜*N*^′^

*thyroid*

> *ROB*
>
> (*t* )⎟ = ⎜*kblood,thyroid* −*kthyroid* 0
>
> ⎟ ⎜*Nthyroid* ⎟

⎝ *N*′

> (*t* ) ⎠ ⎝
>
> 0 *kthyroid,ROB* −*kROB*
>
> ⎠ ⎝ *NROB* ⎠
>
> Constant Formula Value [^1^]{.underline}

*days*

> [*Ln*(2)]{.underline}

*λ*

> 59*.*4
>
> *kblood* [log(2)]{.underline}

0*.*25

> *kthyroid* [log(2)]{.underline}

80

> *kROB* [log(2)]{.underline}

12

> 0.0117
>
> 2.78
>
> 0.0203
>
> 0.0694
>
> *kblood,thyroid fblood,thyroid kblood* 0.832
>
> [Examples and their solutions](#_bookmark25) [Iodine---three
> compartments with recycling.](#_bookmark35)
>
> *kthyroid,ROB fthyroid,ROBkthyroid* 0.00866
>
> *kROB,blood fROB,blood kROB* 0.0520
>
> [R
> Code](file://localhost/C:/Users/CAPot/Dropbox/Internal_Dose/DICE_Class_2025/Lecture_2/Iodine_example.R)

*N*blood(*t* ) = *N*blood(0) (1*.*00 e−2*.*78*t* − 9*.*37 × 10−4
e−0*.*0721*t* + 9*.*00 × 10−4 e−0*.*0177*t* )

> [Examples and their solutions](#_bookmark25) [Iodine---three
> compartments with recycling.](#_bookmark35)

*N*thyroid(*t* ) = *N*blood(0) (−0*.*301 e−2*.*78*t* + 0*.*0150
e−0*.*721*t* + 0*.*286 e−0*.*0177*t* )

*N*~ROB~(*t* ) = *N*~blood~(0) (9*.*61 × 10^−4^ e^−2*.*78*t*^ − 0*.*0489
e^−0*.*0721*t*^ + 0*.*0479 e^−0*.*0177*t*^ )

> As with tritiated water, iodine is quickly absorbed into the
> bloodstream, whether inhaled or ingested.
>
> [Examples and their solutions](#_bookmark25) [Iodine---three
> compartments with recycling.](#_bookmark35)
>
> Activity equations can be used to determine intake.

*N*~thyroid~(*t* ) = *N*(0) (−0*.*301 e^−2*.*78*t*^ + 0*.*0150
e^−0*.*721*t*^ + 0*.*286 e^−0*.*0177*t*^ )

> By activity, *A*~thyroid~ = *N*~thyroid~*λ*

*A*~thyroid~(*t* ) = *A*(0) (−0*.*301 e^−2*.*78*t*^ + 0*.*0150
e^−0*.*721*t*^ + 0*.*286 e^−0*.*0177*t*^ )

> *A*(0) = *A*thyroid

(*t* ) (−0*.*301 e^−2*.*78*t*^ + 0*.*0150 e^−0*.*721*t*^ + 0*.*286
e^−0*.*0177*t*^ )−1

> []{#_bookmark40 .anchor}[First Order Linear Differential
> Equations](#_bookmark4)
> ![](media/image11.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Single-compartmental
> model](#_bookmark8)

[Examples and their solutions](#_bookmark25) [Catenary kinetics and
retention function](#_bookmark40)

Outline

1

> ![](media/image12.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Systems of
> compartments](#_bookmark13)
>
> ![](media/image13.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Eigenvalues and
> Eigenvectors](#_bookmark18)
>
> [Examples and their solutions](#_bookmark25)
> ![](media/image15.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Two-compartment:
> Tritium](#_bookmark26)

2

> ![](media/image16.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Iodine---three compartments with
> recycling.](#_bookmark35)
> ![](media/image9.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Catenary kinetics and retention
> function](#_bookmark40)
>
> [Continuous Intake](#_bookmark44)

3

> Two-compartment solution from tritium example:
>
> [Examples and their solutions](#_bookmark25) [Catenary kinetics and
> retention function](#_bookmark40)
>
> Generalized catenary kinetics equation with no recycling

*N*~2~(*t* ) = *N*~1~(0) [*k*1*,*2]{.underline} ( e^−*k*^1 *t* −
e^−*k*^2 *t* )

*k*~2~ − *k*~1~

> Retention function represents the fraction of an intake present in
> some organ(s) or tissue(s) at time *t* after single acute intake or
> beginning of continuous intake. Single acute intake retention function
> for 2nd compartment of catenary system is:

*r*~2~(*t* ) = *N*2(*t* ) = *k*1*,*2 ( e^−*k*^1 *t* − e^−*k*^2 *t* )

> Broken into exponential terms:
>
> *N*~1~(0)
>
> *r* (*t* ) = *k*
>
> *k*~2~ − *k*~1~
>
> \[ e−*k*~1~*t*
>
> \+ e−*k*~2~*t* \]

2 1*,*2

> *k*~2~ − *k*~1~
>
> ![](media/image1.jpeg){width="0.4094477252843395in"
> height="0.19684930008748908in"}*k*~1~ − *k*~2~
>
> []{#_bookmark42 .anchor}*k*~1~*t* −*k*~2~*t*

*r* (*t* ) = *k* \[ e− + e \]

> [Examples and their solutions](#_bookmark25) [Catenary kinetics and
> retention function](#_bookmark40)

2

> Three-compartment solution is written:
>
> 1*,*2
>
> *k*~2~ − *k*~1~
>
> *k*~1~ − *k*~2~
>
> *k*~1~*t* −*k*~2~*t* −*k*~3~*t*

*r* (*t* ) = *k k* \[ e− + e + e \]

*n*

> 3 1*,*2 2*,*3 (*k*~2~ − *k*~1~)(*k*~3~ − *k*~1~) (*k*~1~ −
> *k*~2~)(*k*~3~ − *k*~2~) (*k*~1~ − *k*~3~)(*k*~2~ − *k*~3~)

*n*−1

*r* (*t* ) = ∏ *k* ∑

*n*

*p,p*+1

*j*=1

*p*=1

> e−*k~j~ t*

∏

(*k~p~* − *k~j~* )

*n p*=1*,p*≠*j*

> Catenary solution:
>
> [Examples and their solutions](#_bookmark25) [Catenary kinetics and
> retention function](#_bookmark40)
>
> Catenary vs. recycling solutions

*n*−1 *n*

> *rn* (*t* ) = ∏ *kp,p*+1 ∑ ∏*n*
>
> e−*k~j~ t*
>
> (*k* − *k* )

*p*

*j*

> Catenary solution:

*n*

*r~n~*(*t* ) = ∑ *C~j~* e^−*k*^*j t*

> Pi product is the same for each term, so:

*p*=1

*j*=1

*p*=1*,p*≠*j*

*j*=1

> where *k~j~* is total removal rate constant and *C~j~* is term-by-term
> bracketed quotient of pi products
>
> *r* (*t* ) = ∑ ∏ *k*

*n n*−1

> e−*k~j~ t*

*n*

> *j*=1 *p*=1
>
> *p,p*+1 *n p*=1*,p*≠*j*

(*k~p~* − *k~j~* )

> Recycling solution:
>
> *n*
>
> Term by term:

(

> *~n~* ⎡⎢

∏

> *n*−1 *p*

∏

*kp,p*+1 ⎤⎥

> *r~n~*(*t* ) = ∑ *C~j~* e*^γ^j t*

*j*=1

> *r~n~ t* ) = ∑⎢ *n* =1
>
> ⎥ e−*k~j~ t*
>
> where *γ* is an eigenvalue (negative) and *C~j~* are
>
> *j*=1 ⎢ ∏*p*=1*,p*≠*j*

⎣

*n*

(

> *k~p~* − *k~j~* ) ⎥⎦
>
> derived from eigenvectors and boundary conditions. The eigenvalues and
> eigenvectors
>
> ![](media/image1.jpeg){width="0.4094477252843395in"
> height="0.19684930008748908in"}*r~n~*(*t* ) = ∑ *C~j~* e^−*k*^*j t*

*j*=1

> are determined from the translocation rate constants of the
> [model.![](media/image29.png){width="5.258092738407699e-2in"
> height="3.8743438320209975e-2in"}
> ![](media/image30.png){width="2.7777777777777776e-2in"
> height="4.1666666666666664e-2in"}
> ![](media/image31.png){width="0.2222244094488189in"
> height="6.10903324584427e-2in"}
> ![](media/image32.png){width="0.2222244094488189in"
> height="6.385826771653544e-2in"}](#_bookmark42)
>
> []{#_bookmark44 .anchor}[First Order Linear Differential
> Equations](#_bookmark4)
> ![](media/image11.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Single-compartmental
> model](#_bookmark8)

[Continuous Intake](#_bookmark44)

Outline

1

> ![](media/image12.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Systems of
> compartments](#_bookmark13)
>
> ![](media/image13.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Eigenvalues and
> Eigenvectors](#_bookmark18)
>
> [Examples and their solutions](#_bookmark25)
> ![](media/image15.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Two-compartment:
> Tritium](#_bookmark26)

2

> ![](media/image16.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Iodine---three compartments with
> recycling.](#_bookmark35)
> ![](media/image17.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} [Catenary kinetics and retention
> function](#_bookmark40)
>
> [Continuous Intake](#_bookmark44)

3

> ![](media/image33.png){width="2.82873687664042in"
> height="1.9245363079615048in"}![](media/image34.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} continuous tritium intake

[Continuous Intake](#_bookmark44)

Continuous intake

= =

> ![](media/image35.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} T~1/2~ 4480 d, T~water~ 10 d
> ![](media/image36.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} constant intake rate
>
> ![](media/image37.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} intake begins at t=0
>
> ![](media/image38.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} intake ends at t=100 d

*P* [►]{.underline}

> *k*~1~ ►
>
> *P* constant intake rate, atoms/sec = *n*~1~ *T* where *n*~1~ total
> number of atoms intake and *T*
>
> *N*~1~(*t* )

= / = =

> duration of continuous intake

[Continuous Intake](#_bookmark44)

> This is in the form:
>
> for use of integrating factor
>
> [d*N*1]{.underline} = *P* − *k*~1~*N*~1~
>
> [d*N*1]{.underline} + *k*~1~*N*~1~ = *P*

d*t*

d*t*

> *y* ^′^ + *p*(*x* )*y* = *q*(*x* )

*p*(*t* ) = *k*~1~

> 0 = *k*1
>
> ∴

[Continuous Intake](#_bookmark44)

At *t* = 0,

> *[P]{.underline} [Ck]{.underline}*
>
> 1
>
> *k*~1~

\+

> *q*(*t* ) = *P*
>
> *u*(*t* ) = exp (∫ *k*~1~ d*t* ) = e*^k^*1 *t*

*Ck*~1~ = −*P*

and

> *P* (1 − e^−*k*^1 *t* ) =

*k*~1~

*N*~1~

*N*~1~ =

=

> e*^k^*1 *t P* d*t C*
>
> e*k*~1~*t*

∫ +

> *P* ^e^*k*1 *t* + *C*
>
> To obtain retention, *r* = [*n*1]{.underline} , so
>
> *n*~1~/*T* (1 − e^−*k*^1 *t* )

*N*~1~

> [*k*~1~]{.underline}
>
> e*k*~1~*t*

= +

*N*~1~ = *k*1

> *[P]{.underline} C* e−*k*~1~*t*
>
> *k*~1~
>
> = *[P]{.underline}* + [*Ck*1]{.underline} e−*k* 1*t*

![](media/image1.jpeg){width="0.4094477252843395in"
height="0.19684930008748908in"}and

*k*~1~*T*

1

*n*~1~

*k*~1~*T*

> = *n*~1~ (1 − e^−*k*^1 *t* )

*k*~1~ *k*~1~

> *r* (*t* ) = *N*1 [=](#_bookmark48) 1 − e−*k*1 *t*

[]{#_bookmark48 .anchor}At t=T,

[Continuous Intake](#_bookmark44)

> ![](media/image39.png){width="2.82873687664042in"
> height="1.9245363079615048in"}*r* (*t* ) = 1 − e−*k*1 *T*

1

*n*

*p,p*+1 *n*

> *p*=1*,p*≠*j*

*n n*−1

*r* (*t* ) = ∑ ∏ *k*

*j*=1 *p*=1

> *k*~1~*T*
>
> 1 − e−*k~j~ T*

*k~j~ T* ∏

(*k~p~* − *k~j~* )

> Exponential removal process follows.

*r* (*t* ) = 1 − e−*k*1 *T*

> e−*k*~1~(*t* −*T* )
>
> 1
>
> *n n*−1
>
> *k*~1~*T*
>
> (1 − e−*k~j~ T* ) e−*k~j~* (*t* −*T* )

*rn* (*t* ) = ∑ ∏ *kp,p*+1 *kj T* ∏*n*

*j*=1 *p*=1

*p*=1*,p*≠*j*

> (*k~p~* − *k~j~* )
>
> ![](media/image40.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} Biokinetic models range from simple to
> complex.

[Continuous Intake](#_bookmark44)

Summary

> ![](media/image41.png){width="6.1804461942257215e-2in"
> height="6.1804461942257215e-2in"} Depending on element, can range from
> one or two to dozens of compartments
> ![](media/image42.png){width="6.1804461942257215e-2in"
> height="6.1804461942257215e-2in"} May include recycling
>
> ![](media/image43.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} Biokinetic models are represented
> mathematically by systems of differential equations
>
> ![](media/image44.png){width="6.1804461942257215e-2in"
> height="6.1804461942257215e-2in"} Rate of change is proportional to
> content
>
> ![](media/image45.png){width="6.1804461942257215e-2in"
> height="6.1804461942257215e-2in"} Content is represented by functions
> of sums of exponential terms
> ![](media/image46.png){width="6.1804461942257215e-2in"
> height="6.1804461942257215e-2in"} Solution is or is similar to general
> kinetics equation
>
> ![](media/image47.png){width="7.67082239720035e-2in"
> height="7.67082239720035e-2in"} There are different ways of solving
> systems of differential equations
>
> ![](media/image48.png){width="6.1804461942257215e-2in"
> height="6.1804461942257215e-2in"} Brute force (integrating factor)
>
> ![](media/image49.png){width="6.1804461942257215e-2in"
> height="6.1804461942257215e-2in"} Matrix eigenvalues and eigenvectors
> ![](media/image50.png){width="6.1804461942257215e-2in"
> height="6.1804461942257215e-2in"} LaPlace transforms\...
