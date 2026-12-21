# Resubmission printify 1.0.4
Last CRAN release was on 14.07.2026.

### Fixed

* `print_step()`: Multi line messages are now reduced to one liners to make sure they won't be displayed twice.

### Optimization

* Plain text messages without bracket placeholders now skip the formatting/substitution work, message token handling no longer recomputes the call stack, and suppression checks are lighter. This reduces overhead and memory allocation when many messages are produced.

### Additionally

* `README`, `DESCRIPTION`: Removed `DeepWiki` link because it caused false positives in CRAN checks lately.


## R CMD check results

0 errors | 0 warnings | 0 note
