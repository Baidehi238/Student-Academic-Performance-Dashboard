# Data Dictionary -- Student Academic Performance Dashboard

This document describes the tables and fields visible in the Power BI
data model screenshot supplied for this project. The `Subjects` table is
excluded because it was deleted after the screenshot was taken.

## 1. Main Table

The central table containing student-level subject result records.

  -----------------------------------------------------------------------
  Column                              Description
  ----------------------------------- -----------------------------------
  `Base Subject Code`                 Normalised subject code used to
                                      group subject records.

  `CGPA`                              Student's cumulative grade point
                                      average, repeated across subject
                                      records where applicable.

  `Grade`                             Grade awarded for the subject
                                      record.

  `Grade Sort`                        Sort-order value used to control
                                      the display order of grades.

  `Grade Status`                      Status classification for the
                                      subject record, including values
                                      such as `PASS` and `FAIL`.

  `Name`                              Student name.

  `RESULT`                            Result value recorded for the
                                      subject entry.

  `Roll Number`                       Student roll number used to
                                      identify distinct students.

  `SGPA`                              Student's semester grade point
                                      average.

  `Subject Code`                      Subject identifier as recorded in
                                      the source data.

  `Subject Type`                      Assessment classification, such as
                                      Theory or Practical.
  -----------------------------------------------------------------------

### Measures in Main Table

-   `Average CGPA`
-   `Failed Records`
-   `Grade Distribution %`
-   `Maximum CGPA`

See [DAX_Measures.md](DAX_Measures.md) for the formulas and
explanations.

## 2. Result

A table used for result and CGPA analysis.

  -----------------------------------------------------------------------
  Column                              Description
  ----------------------------------- -----------------------------------
  `CGPA`                              CGPA value used for the result
                                      analysis.

  `CGPA (bins)`                       Grouping/bins of CGPA values, used
                                      for distribution analysis.

  `Final Result`                      Calculated result classification.

  `Name`                              Student name.

  `Result`                            Result category recorded for the
                                      student.
  -----------------------------------------------------------------------

## 3. Subjects result

A subject-level summary table containing student counts and pass-rate
information.

  -----------------------------------------------------------------------
  Column                              Description
  ----------------------------------- -----------------------------------
  `Actual Students`                   Actual student count associated
                                      with the subject summary.

  `Fail Students`                     Number of students classified as
                                      failed for the subject.

  `NRF Students`                      Number of students classified as
                                      having no result found.

  `Pass %`                            Pass percentage for the subject.

  `Pass Students`                     Number of students classified as
                                      passed for the subject.

  `Subject Code`                      Subject identifier.

  `Subject Name`                      Subject name or description.

  `Total Students`                    Total student count used in the
                                      subject summary.
  -----------------------------------------------------------------------

## 4. Record Not Found

A table containing student identifiers for records that were not found.

  Column          Description
  --------------- ----------------------
  `Name`          Student name.
  `Roll Number`   Student roll number.

## 5. Overall (2)

A table containing an overall student-count field.

  -----------------------------------------------------------------------
  Column                              Description
  ----------------------------------- -----------------------------------
  `TOTAL STUDENT`                     Overall student count. The model
                                      view screenshot displays the value
                                      `204`.

  -----------------------------------------------------------------------

## 6. Grade Order

A supporting table used to control grade ordering in visuals.

  Column        Description
  ------------- ----------------------------------------------------
  `Grade`       Grade label used in the grade distribution visual.
  `SortOrder`   Numeric/order value used to sort grade labels.

## Model notes

-   `Main Table` contains the subject-level result fields used in the
    report.
-   `Grade Order` supports the grade ordering used by the grade
    distribution visual.
-   The `Subjects` table visible in an earlier model screenshot was
    deleted afterwards and is therefore not included in this dictionary.
-   Field descriptions are based on the visible field names, report
    context, and screenshots supplied. Where the source field name alone
    does not establish a precise business definition, the description is
    intentionally kept general.
