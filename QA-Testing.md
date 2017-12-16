This document lists a variety of manual tests that should be performed to ensure that we do not encounter and regressions when releasing new versions of the RECAP Extensions. In general, these tests should be run on both the Firefox and Chrome browsers. We are seeking a contributor that can automate these tests using selenium.

# Tests

## Icon and notifications

1. Is the icon gray when at a non-pacer site? Yes.

1. Is the icon blue when on a PACER site? Yes.

1. If you switch from the PACER website, where you have a blue icon, to another website, does it go back and forth from blue to gray and back? Yes.

1. Is there a warning when you're on [an appellate PACER website][ca9] in both the icon and in the icon mouseover? Yes.

1. If you disable receipts in your PACER options, do you get a warning icon and message?

1. If you use the options to temporarily disable RECAP, do you get the X'ed out icon immediately? (This is currently broken until you switch tabs)


## Uploads

1. Does a docket upload with good data?

1. Does the attachment page upload with good data?

1. Does a PDF upload with good data?


## Checking for documents

1. Do you see a notification on the following pages that a document is available in the RECAP Archive:

 - https://ecf.dcd.uscourts.gov/cgi-bin/DktRpt.pl?178502

1. Is there any notification about available documents on [this page when you're logged out][docket]. 



[ca9]: https://ecf.ca9.uscourts.gov/