## Version Changes

### New features in Version 2.2

* The program now accepts an extra parameter, evaluationdata. This file contains data about objects for which we have the correct answer, _but_ we do not pass the values of the correct labels as gold data in the algorithm. Instead these values are used purely to evaluate the performance of the algorithm in estimating the correct category label for the objects, and estimating the quality of the workers. This allows for easy execution of dry-runs to examine the performance of the algorithm on known data, before launching the system to handle unknown data and workers.

### New features in Version 2.1

* In the file object-probabilities.txt, we now report the expected misclassification cost of each example either following the DawidSkene (DS Cost) or following a naive vote (MajorityVote Cost), and we also list the misclassification cost if we just classify the item according to the prior probabilities (NoVote Cost). Using these numbers, we can estimate the improvement in data quality as a result of the labeling process. If the DS Cost is 0, then the algorithm is confident that the item has the correct label. The higher the DS cost (and the closer it is to the NoVote cost) the lower the improvement in data quality.


### New features in Version 2.0

* Better organization of output files with more information about the workers' quality
* Code refactored and works with data files that contain millions of entries

### New features in Version 1.0

* We now report a "quality score" that ranges from 0% to 100%
* We now show the number of objects labeled by each worker.

### New features in Version 0.1

* Ability to upload labels for objects with known classification (i.e., "gold" data) for improved estimation of labeler's quality. See http://behind-the-enemy-lines.blogspot.com/2010/09/worker-evaluation-in-crowdsourcing-gold.html for a longer discussion
* Ability to customize classification costs. For example, classifying "porn" as "not porn" may be costlier than classifying "not porn" as "porn": the first error may expose children to porn, while the second simply blocks some users from seeing the resource.
