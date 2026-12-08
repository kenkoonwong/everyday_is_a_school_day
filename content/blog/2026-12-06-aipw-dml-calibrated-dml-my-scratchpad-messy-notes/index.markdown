---
title: 'AIPW -> DML -> calibrated DML: My Scratchpad -> Messy Notes'
author: Ken Koon Wong
date: '2026-12-07'
slug: dml
categories: 
- r
- R
- dml
- cdml
- aipw
tags: 
- r
- R
- dml
- cdml
- aipw
excerpt: "Learning DML led us right back to AIPW. So we built it by hand, swapped in xgboost with cross-fitting, then tried calibrated DML with isotonic regression. Messy notes, same sims as before and coverage checks along the way. Still learning, but so much fun! 🎉"
---

> Learning DML led us right back to AIPW. So we built it by hand, swapped in xgboost with cross-fitting, then tried calibrated DML with isotonic regression. Messy notes, same sims as before and coverage checks along the way. Still learning, but so much fun! 🎉

## Motivations
We've used DML via econML framework before and we've done partially linear regression before for DML. But I've always wanted to dive into DML a bit deeper. Just so happened as we're learning DML a bit more, we found out that the final estimator uses AIPW! Which is great, because in our last blog on [TMLE](https://www.kenkoonwong.com/blog/tmle/), we just brushed through the surface of it and never really looked into the procedure, now it's our lucky day! To learn DML, we have to learn AIPW first! Let's dive head on!


## Objectives:
- [Augmented Inverse Probability Weighting](#aipw)
  - [Simulated dataset](#sim)
  - [AIPW procedure](#procedure)
- [Double Machine Learning](#dml)
- [Calibrated DML](#cdml)
- [Opportunities For Improvement](#opportunities)
- [Lessons Learnt](#lessons)
  
## Augmented Inverse Probability Weighting {#aipw}
AIPW is not a new concept apparently. It's an estimator that uses outcome models and treatment models (propensity score) to get an average treatment effect (ATE). This is another method other than [TMLE](https://www.kenkoonwong.com/blog/tmle/) that returns an ATE that is doubly robust. Guess what? It is also the final machinery of Double Machine Learning! What a conincidence! We previously wanted to learn this technique after TMLE and now it's a doubly beneficial learning opportunity because we need to learn this method before we can move on to interactive regression models (IRM) DML. Let's use the same simulated data we did for TMLE and use logistic regression to understand the procedure first before we use DML. For more reading regarding AIPW, click here [CF Kurtz Augmented Inverse Probability Weighting and the Double Robustness Property](https://pmc.ncbi.nlm.nih.gov/articles/PMC8793316/).

### Simulated dataset {#sim}

``` r
library(tidyverse)

set.seed(1)

n <- 10000
W1 <- rnorm(n)
W2 <- rnorm(n)
W3 <- rbinom(n, 1, 0.5)
W4 <- rnorm(n)

# TRUE propensity score model
A <- rbinom(n, 1, plogis(-0.5 + 0.8*W1 + 0.5*W2^2 + 0.3*W3 - 0.4*W1*W2 + 0.2*W4))

# TRUE outcome model
Y <- rbinom(n, 1, plogis(-1 + 0.2*A + 0.6*W1 - 0.4*W2^2 + 0.5*W3 + 0.3*W1*W3 + 0.2*W4^2))

# Calculate TRUE ATE
logit_Y1 <- -1 + 0.2 + 0.6*W1 - 0.4*W2^2 + 0.5*W3 + 0.3*W1*W3 + 0.2*W4^2
logit_Y0 <- -1 + 0 + 0.6*W1 - 0.4*W2^2 + 0.5*W3 + 0.3*W1*W3 + 0.2*W4^2

Y1_true <- plogis(logit_Y1)
Y0_true <- plogis(logit_Y0)
true_ATE <- mean(Y1_true - Y0_true)

df_full <- tibble(W1 = W1, W2 = W2, W3 = W3, W4 = W4, A = A, Y = Y,
           true_ATE = true_ATE, Y1_true = Y1_true, Y0_true = Y0_true)
df <- df_full |> select(-true_ATE, -Y1_true, -Y0_true)
```

### AIPW procedure {#procedure}
### Step 0. K-fold split {#kfold}

``` r
k <- 5
total <- nrow(df)
split <- total/k
start <- seq(1,total,split)
end <- c(start[-1]-1,total)
i <- 1
df_i_test <- df[(start[i]:end[i]),]
df_i_train <- df[-c(start[i]:end[i]),]
```

### Step 1. Two Outcome Models {#outcome}

``` r
df_a0 <- df_i_train |> filter(A == 0)
model_a0 <- glm(Y~. -A, data=df_a0, family = "binomial")
df_a1 <- df_i_train |> filter(A == 1)
model_a1 <- glm(Y~. -A, data=df_a1, family = "binomial")
```

Let's make this misspecified. ❌

### Step 2. Treatment Model {#treatment}

``` r
model_ps <- glm(A~W1+I(W2^2)+W3+W1:W2+W4, data=df_i_train |> select(-Y), family = "binomial")
```

Let's use the correct specification here. ✅

### Step 3. The Actual AIPW Estimator {#actual}

$$
\hat{\psi}\_{AIPW} = \frac{1}{n}\sum\_{i=1}^{n}\left[\hat{\mu}\_1(W\_i) - \hat{\mu}\_0(W\_i) + \frac{A\_i\left(Y\_i - \hat{\mu}\_1(W\_i)\right)}{\hat{e}(W\_i)} - \frac{(1-A\_i)\left(Y\_i - \hat{\mu}\_0(W\_i)\right)}{1-\hat{e}(W\_i)}\right]
$$

Where:     
`\(\hat{\mu}_1(W) = \hat{P}(Y=1 \mid A=1, W)\)` is mu1, the outcome model in the treated.     
`\(\hat{\mu}_0(W) = \hat{P}(Y=1 \mid A=0, W)\)` is mu0, the outcome model in the untreated.    
`\(\hat{e}(W) = \hat{P}(A=1 \mid W)\)` is ps, the propensity score.    

What this does is it takes the difference between the predicted outcomes for treated and untreated, and then adds a correction term that accounts for the actual observed outcomes and the propensity score. This correction term helps to reduce bias in the estimate of the ATE.


``` r
mu1 <- predict(model_a1, newdata=df_i_test, type = "response")
mu0 <- predict(model_a0, newdata=df_i_test, type = "response")
ps <- predict(model_ps, newdata=df_i_test, type = "response")
aipw_df <- df_i_test |>
  mutate(aipw_est = mu1 - mu0 + A*(Y - mu1)/ps - (1 - A)*(Y - mu0)/(1 - ps))

ate <- mean(aipw_df |> pull(aipw_est))
ate_se <- sd(aipw_df |> pull(aipw_est))/sqrt(nrow(aipw_df))

print(paste0("Estimated ATE: ", round(ate, 4), " (95%CI: ", round(ate - 1.96*ate_se, 4), "-", round(ate + 1.96*ate_se, 4), ")"))
```

```
## [1] "Estimated ATE: 0.0602 (95%CI: 0.0144-0.106)"
```

Alright! For our first fold, the above is our ATE and its 95%CI. let's complete all folds.


``` r
ate_vec <- c()

for (i in 1:k) {
  df_i_test <- df[(start[i]:end[i]),]
  df_i_train <- df[-c(start[i]:end[i]),]
  df_a0 <- df_i_train |> filter(A == 0)
  model_a0 <- glm(Y~. -A, data=df_a0, family = "binomial")
  df_a1 <- df_i_train |> filter(A == 1)
  model_a1 <- glm(Y~. -A, data=df_a1, family = "binomial")
  model_ps <- glm(A~W1+I(W2^2)+W3+W1:W2+W4, data=df_i_train |> select(-Y), family = "binomial")
  mu1 <- predict(model_a1, newdata=df_i_test, type = "response")
  mu0 <- predict(model_a0, newdata=df_i_test, type = "response")
  ps <- predict(model_ps, newdata=df_i_test, type = "response")
  aipw_df <- df_i_test |>
    mutate(aipw_est = mu1 - mu0 + A*(Y - mu1)/ps - (1 - A)*(Y - mu0)/(1 - ps))
  
  ate_vec <- c(ate_vec,aipw_df$aipw_est)
}

ate <- mean(ate_vec)
ate_se <- sd(ate_vec)/sqrt(nrow(df))
print(paste0("Estimated ATE: ", round(ate, 4), " (95%CI: ", round(ate - 1.96*ate_se, 4), "-", round(ate + 1.96*ate_se, 4), ")"))
```

```
## [1] "Estimated ATE: 0.0496 (95%CI: 0.0176-0.0815)"
```

The correct ATE is 0.0374. The estimated ATE is 0.0496 (95%CI: 0.0176-0.0815). Not bad! We are able to get a good estimate of the ATE even though our outcome model is misspecified. This is the beauty of AIPW, just like TMLE! 

OK, because we correctly specified the treatment model, what if we didn't know there is polynomial or interaction terms? Can machine learning help us here? Here we'll learn DML! We just need to swap the logistic regression models above with an ML and everything else should work just fine right? 🤔 

## Double Machine Learning {#dml}
So what is DML? From what I understand, Double Machine Learning is basically a way to use fancy machine learning models (like xgboost) to estimate a causal effect without messing up our confidence intervals. The problem is that ML models are great at prediction, but if we just plug their predictions straight into an ATE calculation, the estimate can be biased and our 95% CI can't be trusted. DML fixes this with two tricks. First, it uses an estimating equation that isn't too bothered by small mistakes in the models. Guess what? That's the AIPW formula we just wrote! Second, it uses cross-fitting, meaning the models are trained on one chunk of data and make predictions on another chunk they've never seen, kind of like not letting a student grade their own exam. The benefit? Our outcome model and propensity model don't have to be perfect, just reasonably good, and we still get a trustworthy ATE and CI. Pretty cool, we get the flexibility of ML and still get honest inference!

Alright, let's use our previous tidymodel code with TMLE and use LLM to modify it for us, below is the output. 


``` r
library(tidymodels)
library(future)

plan(multisession, workers = parallel::detectCores(logical = FALSE) - 1)

covs <- c("W1", "W2", "W3", "W4")

xgb_spec <- boost_tree(
  trees = 500,
  tree_depth = tune(), min_n = tune(), loss_reduction = tune(),
  mtry = tune(), learn_rate = tune()
) |>
  set_engine("xgboost") |>
  set_mode("classification")

# tune on `data` with inner CV, return a fitted workflow
tune_and_fit <- function(data, outcome, predictors, grid_size = 20, v = 5) {
  dat <- data |>
    select(all_of(c(outcome, predictors))) |>
    mutate(across(all_of(outcome), ~ factor(.x, levels = c(1, 0))))

  wf <- workflow() |>
    add_model(xgb_spec) |>
    add_formula(reformulate(predictors, outcome))

  grid <- grid_space_filling(
    tree_depth(), min_n(), loss_reduction(),
    finalize(mtry(), dat |> select(all_of(predictors))),
    learn_rate(), size = grid_size
  )

  res <- tune_grid(
    wf,
    resamples = vfold_cv(dat, v = v, strata = !!sym(outcome)),
    grid = grid,
    metrics = metric_set(mn_log_loss)
  )

  finalize_workflow(wf, select_best(res, metric = "mn_log_loss")) |>
    fit(data = dat)
}

# outer cross-fitting
k <- 5
set.seed(1)
df_cf <- df |> mutate(fold = sample(rep(1:k, length.out = n())))

aipw_ml <- map_dfr(1:k, function(i) {
  train <- filter(df_cf, fold != i)
  test  <- filter(df_cf, fold == i)

  fit_a1 <- tune_and_fit(filter(train, A == 1), "Y", covs)
  fit_a0 <- tune_and_fit(filter(train, A == 0), "Y", covs)
  fit_ps <- tune_and_fit(train, "A", covs)

  test |>
    mutate(
      mu1 = predict(fit_a1, test, type = "prob")$.pred_1,
      mu0 = predict(fit_a0, test, type = "prob")$.pred_1,
      ps  = predict(fit_ps, test, type = "prob")$.pred_1,
      ps  = pmin(pmax(ps, 0.01), 0.99),
      aipw_est = mu1 - mu0 + A*(Y - mu1)/ps - (1 - A)*(Y - mu0)/(1 - ps)
    )
})

ate    <- mean(aipw_ml$aipw_est)
ate_se <- sd(aipw_ml$aipw_est) / sqrt(nrow(aipw_ml))
print(paste0("Estimated ATE: ", round(ate, 4), " (95%CI: ", round(ate - 1.96*ate_se, 4),
             "-", round(ate + 1.96*ate_se, 4), "); True ATE: ", round(true_ATE, 4)))
```




```
## [1] "Estimated ATE: 0.0413 (95%CI: 0.0204-0.0621); True ATE: 0.0374"
```

Wow, that's pretty good! We didn't have to specify anything on all models and our ATE is pretty close to the true ATE! Alright, the above is not calibrated, why don't we learn about calibration next and then estiate the ATE and see if there is any change?

## Calibrated DML {#cdml}
So we'll add on a new function here which is calibration of the out of fold sample. We'll use PAVA (Pool Adjacent Violators Algorithm) to calibrate the predicted probabilities from the outcome and treatment models. 

### PAVA {#pava}
Steps are: Sort probability from lowest to highest, then use isotonic regression to get new probability using the true outcome for each model. These are our calibrated probabilities, for example:


``` r
isoreg(c(0, 0, 1, 0, 0, 0, 1, 0))$yf
```

```
## [1] 0.00 0.00 0.25 0.25 0.25 0.25 0.50 0.50
```

### Steps for cDML {#steps}

``` r
# Step 1: add row index
aipw_ml <- aipw_ml |> mutate(row = row_number())

# Step 2: isoreg mu1 on treated only
cal_mu1 <- aipw_ml |>
  filter(A == 1) |>
  arrange(mu1) |>
  mutate(mu1_star = isoreg(mu1, Y)$yf) |>
  select(row, mu1_star)

# Step 3: isoreg mu0 on untreated only
cal_mu0 <- aipw_ml |>
  filter(A == 0) |>
  arrange(mu0) |>
  mutate(mu0_star = isoreg(mu0, Y)$yf) |>
  select(row, mu0_star)

# Step 4: isoreg ps on everyone (treated side and control side)
cal_ps <- aipw_ml |>
  arrange(ps) |>
  mutate(ps1_star = isoreg(ps, A)$yf,
         ps0_star = rev(isoreg(rev(1 - ps), rev(1 - A))$yf)) |>
  select(row, ps1_star, ps0_star)

# Step 5: merge back, then fill mu1_star / mu0_star for the other arm
cdml_df <- aipw_ml |>
  left_join(cal_mu1, by = "row") |>
  left_join(cal_mu0, by = "row") |>
  left_join(cal_ps,  by = "row") |>
  arrange(mu1) |> fill(mu1_star, .direction = "downup") |>
  arrange(mu0) |> fill(mu0_star, .direction = "downup") |>
  arrange(row)

# Step 6: AIPW with calibrated values
cdml_df <- cdml_df |>
  mutate(
    ps1_star = pmax(ps1_star, 1e-3),
    ps0_star = pmax(ps0_star, 1e-3),
    cdml_est = mu1_star - mu0_star +
      A * (Y - mu1_star) / ps1_star -
      (1 - A) * (Y - mu0_star) / ps0_star
  )

ate_c <- mean(cdml_df$cdml_est)
se_c  <- sd(cdml_df$cdml_est) / sqrt(nrow(cdml_df))
print(paste0("cDML ATE: ", round(ate_c, 4), " (95%CI: ", round(ate_c - 1.96*se_c, 4),
             "-", round(ate_c + 1.96*se_c, 4), "); True ATE: ", round(true_ATE, 4)))
```

```
## [1] "cDML ATE: 0.0407 (95%CI: 0.0211-0.0604); True ATE: 0.0374"
```

Wow! It's closer to the truth and slightly narrow 95%CI too! Interesting! Let's assess it's coverage just like before! 

<p align="center">
  <img src="coverage_clipped.png" alt="image" width="100%" height="auto">
</p>

Wow, with the propensity score clipped at 0.01–0.99, all four methods land within or near the 93.6–96.4% range we'd expect from 1,000 simulations. The correctly specified benchmark covered 94.6% of the time, AIPW with the wrong outcome model and correct treatment model covered 95.7%, and DML covered 94.4%. That's double robustness and DML doing exactly what they promise! 🎉 cDML gave the narrowest CIs, but coverage slipped to 93.6% and the misses leaned right (4.4% vs 2.0%). Calibration barely moved the estimates, so a slightly narrower interval around a slightly low centre makes the truth fall above it more often. 

Also, apparently there are 2 Van Der Laans, [Lars Van Der Laans](https://larsvanderlaan.github.io/) and [Mark Van Der Laans](https://biostats.bepress.com/ucbbiostat/paper213/). I was a tad confused initially. We were familiar with Mark's work because of TMLE, and then as we're learning DML, the same last name came up again and I was like why would he create 2 methods that estimate ATE? And then realized that these are 2 different people. 

There you go! From AIPW -> DML -> cDML! We now have options TMLE or DML/cDML, is the question.
  
## Opportunities For Improvement {#opportunities}
- Try superlearner with it
- Apply AIPW in a project
- Code isoreg from scratch just to get an idea
- Try different ML models to see if there is a difference in ATE and coverage; maybe this time use DoubleML package.

  
## Lessons learnt {#lessons}
- learnt AIPW, DML, and then cDML
- learnt isoreg


If you like this article:
- please feel free to send me a [comment or visit my other blogs](https://www.kenkoonwong.com/blog/)
- please feel free to follow me on [BlueSky](https://bsky.app/profile/kenkoonwong.bsky.social), [twitter](https://twitter.com/kenkoonwong/), [GitHub](https://github.com/kenkoonwong/) or [Mastodon](https://rstats.me/@kenkoonwong)
- if you would like collaborate please feel free to [contact me](https://www.kenkoonwong.com/contact/)
