# Meta-analysis

Standardized mean differences (SMD) between pre-treatment and 12+ month post-treatment cognitive impairment measures is modeled with a multilevel mixed effects model.
Cognitive domain is modeled as a fixed effect, with one effect size for each of the 8 domains.
In our meta-analysis, we have multiple SMDs from each study
(one for each cognitive test reported).
Instead of modeling the random effect as a single parameter
(as we would if we only had one observed SMD per study),
we partition the random effect into variance components for observed SMD *i* and for study.
The two variance components allow for the computation of an intraclass correlation.
In addition, study-level mean age and years of education are included as covariates.

* Age is centered around a mean of 51.3.
* Education is centered around a mean of 14.5.

Therefore, the main effects from the models with these covariates are the estimates at the covariate means.

Mathematically, the model is represented as

<math xmlns="http://www.w3.org/1998/Math/MathML" display="block">
  <msub>
    <mi>y</mi>
    <mi>i</mi>
  </msub>
  <mo>=</mo>
  <munder>
    <mo>&#x2211;<!-- ??? --></mo>
    <mrow class="MJX-TeXAtom-ORD">
      <mi>j</mi>
      <mo>=</mo>
      <mn>1</mn>
    </mrow>
  </munder>
  <msub>
    <mi>&#x03B2;<!-- ?? --></mi>
    <mi>j</mi>
  </msub>
  <msub>
    <mi>x</mi>
    <mrow class="MJX-TeXAtom-ORD">
      <mi>i</mi>
      <mo>,</mo>
      <mtext>domain&#xA0;</mtext>
      <mi>j</mi>
    </mrow>
  </msub>
  <mo>+</mo>
  <msub>
    <mi>&#x03B3;<!-- ?? --></mi>
    <mtext>age</mtext>
  </msub>
  <msub>
    <mi>x</mi>
    <mrow class="MJX-TeXAtom-ORD">
      <mi>i</mi>
      <mo>,</mo>
      <mtext>age</mtext>
    </mrow>
  </msub>
  <mo>+</mo>
  <msub>
    <mi>&#x03B3;<!-- ?? --></mi>
    <mtext>education</mtext>
  </msub>
  <msub>
    <mi>x</mi>
    <mrow class="MJX-TeXAtom-ORD">
      <mi>i</mi>
      <mo>,</mo>
      <mtext>education</mtext>
    </mrow>
  </msub>
  <mo>+</mo>
  <msub>
    <mi>&#x03C3;<!-- ?? --></mi>
    <mi>i</mi>
  </msub>
  <mo>+</mo>
  <msub>
    <mi>&#x03C3;<!-- ?? --></mi>
    <mtext>study</mtext>
  </msub>
</math>

A second model to estimate a global SMD is

<math xmlns="http://www.w3.org/1998/Math/MathML" display="block">
  <msub>
    <mi>y</mi>
    <mi>i</mi>
  </msub>
  <mo>=</mo>
  <mi>&#x03B2;<!-- ?? --></mi>
  <mo>+</mo>
  <msub>
    <mi>&#x03B3;<!-- ?? --></mi>
    <mtext>age</mtext>
  </msub>
  <msub>
    <mi>x</mi>
    <mrow class="MJX-TeXAtom-ORD">
      <mi>i</mi>
      <mo>,</mo>
      <mtext>age</mtext>
    </mrow>
  </msub>
  <mo>+</mo>
  <msub>
    <mi>&#x03B3;<!-- ?? --></mi>
    <mtext>education</mtext>
  </msub>
  <msub>
    <mi>x</mi>
    <mrow class="MJX-TeXAtom-ORD">
      <mi>i</mi>
      <mo>,</mo>
      <mtext>education</mtext>
    </mrow>
  </msub>
  <mo>+</mo>
  <msub>
    <mi>&#x03C3;<!-- ?? --></mi>
    <mi>i</mi>
  </msub>
  <mo>+</mo>
  <msub>
    <mi>&#x03C3;<!-- ?? --></mi>
    <mtext>study</mtext>
  </msub>
</math>

Models were estimated using the `rma.mv()` function from the `metafor` package for R.


```r
citation("metafor")
```

```
## 
## To cite the metafor package in publications, please use:
## 
##   Viechtbauer, W. (2010). Conducting meta-analyses in R with the
##   metafor package. Journal of Statistical Software, 36(3), 1-48.
##   URL: http://www.jstatsoft.org/v36/i03/
## 
## A BibTeX entry for LaTeX users is
## 
##   @Article{,
##     title = {Conducting meta-analyses in {R} with the {metafor} package},
##     author = {Wolfgang Viechtbauer},
##     journal = {Journal of Statistical Software},
##     year = {2010},
##     volume = {36},
##     number = {3},
##     pages = {1--48},
##     url = {http://www.jstatsoft.org/v36/i03/},
##   }
```

An additional reference is

[Konstantopoulos, S. (2011)](http://onlinelibrary.wiley.com/doi/10.1002/jrsm.35/abstract), Fixed effects and variance components estimation in three-level meta-analysis. *Res. Synth. Method*, 2: 61-76. doi: 10.1002/jrsm.35

## Results

* Table of [pooled domain effects](https://github.com/benjamin-chan/CogImpAfterBreastCaACT#pooled-domain-effects)
* [Forest plot](https://github.com/benjamin-chan/CogImpAfterBreastCaACT/blob/master/Output/forest.png)
* [Funnel plot](https://github.com/benjamin-chan/CogImpAfterBreastCaACT/blob/master/Output/funnel.png)