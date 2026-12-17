# DAX Measures -- Student Academic Performance Dashboard

This document records the DAX measures used in the Power BI dashboard.
The formulas below are transcribed from the Power BI screenshots
provided for this project.

## 1. Average CGPA

``` dax
Average CGPA =
AVERAGEX(
    VALUES('Main Table'[Roll Number]),
    CALCULATE(MAX('Main Table'[CGPA]))
)
```

**Purpose:** Calculates the average CGPA across distinct students.

**How it works:** - `VALUES('Main Table'[Roll Number])` returns the
distinct roll numbers in the current filter context. -
`MAX('Main Table'[CGPA])` retrieves the CGPA value for each student. -
`AVERAGEX` averages those per-student CGPA values.

## 2. Maximum CGPA

``` dax
Maximum CGPA =
MAXX(
    VALUES('Main Table'[Roll Number]),
    CALCULATE(MAX('Main Table'[CGPA]))
)
```

**Purpose:** Finds the highest CGPA among distinct students in the
current filter context.

**How it works:** - `VALUES('Main Table'[Roll Number])` creates a list
of distinct students. - `CALCULATE(MAX('Main Table'[CGPA]))` evaluates
the CGPA for each student. - `MAXX` returns the highest of those
per-student values.

## 3. Failed Records

``` dax
Failed Records =
CALCULATE(
    COUNTROWS('Main Table'),
    'Main Table'[Grade Status] = "FAIL"
)
```

**Purpose:** Counts the rows in `Main Table` where `Grade Status` is
`FAIL`.

**How it works:** - `COUNTROWS('Main Table')` counts rows in the
table. - `CALCULATE` applies the filter `Grade Status = "FAIL"` before
returning the count.

**Note:** This measure counts failed records, not necessarily distinct
students. A student may have more than one failed subject record.

## 4. Grade Distribution %

``` dax
Grade Distribution % =
DIVIDE(
    CALCULATE(
        COUNTROWS('Main Table'),
        TREATAS(
            VALUES('Grade Order'[Grade]),
            'Main Table'[Grade]
        )
    ),
    CALCULATE(
        COUNTROWS('Main Table'),
        REMOVEFILTERS('Grade Order'),
        REMOVEFILTERS('Main Table'[Grade]),
        'Main Table'[Grade] <> "RESULT NOT FOUND",
        NOT ISBLANK('Main Table'[Grade])
    ),
    0
)
```

**Purpose:** Calculates the percentage of records for each grade within
the current subject/filter context.

**How it works:** - The numerator counts rows matching the grade
selected from `Grade Order`, using `TREATAS` to apply that grade to
`Main Table[Grade]`. - The denominator removes grade filters while
retaining other report context, and excludes `RESULT NOT FOUND` and
blank grades. - `DIVIDE` safely handles a zero denominator by returning
`0`.

**Note:** The denominator removes filters from the grade-order table and
the `Main Table[Grade]` column, but preserves other applicable filters
such as the subject context. This allows the grade percentages to be
compared within a subject.

------------------------------------------------------------------------

## Implementation notes

-   The measures use the `Main Table` and `Grade Order` tables.
-   `Average CGPA` and `Maximum CGPA` iterate over distinct roll
    numbers.
-   `Failed Records` is a row count, not a distinct-student count.
-   `Grade Distribution %` excludes missing-result and blank-grade rows
    from its denominator.
-   Results depend on the current report filter context, including
    slicer selections.

*Formulas transcribed from the Power BI formula-bar screenshots supplied
for this project.*
