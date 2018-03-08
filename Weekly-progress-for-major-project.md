# This is a Wiki for Major project
## Weekly progress

### Week 1 (December 26 - 31, 2017)
- Identified potential bug in BytesInFlight function of TcpSocketBase [1].
- Submitted final draft of "Implementation and validation of BLUE and PI queue disciplines in ns-3" in SIMPAT [2].

### Week 2 (January 01 - 07, 2018)
- Attended COMSNETS conerence in Bangalore.

### Week 3 (January 08 - January 14, 2018)
- Completed implementation of Proportional Rate Reduction algorithm in ns-3 [3].
- Designed test cases for validation of PRR algorithm.

### Week 4 (January 15 - 21, 2018)
- Started with the scenario design for PRR evaluation.
- Started with the paper drafting for WNS-3 2018 on major project.

### Week 5 (January 22 - 28, 2018)
- Sent a followup mail to Natale regarding the doubt in BytesInFlight function [4].
- Created a bug with ID 2859 in bugzilla regarding the same [5].
- Continued with paper writing.
- Continued with scenario design for PRR evaluation.

### Week 6 (January 29 - February 04, 2018)
- Continued with paper writing.
- Completed scenario design for PRR evaluation and started graphs generation.

### Week 7 (February 05 - 11, 2018)
- Sent the initial results to guide for verification and started working on feedback.
- Continued with paper writing and comment correction.

### Week 8 (February 12 - 18, 2018)
- Sent a mail to Natale about a query regarding implementation of RFC 6675 in Linux.
- Completed the paper with proper results and submitted the same.
 
### Week 9 (February 19 - 25, 2018)
- Reviewed Natale's code and provided feedback.
- Submitted a patch on bugzilla to make the bytesInFlight test suite working [5].
- Set up a repo to reproduce the results presented in the paper.

### Week 10 (February 26 - March 04, 2018)
- Updated issues in AQM Evaluation Suite.
- Stated with refactoring the PRR code under modified TcpSocketBase.

### Week 11 (March 05 - 11, 2018)
- Continuing with the refactoring.
- Going to start the evaluation of PRR in wireless environment.

## References
[1] http://mailman.isi.edu/pipermail/ns-developers/2017-December/014229.html

[2] https://www.sciencedirect.com/science/article/pii/S1569190X18300029

[3] https://github.com/Viyom/ns-3-dev-git/tree/ModularizationOfFastRecovery

[4] http://mailman.isi.edu/pipermail/ns-developers/2018-January/014260.html

[5] https://www.nsnam.org/bugzilla/show_bug.cgi?id=2859