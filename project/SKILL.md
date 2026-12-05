---
name: svm-report
description: Prepare a dataset, tune and fit support vector machine classifiers, evaluate them with nested cross-validation that respects grouped rows, and write a short interpreted report. Use when the user asks for an SVM analysis of a labeled dataset and gives the data file, the response, and a seed.
---

The user gives the data file, the response, the predictors, and a seed, either as $ARGUMENTS or in the
message. Ask once if one is missing. Ask also whether the rows are independent. If several rows come from the
same subject, animal, site, or session, get the column that identifies the group. Assume nothing else about
the data. When a step leaves a choice open, make the simplest choice and list it under "Choices" at the end of
the report.

1. Data check. Report n, p, the class counts, the predictor types, and how many predictors have missing
   values. If there are groups, report how many there are and how many fall in each class. Flag in the report
   a class under 10% of the rows, p larger than n / 10, and fewer than 10 groups in any class.
2. Preparation, in this order. Drop every predictor missing in more than 5% of rows. Then drop every row
   missing more than half of the remaining predictors. List what was dropped. Code categories as the user
   says. Take logs only if all predictors are positive and more than half have skewness above 1, and report
   the share either way. Median imputation and standardization are fitted inside each fold on the fitting rows
   only.
3. Folds. Use K = 5 outer folds made with the seed. Without groups, stratify rows by class. With groups, sort
   the group IDs as text, give each group one label (its class), run a stratified K-fold over the groups in
   that order, and send all rows of a group to its fold. Print the table of groups by class and fold. Every
   class must appear in every test fold. If a class has fewer than K groups, lower K to that number (not below
   3) and say so. Inner folds are made the same way with the same seed on each outer training set. Use the
   same folds for every setting.
4. Kernels and grid. Linear kernel with C in {0.01, 0.1, 1, 10, 100}. Radial kernel with the same C values and
   gamma in {0.1/p, 1/p, 10/p}, where p counts the predictors left after step 2. Add a polynomial kernel
   (degree 2, coef0 = 1, gamma = 1/p, same C values) only when p is under 20. Everything else stays at the
   library default, and the report names the library and says how more than two classes are handled.
5. Tuning and evaluation are separate. The error of a setting is the mean of its fold errors and its SE is the
   sd of the fold errors (divisor K - 1) divided by sqrt(K). Inside each outer training set, pick the setting
   by inner CV with the one-SE rule: take the best setting's error plus its SE as the threshold, and among the
   settings at or under it take the simplest, in the order linear, polynomial, radial, then the smallest C,
   then the smallest gamma. Predict the outer test fold with that setting. From the pooled outer predictions
   report accuracy, balanced accuracy, the majority-class baseline, the confusion matrix, and recall for each
   class. Report the SE of accuracy across the outer folds. With groups, also report accuracy by group after a
   majority vote over each group's rows (a tied vote counts as wrong), how many groups have every row wrong,
   and the share of all row errors that come from groups whose vote is wrong.
6. Final model. Run the same selection once on all rows with the outer folds, refit the chosen setting, and
   report it with its number of support vectors. Its CV error is not the performance estimate. Step 5 is.
7. Figure and table from the all-rows selection. One figure about 6.5 x 2.6 in: CV error against C on a log
   axis, one line per kernel (per gamma for radial), SE bars, a horizontal line at the threshold, Okabe-Ito
   colors. One table with a row for the lowest-error setting of each kernel and a marked row for the final
   setting if it differs: kernel, settings, CV error, SE, number of support vectors after an all-rows refit.
8. Interpretation. Say whether the best curved setting is under the best linear error minus its SE, how the
   number of support vectors changes with C for the chosen kernel, which classes are confused with which, and
   whether the errors sit in a few groups. For predictor importance, permute each predictor in each outer test
   fold (10 repeats, the model fitted for that fold, accuracy as the score), average over folds, and list the
   top 8. Every number in the text must come from output printed in this run.
9. Report. Write one self-contained HTML file plus the script that made it, 11-point font, letter size, at
   most two pages when printed. Order: title line (data, n, p, groups, seed), data check and preparation,
   method in three or four sentences, figure, table, outer-fold performance with the confusion matrix,
   findings, limitations, choices. Keep the confusion matrix on one page (page-break-inside: avoid). Print to
   PDF and check the page count. Cut words before shrinking the figure, and never drop the table, the figure,
   or the performance numbers.
