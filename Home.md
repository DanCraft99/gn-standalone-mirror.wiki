Welcome to the gn-standalone-mirror wiki!

To submit your patch to Chromium

Follow the steps at https://www.chromium.org/developers/contributing-code#TOC-Uploading-a-change-for-review.


In summary:

a) Register as contributor following the "Legal stuff".

b) Checkout chromium source code

https://www.chromium.org/developers/how-tos/get-the-code

c) Make your patch ready in a local branch

d) Upload your patch for review

e) Code review & updates 

Normally prepare and submit your patches in one single source checkout. In cases of multiple checkouts in multiple OSes, run "git cl issue TicketNumber" to reuse the same ticket number before patch submissions. Otherwise, new review ticket will be issued for your new patch instead of being put into your existing review ticket.

f) Running automated tests

If you do not have commit right, the reviewer will be and need to be the one that triggers the test build run before that patch can be released to the Chromium source tree.
 
f) Patch accepted and merged to Chromium

Ref:
1) Do contribute your patch at https://groups.google.com/a/chromium.org/forum/#!topic/gn-dev/EJw9PehAIgc.
2) Chromium review process: update patch. https://groups.google.com/a/chromium.org/forum/#!topic/gn-dev/gsv9haov8fA
