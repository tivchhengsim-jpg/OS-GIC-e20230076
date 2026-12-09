# OS Lab 04 — Redirection and Pipelines

## 1. Objective

Practice Linux commands for selecting CSV records, extracting fields, counting records, redirecting output, and handling errors.

## 2. Personal Values

- Status: done
- Other: paid

## 3. Core 1 — Select, Extract, and Count

- grep '^done,' selects records whose first field is exactly done.
- cut -d, -f2 extracts the quantity field.
- wc -l counts matching records.
- tee displays output while saving it.

Result: 3 matching records.

The comma in ^done, prevents records such as done-late from matching.

## 4. Core 2 — Changed Inputs

Two input cases were tested:

- No-match input: 0 matching records.
- Changed input: 4 matching records.

The done,7 record adds one matching record, not seven.

Using >> appends the second count without overwriting the first count.

## 5. Missing-File Test

The missing-file test demonstrates that:

- stdout (1) contains normal output.
- stderr (2) contains error messages.
- A missing file causes cat to return a nonzero exit status.

The error was saved in stderr.txt, while stdout.txt remained empty.

## 6. Pipeline Explanation

A pipe (|) passes the stdout of one command to the next command.

wc -l counts lines, not the sum of quantities.

A pipeline can return exit status 0 even when an earlier command fails because the pipeline normally reports the exit status of its final command.

## 7. Verification

All five Lab 04 milestones passed using oslab check lab4.

## 8. Evidence

The submission includes checkpoint.txt and the required files in evidence/.
