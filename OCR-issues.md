Due to intermittent issues with OCR, we need to decide how much effort we want to invest in fixing it, or whether OCR support is something that we will postpone in Iris until a later date.

In order to monitor our progress, it is important to leave the current unit test for OCR unchanged. 

* Open questions:
    * Why are results so different across machines, even on the same platform? If they are using the same libraries, shouldn't they be the same?
    * What are the exact failures from the OCR unit tests? Which lines are asserting false? If you have debug output, include it here.
    * How close are the returned text results to what's on screen? 
    * What are common errors in the OCR text results?
    * What influences the accuracy of OCR?
    * Is OCR for Regions working as well as full-screen OCR?
    * How do our OCR results compare to Sikuli?
    * Is OCR something we can rely on or not? How much of the problem is in Tesseract vs Iris?
    * If we know what the problems are, what do we need to do to fix them? How long will it take?