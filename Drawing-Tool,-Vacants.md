![Drawing Tool](https://cloud.githubusercontent.com/assets/4949019/7281248/a1eb6d80-e928-11e4-85aa-9f912b8b6edc.png)

## Drawing methods

* **Random number** - Start times are set by random number no checks are made.
* **Equidistant clubs** - Start times are set by random number, clubs are spread equidistantly to avoid starting of two runners from same club in the row. This method gives always the same result when triggered more times.
* **Randomized equidistant clubs** - Like _Equidistant clubs_, but the result is randomized afterwards. Two runners from same club still do not run in the row after randomization. It is preferred and recommended method.

**Gap between classes:** If you need a gap between classes within a start slot, insert some "vacants after". The gap is not visible in the drawing diagram.

**Vacants:** Vacants are not stored in database as competitors (in contrast to other software). You can define three types of vacants:
* Vacants before (number of vacants is inserted at the beginning of the class),
* Vacants every (one vacant is inserted every X intervals),
* Vacants after (number of vacants is inserted at the end of the class)