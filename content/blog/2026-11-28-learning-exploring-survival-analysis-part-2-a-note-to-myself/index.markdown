---
title: "Learning & Exploring Survival Analysis Part 2: Competing Risk Model - A Note To Myself"
author: Ken Koon Wong
date: '2026-11-30'
slug: competing-risk
categories: 
- r
- R
- survival
- competing risk
- fine-gray
- cumulative incidence
- aalen-johansen
- cause-specific hazard
- tidycmprsk
- ggsurvfit
tags:
- r
- R
- survival
- competing risk
- fine-gray
- cumulative incidence
- aalen-johansen
- cause-specific hazard
- tidycmprsk
- ggsurvfit
excerpt: "Part 2 of my survival notes. What happens when patients passed away before the event we want to measure? Let's sprinkle a little bit of competing risk in our simulation and then learn how a few Fine-Gray steps can help us paint a clearer picture."
---

> Part 2 of my survival notes. What happens when patients passed away before the event we want to measure? Let's sprinkle a little bit of competing risk in our simulation and then learn how a few Fine-Gray steps can help us paint a clearer picture

## Motivations
In my [previous survival analysis blog](https://www.kenkoonwong.com/blog/survival/) I left "learn competing risk analysis with Fine-Gray model" as a next step, so here we are! I've seen Fine-Gray in papers many times and honestly I just took the subdistribution hazard ratio as "the HR, but adjusted for death". That turns out to be not quite right. 😅 I also thought the goal was to run Fine-Gray and check whether it "agrees" with the regular Cox model. Also not quite right. And when I was sure I understood how the cumulative incidence function treats a dead patient, I got the numerator and denominator backwards. 🤣 So these are truly messy notes. Now you know me, I'm the see it to believe kind of person, so let's simulate data where we know the truth, run all the models, and see for ourselves what question Fine-Gray actually answers, and when reading it as a treatment effect goes wrong. Let's go!

## Thought Process
Say our outcome of interest is `recurrence` and the competing risk is `death`: once a patient dies, the event of interest can never recur. We'll first observe how `KM goes wrong` when we censor deaths, then `extend our Part 1 simulation with a second clock for death`. Then we'll run `4 models`: (1) cumulative incidence with Aalen-Johansen, (2) cause-specific Cox for recurrence, (3) cause-specific Cox for death, (4) Fine-Gray for recurrence. We'll put it all together into an `interpretation table`.

## Objectives:
- [What Is A Competing Risk?](#cr)
  - [Why KM Overestimates](#km)
- [Simulate Recurrence With Death As Competing Risk](#sim)
- [The 4 Models](#models)
  - [Model 1: Cumulative Incidence (Aalen-Johansen)](#cif)
  - [Model 2: Cause-Specific Cox For Recurrence](#cs-rec)
  - [Model 3: Cause-Specific Cox For Death](#cs-death)
  - [Model 4: Fine-Gray](#fg)
- [What If Treatment Changes Death?](#scenarios)
- [How To Interpret: Putting It Together](#interpret)
- [Opportunities For Improvement](#opportunities)
- [Lessons Learnt](#lessons)

## What Is A Competing Risk? {#cr}
In regular survival analysis, censoring means "we stopped watching before the event happened" (end of study, lost to follow-up). The key assumption is that a censored patient is just like everyone else still at risk: if we had kept watching, they would go on to have the event at the same rate as those remaining.

Now think about death when our outcome is recurrence. If a patient passes at month 6, they are not temporarily unobserved. The event can never occur. Censoring them assumes they would have recurred at the same rate as the survivors. That is the competing risk problem.

### Why KM Overestimates {#km}
Let's do a tiny example by hand. 10 patients. In order to compare the same output as cumulative incidence function (CIF) (Aalen-Johansen), we will use 1 - KM instead. 

There are 2 steps to calculate CIF:

Step 1. Survival function: 
$$
\hat{S}(t) = \prod_{j:\, t_j \leq t} \left(1 - \frac{d_j}{n_j}\right)
$$
Step 2. CIF for event k:

$$
\widehat{\text{CIF}}\_k(t) = \sum_{j:\, t_j \le t} \hat S(t_{j-1}) \cdot \frac{d_j^{(k)}}{n_j}
$$
| t | Event | At Risk | KM | 1 - KM | S_cif | CIF | notes |
|---|---|---|---|---|---|---|---|
| 1 | A dies | 10 | 1-0/10=1 | 1-10/10=0 | 1x9/10 = 0.9 | 1x0/10=0 | notice how death drops S_cif but not KM |
| 2 | B recurs | 9 | 1x8/9=0.889 | 1-0.889=0.111 | 0.9x8/9=0.8 | 0+0.9x1/9=0.1 | |
| 3 | C censored | 8 | 0.889  | 0.111  | 0.8  | 0.1+0.8x0/8=0.1 | notice censor doesn't affect either |
| 4 | D dies | 7  | 0.889  |  0.111 | 0.8x6/7=0.686  | 0.1+0.8x0/7=0.1  | notice again how death affects s_cif but not KM or CIF |
| 5 | E recurs | 6  | 0.889x5/6=0.741  |  1-0.741=0.259 | 0.686x5/6=0.571  | 0.1+0.686x1/6=0.214  | | 
| 6 | F recurs | 5  | 0.741x4/5=0.593  | 1-0.593=0.407  | 0.571x4/5=0.458 | 0.214+0.571x1/5=0.328 | notice how 1-KM overestimates events? | 

Notice how with death, CIF would treat it as an event on S_cif compared to KM where it only gets censored, which is the reason for overestimation. 

## Simulate Recurrence With Death As Competing Risk {#sim}
We'll reuse our Part 1 simulation (treatment HR of 0.55 for the event, a binary confounder, uniform censoring) and add a second exponential clock for death. Each person gets whichever comes first: recurrence, death, or censoring.

Previously we used `base_rate  * exp(log(HR) * treatment + 0.5*confounder))` to calculate rate. We'll use `base_rate * HR^treatment * 1.65^confounder` instead, it's the same. 


``` r
library(survival)
library(tidyverse)
library(ggsurvfit)
library(tidycmprsk)
library(broom)

set.seed(1)
n <- 370                               # I did increase this from 350 to 370
base_event <- 25
base_rate <- 1/base_event
treatment_event <- base_event + 20
treatment_rate <- 1/treatment_event
hr <- treatment_rate/base_rate          # recurrence HR = 0.55

# death (competing risk)
death_event <- 40                       # mean time to death in controls
death_rate  <- 1/death_event
hr_death    <- 1                        # try 0.5 (saves lives) or 2 (toxic)

confounder <- rbinom(n, 1, 0.5)
treatment  <- rbinom(n, 1, plogis(0.5*confounder))
true_time <- rexp(n, rate = base_rate * hr^treatment * 1.65^confounder) # exp(0.5)=1.65
death_time <- rexp(n, rate = death_rate * hr_death^treatment * 1.65^confounder)
cens_time  <- runif(n, min = 0, max = treatment_event)

df <- tibble(true_time, death_time, cens_time) |>
  mutate(time = pmin(true_time, death_time, cens_time),
         status = case_when(
           time == cens_time ~ 0,
           time == true_time ~ 1,          # recurrence
           TRUE ~ 2                        # death
         ),
         status = factor(status, 0:2, c("censor", "recurrence", "death"))) |>
  mutate(confounder = confounder,
         treatment = treatment |> as.factor(),
         id = row_number())

head(df)
```

```
## # A tibble: 6 × 8
##   true_time death_time cens_time  time status     confounder treatment    id
##       <dbl>      <dbl>     <dbl> <dbl> <fct>           <int> <fct>     <int>
## 1     27.2        35.6     44.6  27.2  recurrence          0 0             1
## 2      3.81       68.2     24.8   3.81 recurrence          0 1             2
## 3      3.32       54.3     41.9   3.32 recurrence          1 0             3
## 4     21.2        44.4      9.33  9.33 censor              1 1             4
## 5     50.7        91.7     10.3  10.3  censor              0 0             5
## 6     33.3        42.9     21.8  21.8  censor              1 1             6
```

``` r
table(df$status)
```

```
## 
##     censor recurrence      death 
##        129        138        103
```


Notice that `status` is now a factor with 3 levels, and the first level must be the censoring level. That's how `survival` knows we're dealing with competing risks. 

## The 4 Models {#models}
### Model 1: Cumulative Incidence (Aalen-Johansen) {#cif}
What proportion of patients actually recur by time t, given that some will die first.


``` r
cif2 <- tidycmprsk::cuminc(Surv(time, status) ~ treatment, data = df)
cif2   # CIF estimates + Gray's test
```

```
## strata   time   n.risk   estimate   std.error   95% CI          
## 0        10.0   58       0.177      0.031       0.122, 0.241    
## 0        20.0   18       0.275      0.039       0.202, 0.353    
## 0        30.0   5        0.330      0.044       0.245, 0.418    
## 0        40.0   1        0.352      0.049       0.259, 0.447    
## 1        10.0   76       0.271      0.035       0.205, 0.340    
## 1        20.0   34       0.344      0.039       0.269, 0.420    
## 1        30.0   11       0.396      0.044       0.310, 0.480    
## 1        40.0   1        0.396      0.044       0.310, 0.480
```

```
## strata   time   n.risk   estimate   std.error   95% CI          
## 0        10.0   58       0.346      0.039       0.271, 0.422    
## 0        20.0   18       0.532      0.045       0.439, 0.616    
## 0        30.0   5        0.582      0.047       0.486, 0.667    
## 0        40.0   1        0.604      0.049       0.501, 0.692    
## 1        10.0   76       0.186      0.030       0.132, 0.247    
## 1        20.0   34       0.321      0.039       0.247, 0.398    
## 1        30.0   11       0.434      0.047       0.341, 0.523    
## 1        40.0   1        0.434      0.047       0.341, 0.523
```

```
## outcome      statistic   df     p.value    
## recurrence   10.0        1.00   0.002      
## death        1.48        1.00   0.22
```

``` r
cif2 |>
  ggcuminc(outcome = c("recurrence", "death"), linetype_aes = TRUE) +
  labs(title = "Cumulative incidence (Aalen-Johansen)", x = "Time") +
  add_risktable()
```

<img src="{{< blogdown/postref >}}index_files/figure-html/unnamed-chunk-2-1.png" alt="" width="672" />

The treated group has less recurrence, while death looks similar in both arms (as it should, since `hr_death = 1`). Printing `cif2` also gives us Gray's test, which is like the log-rank test but for CIF: recurrence p = 0.002, death p = 0.22.

Now let's see the 1 - KM mistake in action.


``` r
cif_df <- tidy(cif2) |> 
  filter(outcome == "recurrence") |>
  mutate(method = "CIF (Aalen-Johansen)")
km_df  <- survfit2(Surv(time, status == "recurrence") ~ treatment, data = df) |>
  tidy_survfit(type = "risk") |>
  mutate(method = "1 - KM (deaths censored)")

bind_rows(cif_df, km_df) |>
  ggplot(aes(time, estimate, colour = strata, linetype = method)) +
  geom_step(linewidth = 0.8) +
  scale_linetype_manual(values = c("1 - KM (deaths censored)" = "dotted", "CIF (Aalen-Johansen)" = "solid")) +
  labs(title = "Recurrence: 1 - KM overestimates when deaths are censored",
       x = "Time", y = "Probability of recurrence", colour = NULL, linetype = NULL) +
  theme_minimal() + 
  theme(legend.position = "bottom")
```

<img src="{{< blogdown/postref >}}index_files/figure-html/unnamed-chunk-3-1.png" alt="" width="672" />

Look at that! Controls in 1-KM have higher events than CIF, same with treated groups. And the gap keeps widening as deaths pile up. 1 - KM is answering "recurrence in a world where nobody can die", which isn't a real population.

### Model 2: Cause-Specific Cox For Recurrence {#cs-rec}
Does treatment change the recurrence *rate* among people who are alive and recurrence-free? This is the "does the treatment work?" model.


``` r
m2 <- coxph(Surv(time, status == "recurrence") ~ treatment + confounder, data = df)
summary(m2)
```

```
## Call:
## coxph(formula = Surv(time, status == "recurrence") ~ treatment + 
##     confounder, data = df)
## 
##   n= 370, number of events= 138 
## 
##               coef exp(coef) se(coef)      z Pr(>|z|)    
## treatment1 -0.6888    0.5022   0.1756 -3.924 8.72e-05 ***
## confounder  0.9686    2.6343   0.1783  5.432 5.56e-08 ***
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 
##            exp(coef) exp(-coef) lower .95 upper .95
## treatment1    0.5022     1.9914     0.356    0.7084
## confounder    2.6343     0.3796     1.857    3.7363
## 
## Concordance= 0.655  (se = 0.026 )
## Likelihood ratio test= 40.15  on 2 df,   p=2e-09
## Wald test            = 39.62  on 2 df,   p=2e-09
## Score (logrank) test = 41.36  on 2 df,   p=1e-09
```

``` r
(m2_tidy <- tidy(m2, conf.int = T, exponentiate = T))
```

```
## # A tibble: 2 × 7
##   term       estimate std.error statistic      p.value conf.low conf.high
##   <chr>         <dbl>     <dbl>     <dbl>        <dbl>    <dbl>     <dbl>
## 1 treatment1    0.502     0.176     -3.92 0.0000872       0.356     0.708
## 2 confounder    2.63      0.178      5.43 0.0000000556    1.86      3.74
```

HR 0.5021609 (95% CI 0.356-0.708), truth 0.55. A bit off, but that's single-run noise at n = 370, the same observation we saw in Part 1.

Now this Model 2 is no different from any cox regression, it hasn't taken into account the competing risk. But it is still valid for the recurrence rate, because it only asks "among people currently alive and recurrence-free, how fast do they recur?", which doesn't require assuming anything about what dead patients would have done. The problem comes when we want to convert that into a probability.

### Model 3: Cause-Specific Cox For Death {#cs-death}
Does treatment change the death rate? This is the model that tells us how to read Fine-Gray.


``` r
m3 <- coxph(Surv(time, status == "death") ~ treatment + confounder, data = df)
summary(m3)
```

```
## Call:
## coxph(formula = Surv(time, status == "death") ~ treatment + confounder, 
##     data = df)
## 
##   n= 370, number of events= 103 
## 
##                coef exp(coef) se(coef)      z Pr(>|z|)    
## treatment1 -0.05354   0.94787  0.20226 -0.265    0.791    
## confounder  0.80849   2.24451  0.20393  3.964 7.36e-05 ***
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 
##            exp(coef) exp(-coef) lower .95 upper .95
## treatment1    0.9479     1.0550    0.6377     1.409
## confounder    2.2445     0.4455    1.5050     3.347
## 
## Concordance= 0.606  (se = 0.031 )
## Likelihood ratio test= 15.76  on 2 df,   p=4e-04
## Wald test            = 15.8  on 2 df,   p=4e-04
## Score (logrank) test = 16.59  on 2 df,   p=2e-04
```

``` r
(m3_tidy <- tidy(m3, conf.int=T, exponentiate = T))
```

```
## # A tibble: 2 × 7
##   term       estimate std.error statistic   p.value conf.low conf.high
##   <chr>         <dbl>     <dbl>     <dbl>     <dbl>    <dbl>     <dbl>
## 1 treatment1    0.948     0.202    -0.265 0.791        0.638      1.41
## 2 confounder    2.24      0.204     3.96  0.0000736    1.50       3.35
```

Alright! Pretty close to truth of 1! Note: a CI crossing 1 means no evidence that treatment affects death. This means Fine-Gray should agree with Model 2, because the treatment doesn't touch the competing risk. But if we change `hr_death` to 0.5 (saves lives) or 2 (toxic), Fine-Gray will disagree with Model 2, and we'll see why.

### Model 4: Fine-Gray {#fg}
Models the subdistribution hazard, where dead patients stay in the risk set. Its sHR tells us the *direction* of the difference in CIF.


``` r
fg <- finegray(Surv(time, status) ~ ., data = df |> select(time, status, treatment, confounder, id),
               etype = "recurrence")
m4 <- coxph(Surv(time=fgstart, time2=fgstop, event=fgstatus) ~ treatment + confounder, weights = fgwt, data = fg)
summary(m4)
```

```
## Call:
## coxph(formula = Surv(time = fgstart, time2 = fgstop, event = fgstatus) ~ 
##     treatment + confounder, data = fg, weights = fgwt)
## 
##   n= 4202, number of events= 138 
## 
##               coef exp(coef) se(coef) robust se      z Pr(>|z|)    
## treatment1 -0.5897    0.5545   0.1730    0.1513 -3.898 9.68e-05 ***
## confounder  0.5471    1.7283   0.1717    0.1469  3.724 0.000196 ***
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 
##            exp(coef) exp(-coef) lower .95 upper .95
## treatment1    0.5545     1.8035    0.4122    0.7458
## confounder    1.7283     0.5786    1.2959    2.3049
## 
## Concordance= 0.614  (se = 0.024 )
## Likelihood ratio test= 20.35  on 2 df,   p=4e-05
## Wald test            = 26.31  on 2 df,   p=2e-06
## Score (logrank) test = 20.58  on 2 df,   p=3e-05,   Robust = 22.1  p=2e-05
## 
##   (Note: the likelihood ratio and score tests assume independence of
##      observations within a cluster, the Wald and robust score tests do not).
```

``` r
(m4_tidy <- tidy(m4, conf.int=T, exponentiate=T))
```

```
## # A tibble: 2 × 8
##   term       estimate std.error robust.se statistic   p.value conf.low conf.high
##   <chr>         <dbl>     <dbl>     <dbl>     <dbl>     <dbl>    <dbl>     <dbl>
## 1 treatment1    0.554     0.173     0.151     -3.90 0.0000968    0.412     0.746
## 2 confounder    1.73      0.172     0.147      3.72 0.000196     1.30      2.30
```

sHR 0.554 (95% CI 0.412-0.746),. Pretty close to Model 2, as expected when treatment doesn't touch death.

So how do we say this in words? It is tempting to write "treatment reduced the hazard of recurrence by so and so %", but that's cause-specific language. A better way is: treatment is associated with a lower cumulative incidence of recurrence (sHR 0.554), and then report the actual CIFs. The sHR is a hazard in a strange population that still includes people who had passed, so its magnitude doesn't translate directly into a risk.

Also, in a paper we don't usually plot Fine-Gray. The standard figure is the CIF (Model 1), and the sHR goes into a table, is my understanding. 🤔

Let's take a peek at the Fine-Gray dataframe. 


``` r
fg |> head(10)
```

```
##    treatment confounder id fgstart      fgstop fgstatus fgwt
## 1          0          0  1       0 27.20276040        1    1
## 2          1          0  2       0  3.81024091        1    1
## 3          0          1  3       0  3.31699586        1    1
## 4          1          1  4       0  9.33319552        0    1
## 5          0          0  5       0 10.34815678        0    1
## 6          1          1  6       0 21.77939652        0    1
## 7          1          1  7       0 20.74767272        0    1
## 8          0          1  8       0  5.32751894        1    1
## 9          1          1  9       0  0.02723697        0    1
## 10         0          0 10       0 20.66094467        1    1
```

Notice how these are not patient per row, it's time interval per row, hence we had to use start, stop, even on Surv function. And the weight is the censoring KM at the current interval divided by its value at the time of death, `\(w_i(t) = \hat G(t) / \hat G(T_i)\)`, so a patient who died starts at weight 1 and shrinks only as living patients are lost to follow-up after them. 😵‍💫 wow, lots of words here. For now, I'll just take it as is and next time maybe we'll revisit this by hand. But, at least we peeked under the machinery of fine gray and have a rough understanding of how it's being estimated. It does take death into into account, unlike model 2. OK, so far treatment doesn't touch death. What happens when it does??

## What If Treatment Changes Death? {#scenarios}
So far treatment doesn't touch death, and Fine-Gray agrees with Model 2. Now let's play around with treatment HR and death HR and rerun everything. 

Let's create a function that lets us repeat simulation with ease. 

<details>
<summary>code</summary>

``` r
sim_cr <- function(n = 370, hr = 0.55, hr_death = 1, base_event = 25, death_event = 40, cens_max = 45,
                   conf_effect = 1.65, 
                   t_cif = 24, seed = 1, verbose = TRUE) {
  set.seed(seed)
  confounder <- rbinom(n, 1, 0.5)
  treatment  <- rbinom(n, 1, plogis(0.5 * confounder))
  true_time  <- rexp(n, rate = (1 / base_event)  * hr^treatment       * conf_effect^confounder)
  death_time <- rexp(n, rate = (1 / death_event) * hr_death^treatment * conf_effect^confounder)
  cens_time  <- runif(n, min = 0, max = cens_max)

  df <- tibble(true_time, death_time, cens_time) |>
    mutate(time = pmin(true_time, death_time, cens_time),
           status = case_when(time == cens_time ~ 0,
                              time == true_time ~ 1,   # recurrence
                              TRUE ~ 2),               # death
           status = factor(status, 0:2, c("censor", "recurrence", "death")),
           confounder = confounder,
           treatment = factor(treatment),
           id = row_number())

  # Model 1: Aalen-Johansen CIF for recurrence at t_cif, by arm
  cif <- tidycmprsk::cuminc(Surv(time, status) ~ treatment, data = df)
  p_cif <- cif |>
    ggcuminc(outcome = c("recurrence", "death"), linetype_aes = TRUE) +
    labs(title = "Cumulative incidence (Aalen-Johansen)", x = "Time") +
    add_risktable()

  # Models 2-4
  m2 <- coxph(Surv(time, status == "recurrence") ~ treatment + confounder, data = df)
  m3 <- coxph(Surv(time, status == "death") ~ treatment + confounder, data = df)
  fg <- finegray(Surv(time, status) ~ .,
                 data = select(df, time, status, treatment, confounder, id),
                 etype = "recurrence")
  m4 <- coxph(Surv(fgstart, fgstop, fgstatus) ~ treatment + confounder,
              weights = fgwt, data = fg)

  if (verbose) {
    cat("\n==== Scenario: hr =", hr, "| hr_death =", hr_death,
        "| n =", n, "| seed =", seed, "====\n")
    cat("\n-- Model 1: CIF (Aalen-Johansen) --\n")
    print(p_cif)
    cat("\n-- Model 2: Cause-specific Cox, recurrence --\n")
    print(tidy(m2, conf.int = TRUE, exponentiate = TRUE))
    cat("\n-- Model 3: Cause-specific Cox, death --\n")
    print(tidy(m3, conf.int = TRUE, exponentiate = TRUE))
    cat("\n-- Model 4: Fine-Gray, recurrence --\n")
    print(tidy(m4, conf.int = TRUE, exponentiate = TRUE))
  }

}
```
</details>


``` r
sim_cr(n = 3000, hr = 1,hr_death = 1)
```

```
## 
## ==== Scenario: hr = 1 | hr_death = 1 | n = 3000 | seed = 1 ====
## 
## -- Model 1: CIF (Aalen-Johansen) --
```

<img src="{{< blogdown/postref >}}index_files/figure-html/unnamed-chunk-9-1.png" alt="" width="672" />

```
## 
## -- Model 2: Cause-specific Cox, recurrence --
## # A tibble: 2 × 7
##   term       estimate std.error statistic  p.value conf.low conf.high
##   <chr>         <dbl>     <dbl>     <dbl>    <dbl>    <dbl>     <dbl>
## 1 treatment1     1.12    0.0552      1.97 4.84e- 2     1.00      1.24
## 2 confounder     1.65    0.0556      9.00 2.20e-19     1.48      1.84
## 
## -- Model 3: Cause-specific Cox, death --
## # A tibble: 2 × 7
##   term       estimate std.error statistic  p.value conf.low conf.high
##   <chr>         <dbl>     <dbl>     <dbl>    <dbl>    <dbl>     <dbl>
## 1 treatment1    0.989    0.0689    -0.168 8.67e- 1    0.864      1.13
## 2 confounder    1.67     0.0696     7.34  2.11e-13    1.45       1.91
## 
## -- Model 4: Fine-Gray, recurrence --
## # A tibble: 2 × 8
##   term       estimate std.error robust.se statistic   p.value conf.low conf.high
##   <chr>         <dbl>     <dbl>     <dbl>     <dbl>     <dbl>    <dbl>     <dbl>
## 1 treatment1     1.09    0.0552    0.0471      1.86   6.35e-2    0.995      1.20
## 2 confounder     1.29    0.0549    0.0467      5.46   4.70e-8    1.18       1.41
```

Observe that all 4 models showed no difference, which is true! So if we see these kind of result, we can say "treatment doesn't change recurrence or death, and the cumulative incidence is similar in both arms". Now what if we keep treatment HR same as no difference, and raise death hazard ratio?


``` r
sim_cr(n = 3000, hr = 1,hr_death = 3)
```

```
## 
## ==== Scenario: hr = 1 | hr_death = 3 | n = 3000 | seed = 1 ====
## 
## -- Model 1: CIF (Aalen-Johansen) --
```

<img src="{{< blogdown/postref >}}index_files/figure-html/unnamed-chunk-10-1.png" alt="" width="672" />

```
## 
## -- Model 2: Cause-specific Cox, recurrence --
## # A tibble: 2 × 7
##   term       estimate std.error statistic  p.value conf.low conf.high
##   <chr>         <dbl>     <dbl>     <dbl>    <dbl>    <dbl>     <dbl>
## 1 treatment1     1.11    0.0630      1.61 1.07e- 1    0.978      1.25
## 2 confounder     1.62    0.0620      7.81 5.68e-15    1.44       1.83
## 
## -- Model 3: Cause-specific Cox, death --
## # A tibble: 2 × 7
##   term       estimate std.error statistic  p.value conf.low conf.high
##   <chr>         <dbl>     <dbl>     <dbl>    <dbl>    <dbl>     <dbl>
## 1 treatment1     3.02    0.0614     18.0  1.46e-72     2.68      3.41
## 2 confounder     1.63    0.0564      8.68 3.99e-18     1.46      1.82
## 
## -- Model 4: Fine-Gray, recurrence --
## # A tibble: 2 × 8
##   term       estimate std.error robust.se statistic  p.value conf.low conf.high
##   <chr>         <dbl>     <dbl>     <dbl>     <dbl>    <dbl>    <dbl>     <dbl>
## 1 treatment1    0.640    0.0617    0.0544     -8.20 2.32e-16    0.575     0.712
## 2 confounder    1.21     0.0613    0.0531      3.55 3.90e- 4    1.09      1.34
```

Notice that our model 2 showed no difference between the 2 treatment groups, model 3 showed higher death outcome with treatment, and model 4 favors treatment (less recurrence). This is a classic example of the "reverse trap": treatment is toxic, patients die before they can recur, so Fine-Gray makes it look like treatment is protective against recurrence. Is this why we always need to report Model 3 next to Fine-Gray? OK, let's keep treatment HR to same still, and let's say treatment saves lives, how would that look like? Think about it and see if your thought experiment aligns with the simulation.


``` r
sim_cr(n = 3000, hr = 1,hr_death = 0.33)
```

```
## 
## ==== Scenario: hr = 1 | hr_death = 0.33 | n = 3000 | seed = 1 ====
## 
## -- Model 1: CIF (Aalen-Johansen) --
```

<img src="{{< blogdown/postref >}}index_files/figure-html/unnamed-chunk-11-1.png" alt="" width="672" />

```
## 
## -- Model 2: Cause-specific Cox, recurrence --
## # A tibble: 2 × 7
##   term       estimate std.error statistic  p.value conf.low conf.high
##   <chr>         <dbl>     <dbl>     <dbl>    <dbl>    <dbl>     <dbl>
## 1 treatment1     1.12    0.0530      2.09 3.63e- 2     1.01      1.24
## 2 confounder     1.66    0.0524      9.71 2.80e-22     1.50      1.84
## 
## -- Model 3: Cause-specific Cox, death --
## # A tibble: 2 × 7
##   term       estimate std.error statistic  p.value conf.low conf.high
##   <chr>         <dbl>     <dbl>     <dbl>    <dbl>    <dbl>     <dbl>
## 1 treatment1    0.353    0.0878    -11.9  1.68e-32    0.297     0.419
## 2 confounder    1.73     0.0831      6.60 4.25e-11    1.47      2.04 
## 
## -- Model 4: Fine-Gray, recurrence --
## # A tibble: 2 × 8
##   term       estimate std.error robust.se statistic  p.value conf.low conf.high
##   <chr>         <dbl>     <dbl>     <dbl>     <dbl>    <dbl>    <dbl>     <dbl>
## 1 treatment1     1.44    0.0529    0.0461      7.86 3.86e-15     1.31      1.57
## 2 confounder     1.39    0.0518    0.0447      7.41 1.26e-13     1.28      1.52
```

Wow, look at that! Since we know the truth, there really shouldn't be any difference between treatment and control group, right? But here we see model 4 showed sHR > 1, while model 2 stays close to 1 (as it should, since the truth is 1). And of course our model 3 showed treatment is beneficial in saving lives. This just means more patients survived long enough to recur, so Fine-Gray makes it look like treatment is harmful against recurrence. This is the classic "trap". OK, now let's tune the treatment HR down (treatment lowers recurrence) and then keep death HR as 1 (no diff), this should be quite similar to our very first simulation dataset.


``` r
sim_cr(n = 3000, hr = 0.55,hr_death = 1)
```

```
## 
## ==== Scenario: hr = 0.55 | hr_death = 1 | n = 3000 | seed = 1 ====
## 
## -- Model 1: CIF (Aalen-Johansen) --
```

<img src="{{< blogdown/postref >}}index_files/figure-html/unnamed-chunk-12-1.png" alt="" width="672" />

```
## 
## -- Model 2: Cause-specific Cox, recurrence --
## # A tibble: 2 × 7
##   term       estimate std.error statistic  p.value conf.low conf.high
##   <chr>         <dbl>     <dbl>     <dbl>    <dbl>    <dbl>     <dbl>
## 1 treatment1    0.619    0.0605     -7.94 2.09e-15    0.549     0.696
## 2 confounder    1.65     0.0610      8.21 2.16e-16    1.46      1.86 
## 
## -- Model 3: Cause-specific Cox, death --
## # A tibble: 2 × 7
##   term       estimate std.error statistic  p.value conf.low conf.high
##   <chr>         <dbl>     <dbl>     <dbl>    <dbl>    <dbl>     <dbl>
## 1 treatment1    0.976    0.0661    -0.367 7.13e- 1    0.857      1.11
## 2 confounder    1.67     0.0660     7.82  5.48e-15    1.47       1.91
## 
## -- Model 4: Fine-Gray, recurrence --
## # A tibble: 2 × 8
##   term       estimate std.error robust.se statistic  p.value conf.low conf.high
##   <chr>         <dbl>     <dbl>     <dbl>     <dbl>    <dbl>    <dbl>     <dbl>
## 1 treatment1    0.651    0.0604    0.0530     -8.10 5.36e-16    0.587     0.722
## 2 confounder    1.30     0.0603    0.0527      4.91 9.23e- 7    1.17      1.44
```

Yup, both model 2 and 4 look quite close with model 4 being slightly close to 1. And model 3 95CI crosses 1. What if we raise death HR to 3 and maintain treatment HR as 0.55?


``` r
sim_cr(n = 3000, hr = 0.55,hr_death = 3)
```

```
## 
## ==== Scenario: hr = 0.55 | hr_death = 3 | n = 3000 | seed = 1 ====
## 
## -- Model 1: CIF (Aalen-Johansen) --
```

<img src="{{< blogdown/postref >}}index_files/figure-html/unnamed-chunk-13-1.png" alt="" width="672" />

```
## 
## -- Model 2: Cause-specific Cox, recurrence --
## # A tibble: 2 × 7
##   term       estimate std.error statistic  p.value conf.low conf.high
##   <chr>         <dbl>     <dbl>     <dbl>    <dbl>    <dbl>     <dbl>
## 1 treatment1    0.582    0.0725     -7.48 7.59e-14    0.504     0.670
## 2 confounder    1.62     0.0683      7.03 1.99e-12    1.41      1.85 
## 
## -- Model 3: Cause-specific Cox, death --
## # A tibble: 2 × 7
##   term       estimate std.error statistic  p.value conf.low conf.high
##   <chr>         <dbl>     <dbl>     <dbl>    <dbl>    <dbl>     <dbl>
## 1 treatment1     3.06    0.0594     18.8  6.44e-79     2.72      3.44
## 2 confounder     1.62    0.0536      8.99 2.39e-19     1.46      1.80
## 
## -- Model 4: Fine-Gray, recurrence --
## # A tibble: 2 × 8
##   term       estimate std.error robust.se statistic  p.value conf.low conf.high
##   <chr>         <dbl>     <dbl>     <dbl>     <dbl>    <dbl>    <dbl>     <dbl>
## 1 treatment1    0.349    0.0720    0.0665    -15.8  2.00e-56    0.307     0.398
## 2 confounder    1.22     0.0675    0.0592      3.40 6.83e- 4    1.09      1.37
```

Model 2 still gives a close treatment HR as the truth, model 3 as expected has high treatment HR, and model 4 overestimates the effect of treatment. Why is that? 🤔 That's because treatment is toxic, so patients die before they can recur, and Fine-Gray makes it look like treatment is protective against recurrence. This is the "reverse trap" again. What if we lower death HR to 0.33 and maintain treatment HR as 0.55?


``` r
sim_cr(n = 3000, hr = 0.55,hr_death = 0.33)
```

```
## 
## ==== Scenario: hr = 0.55 | hr_death = 0.33 | n = 3000 | seed = 1 ====
## 
## -- Model 1: CIF (Aalen-Johansen) --
```

<img src="{{< blogdown/postref >}}index_files/figure-html/unnamed-chunk-14-1.png" alt="" width="672" />

```
## 
## -- Model 2: Cause-specific Cox, recurrence --
## # A tibble: 2 × 7
##   term       estimate std.error statistic  p.value conf.low conf.high
##   <chr>         <dbl>     <dbl>     <dbl>    <dbl>    <dbl>     <dbl>
## 1 treatment1    0.614    0.0577     -8.45 2.89e-17    0.548     0.687
## 2 confounder    1.70     0.0576      9.21 3.26e-20    1.52      1.90 
## 
## -- Model 3: Cause-specific Cox, death --
## # A tibble: 2 × 7
##   term       estimate std.error statistic  p.value conf.low conf.high
##   <chr>         <dbl>     <dbl>     <dbl>    <dbl>    <dbl>     <dbl>
## 1 treatment1    0.359    0.0815    -12.6  3.52e-36    0.306     0.421
## 2 confounder    1.72     0.0793      6.84 7.73e-12    1.47      2.01 
## 
## -- Model 4: Fine-Gray, recurrence --
## # A tibble: 2 × 8
##   term       estimate std.error robust.se statistic  p.value conf.low conf.high
##   <chr>         <dbl>     <dbl>     <dbl>     <dbl>    <dbl>    <dbl>     <dbl>
## 1 treatment1    0.845    0.0569    0.0499     -3.37 7.50e- 4    0.766     0.932
## 2 confounder    1.41     0.0570    0.0502      6.83 8.57e-12    1.28      1.55
```

Wow, as expected, treatment helps with lowering recurrence, treatment saves lives, hence longer survival means recurrence occur, making model 4 estimate > model 2. 

## How To Interpret: Putting It Together {#interpret}
| Scenario | Simulation | M2 rec | M3 death | M4 FG | Reading |
|---|---|---|---|---|---|
| A. Null | `hr = 1, hr_death = 1` | ≈ 1 | ≈ 1 | ≈ 1 | Clean no effect |
| B. Toxic only (reverse trap) | `hr = 1, hr_death = 3` | ≈ 1 | > 1 | < 1 | Not protective: patients die before they can recur |
| C. Saves lives only (trap) | `hr = 1, hr_death = 0.33` | ≈ 1 | < 1 | > 1 | Not harmful: more patients survive long enough to recur |
| D. Works | `hr = 0.55, hr_death = 1` | < 1 | ≈ 1 | < 1 | Treatment works, and real risk goes down; M4 usually closer to 1 than M2 |
| E. Works + toxic | `hr = 0.55, hr_death = 3` | < 1 | > 1 | < 1 | Works, but toxicity exaggerates the benefit: M4 further from 1 than M2 |
| F. Works + saves lives | `hr = 0.55, hr_death = 0.33` | < 1 | < 1 | ? | Works; net risk depends on the balance, usually M4 > M2 |

All these of course if it's appropriately powered. 🤣


## Opportunities For Improvement {#opportunities}
- Vary the baseline death rate and assess the results of all 3 models
- Learn more about non-collapsibility of the sHR, and why proportional cause-specific hazards mean the subdistribution hazards can't also be proportional (try cox.zph() on Model 4 vs Model 2)
- Learn how to report a Fine-Gray analysis properly in a manuscript, usually have to including t_cif 
- Recreate finegray function from scratch to learn the underlying formula to get weights


## Lessons learnt {#lessons}
- learnt that 1 - KM overestimates when we censor competing events
- learnt that in the CIF, the dead patient stays in the denominator and never in the numerator (I had it backwards 🤣)
- learnt that the cause-specific HR is still valid even though deaths are censored, it's the conversion to probability that breaks
- learnt that Fine-Gray keeps dead people in the risk set with weights, and `finegray()` lets us see them
- learnt that the Fine-Gray sHR reflects both the effect on recurrence and the effect on death, so it can't be read as the drug's effect on recurrence alone; always report Model 3 next to it
- learnt `tidycmprsk::cuminc` + `ggsurvfit::ggcuminc` for easy CIF plots with a risk table



If you like this article:
- please feel free to send me a [comment or visit my other blogs](https://www.kenkoonwong.com/blog/)
- please feel free to follow me on [BlueSky](https://bsky.app/profile/kenkoonwong.bsky.social), [twitter](https://twitter.com/kenkoonwong/), [GitHub](https://github.com/kenkoonwong/) or [Mastodon](https://rstats.me/@kenkoonwong)
- if you would like collaborate please feel free to [contact me](https://www.kenkoonwong.com/contact/)
