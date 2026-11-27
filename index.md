SP-BN PAYROLL RECONCILIATION
DETAILED PAYROLL RULES
FROZEN MASTER VERSION


A. PURPOSE

Reconcile SP Portage Bill payroll against BN Payroll Summary.

SP is the primary payroll source.

BN is used to validate:

- Earnings.
- Deductions.
- Activity periods.
- Settlement movements.
- Balances.
- Transfers.
- Sign-off treatment.

The SP_BN_Discrepancy_Master is an ACTIVE unresolved discrepancy register.


B. EMPLOYEE MATCHING

Use:

SP EMP CODE
=
BN Crew IPN

Rules:

1. Never match by crew name alone.
2. Normalize EMP CODE/IPN.
3. Treat different IPNs as different crew even when names are identical.
4. Review all source rows belonging to the IPN.


C. PAYROLL PERIOD

Use only records relevant to the payroll period under review.

Earlier balances may still be required to understand:

- Previous Balance.
- Beginning Balance.
- Transfers.
- Sign-off settlement.
- Deferred payment.

Do not discard prior-period context when it affects the current balance chain.


D. SP DATA COLLECTION

For every EMP CODE:

1. Search the full workbook.
2. Identify all applicable rows.
3. Include:
   - Main payroll.
   - Continuation rows.
   - Off-signers.
   - Split periods.
   - Transfer-related rows.
4. Aggregate the payroll position where required.
5. Preserve sign-off and settlement items separately long enough to determine their meaning before aggregating totals.


E. BN DATA COLLECTION

For every Crew IPN:

1. Identify every activity row.
2. Review Activity Code.
3. Include relevant:
   - SAIL.
   - STBY.
   - Settlement.
   - Sign-off.
   - Transfer activity.
4. Determine the chronological payroll/balance flow.
5. Aggregate compatible earnings and deductions.
6. Do not blindly aggregate Beginning Balance or Final Balance fields.

Where SAIL/STBY are split, trace:

STBY current movement
→ transfer/beginning balance
→ SAIL
→ Final Balance


F. CORE EARNINGS COMPARISON

Compare applicable components including:

- Basic Wages.
- Leave Pay.
- Variable / Additional OT.
- Fixed OT.
- Uniform Allowance.
- Supplementary Allowance.
- GMDSS Allowance.
- Pension Fund.
- Superior Certificate / Ticket Allowance.
- Vessel Age Allowance.
- Electrical Engineer Allowance.
- Performance Bonus.
- Junior Electrical Engineer Allowance.
- Rejoining Incentive.
- Reimbursed Land Transport / Hotel / Boiler Suit.
- Reimbursed Medical / Dental Fees.
- Reimbursed Meal Fees.
- Overdue Extension Incentive.
- Ex-Work items.
- Supplementary Allowance at Sign Off.
- Performance Bonus Paid at Sign Off.
- Previous Month Adjustment.
- LNG Dual Fuel Vessel Allowance.
- Any relevant additional earning field.


G. CORE DEDUCTION COMPARISON

Compare applicable components including:

- Allotment Regular / Special.
- BN Allotment C.
- BN Allotment V.
- Vol Allotment.
- Cash Advance.
- Bonded Stores.
- Communications.
- Calling Cards / Data Cards / Recover Adjustment.
- SB&T.
- SB&TFULL.
- Chinese Social Welfare deductions.
- CPF contribution where relevant.
- CDAC where relevant.
- Travel or recovery-related deductions.
- Other valid payroll deductions.


H. TOTALS

Compare:

SP Total Earnings
vs
aggregated BN Total Earning.

SP Total Deduction
vs
aggregated BN Total Deduction.

If totals differ:

Do not stop at the total.

Reconcile the component differences.

The component differences should explain the total difference.

If they do not:

Continue checking all applicable SP and BN rows.

If still unexplained:

PENDING USER REVIEW.


I. BALANCE CHAIN

Always review:

- SP Previous Balance.
- BN Begin Bal.
- BN Curr. Month.
- BN Trf. Amt.
- SP Transfer From.
- SP Transfer To.
- SP Final Balance.
- BN Final Bal.
- BN End Bal where relevant.

Do not classify based only on the sign of Final Balance.

Determine whether the balance represents:

- Amount payable to crew.
- Amount recoverable from crew.
- Deferred settlement.
- Transfer between rows.
- Sign-off settlement.
- Adjustment.
- Rounding.
- Unresolved payroll error.


J. SAIL/STBY RULE

When BN activity is split:

1. Locate all SAIL rows.
2. Locate all STBY rows.
3. Aggregate payroll components where appropriate.
4. Trace STBY transfer/current balance into SAIL Begin Bal or vice versa according to the activity sequence.
5. Avoid double-counting transferred balances.
6. Compare the combined BN economic result with SP.

If SP and combined BN reconcile:

Do not flag the SAIL/STBY split itself.


K. SIGN-OFF RULE

Before generating a sign-off discrepancy, check:

- Sign-off date.
- Ordinary Supplementary Allowance.
- Supplementary Allowance at Sign Off.
- Ordinary Performance Bonus.
- Performance Bonus Paid at Sign Off.
- Reimbursed Meal Fees.
- Reimbursed transport/hotel.
- STBY activity.
- Transfer values.
- Allotment / Vol Allotment.
- Payslip where available.

A sign-off presentation difference is not automatically underpayment or overpayment.

If payslip and the balance chain confirm correct payment:

Close the case.


L. VOL ALLOTMENT RULE

A negative BN Final Balance or End Balance is NOT automatically an overpayment.

Before classifying the case:

1. Check BN Vol Allotment.
2. Check whether the amount is part of normal sign-off or settlement treatment.
3. Check SP deductions.
4. Check the payslip where available.
5. Compare BN Total Deduction with SP Total Deduction.
6. Trace the resulting BN Final/End Balance.

If the Vol Allotment is valid and correctly explains the BN balance, while SP/payslip confirms correct payment:

Do not classify as underpayment or overpayment.

Close the row if no further correction or monitoring is required.


M. DUPLICATE BN VOL ALLOTMENT RULE

A known BN user-entry error can occur when Vol Allotment is entered twice.

Use the following detection pattern:

- SP and BN Total Earnings reconcile.
- SP/payslip supports the correct payroll amount.
- BN Total Deduction is higher than SP because the Vol Allotment has been included twice.
- The excess BN deduction equals the duplicated Vol Allotment amount.
- BN produces a corresponding negative Final Balance or End Balance.
- The negative balance corresponds to the extra duplicated Vol Allotment amount.
- There is no supporting SP/payslip evidence that the crew was actually overpaid or underpaid.

Do not conclude duplication from a negative balance alone.

Confirm the arithmetic:

BN Total Deduction
-
Correct SP-supported Total Deduction
=
extra duplicated Vol Allotment

and confirm that the BN negative balance is explained by that same duplicate-entry movement after considering Beginning Balance, SAIL/STBY and transfers.

When confirmed:

Primary classification:

PENDING USER REVIEW - Duplicate BN entry identified -

The REMARKS should state:

- SP and BN Total Earnings.
- SP Total Deduction.
- BN Total Deduction.
- Duplicated Vol Allotment amount.
- BN Final/End Balance.
- That the Vol Allotment was entered twice in BN by user error.
- That SP/payslip confirms there was no crew underpayment or overpayment.
- That the item remains active only to verify BN correction/reversal.

Example wording:

PENDING USER REVIEW - Duplicate BN entry identified - October SP and BN Total Earnings match. BN Total Deduction is higher because the Vol Allotment was entered twice in BN by user error. The resulting negative BN Final/End Balance corresponds to the duplicated Vol Allotment amount. SP and the payslip confirm there was no overpayment or underpayment. No user action is required. Keep active to verify the BN correction or reversal in the next payroll.

IMPORTANT USER-ACTION RULE:

Although the primary workbook classification remains PENDING USER REVIEW for visibility of the BN data-entry error, once the duplication pattern is confirmed from the available evidence:

✅ NO ACTION REQUIRED

Do NOT ask the user to reconfirm the known duplicate-entry pattern.

Keep the case active only until the BN correction or reversal is verified.

If the arithmetic only resembles duplication but cannot be proven:

🚩 USER REVIEW REQUIRED

Ask the user to confirm whether the Vol Allotment was duplicated.


N. COMMUNICATIONS RULE

BN Comm represents communications deduction.

Typical example:

Additional satellite internet purchased by crew.

Compare against:

SP CALLING CARDS / DATA CARDS / RECOVER ADJ.

If BN deducted communications but SP did not:

SP deduction is understated.

This may mean SP paid/retained too much for the crew.

Classify OVERPAID only after confirming the deduction is valid.


O. CHINESE SOCIAL WELFARE RULE

BN may use named Chinese Social Welfare deduction fields.

SP may use:

SB&T
or
SB&TFULL.

Treat equivalent amounts as reconciled even when labels differ.

Do not classify a label difference as a payroll error.


P. REIMBURSEMENT RULE

When BN and SP differ on reimbursement:

Determine:

1. Was the reimbursement valid?
2. Was the amount actually paid?
3. Is it in another BN activity row?
4. Is it represented through Final Balance?
5. Does the payslip show payment?

If paid correctly:
Close.

If confirmed unpaid:
UNDERPAID.

If validity/payment cannot be determined:
PENDING USER REVIEW.


Q. DAY-COUNT RULE

If SP and BN use different payroll days:

Compare the resulting differences in:

- Basic Wages.
- Leave Pay.
- OT.
- Uniform Allowance.
- Pension.
- GMDSS.
- Relevant allowances.

If the day-count difference fully explains the earnings difference:

The numerical cause is established.

Determine whether the day count itself is correct.

If correctness cannot be established:
PENDING USER REVIEW.

If confirmed that a payroll day was not paid when it should have been:
UNDERPAID.


R. PREVIOUS BALANCE

A Previous Balance alone is not an error.

Determine whether it:

- Came from prior payroll.
- Was applied in current payroll.
- Cleared.
- Partially cleared.
- Remains outstanding.

If correctly applied and cleared:
Remove the row.

If correctly applied but remains non-zero:
REVIEW - Balance Tracking.

If origin is unexplained:
PENDING USER REVIEW.


S. FINAL BALANCE

Final Balance zero:
Usually supports closure if all other components reconcile.

Final Balance non-zero:
Investigate the cause.

If SP and BN show the same non-zero balance:
Usually REVIEW - Balance Tracking, not underpayment/overpayment.

If a tiny rounding balance remains:
REVIEW - Balance Tracking unless immaterial under an adopted rounding rule.

If Final Balance is mathematically impossible from the displayed payroll:
ABNORMAL.


T. MISSING PAYROLL RECORD

If an existing discrepancy crew member has no record in the next payroll:

Do not clear.

Do not assume settlement.

Keep the latest supported issue active.

State that later payroll evidence was not found.

Only remove after settlement evidence exists.


U. UNDERPAID

Use only when there is a confirmed unpaid entitlement.

The remark should state:

- What was not paid.
- Correct amount.
- SP amount.
- BN amount.
- Confirmed outstanding amount.

Keep active until payment is confirmed.


V. OVERPAID

Use only when a confirmed valid deduction/recovery/payment treatment shows SP gave the crew too much.

State:

- Component.
- SP amount.
- BN amount.
- Difference.
- Recovery required.

Do not classify based only on a negative BN balance.


W. ABNORMAL

Use when payroll/balance behaviour is demonstrably wrong.

Examples:

- Mathematical Final Balance error.
- Impossible balance chain.
- Confirmed system error.

State why it is incorrect.


X. REVIEW

Subtypes:

REVIEW - Balance Tracking
REVIEW - Settlement Verification
REVIEW - Sign-Off Settlement
REVIEW - Deferred Payment

Use REVIEW where the issue can remain active without requiring immediate user input.

Future payroll checking is the assistant's responsibility once later files are supplied.

Chat status:

✅ NO ACTION REQUIRED


Y. PENDING USER REVIEW

Normally use where a question cannot be resolved from the available evidence.

Remark must contain the precise unresolved question.

Chat status:

🚩 USER REVIEW REQUIRED

Exception:

A confirmed duplicate BN Vol Allotment case remains PENDING USER REVIEW for Master visibility but shows:

✅ NO ACTION REQUIRED

because the cause is already established and only BN correction/reversal needs future verification.


Z. CLOSURE

Remove a row when evidence establishes resolution.

Valid closure evidence includes:

- Later payroll clearing balance.
- Correct SP and BN close-out.
- Payslip verification.
- Confirmed payment.
- Valid adjustment explaining balance.
- Valid sign-off processing.
- Recovery/reversal completed.

Do not keep resolved items for history.


AA. MASTER CELL POPULATION

Populate discrepancy cells with meaningful differences/current tracked amounts.

Leave zero discrepancy values blank.

Use headers rather than fixed Excel letters.

Month = latest evidence used.


AB. REMARKS

REMARKS must describe the CURRENT active issue.

Do not preserve obsolete historical wording.

A good remark answers:

1. What happened?
2. What do SP and BN show?
3. What explains the difference?
4. Is money actually owed/recoverable?
5. Why is the row still active?
6. What will close it?


AC. HIGHLIGHTING

Follow the established Master colour convention.

Blue:
Reference/balance field.

Orange:
Underpaid component or non-zero balance requiring attention.

Red:
Overpaid component.

Yellow:
Total mismatch / attention field.

No highlight:
Normal or immaterial value.

Highlighting must agree with REMARKS.

A confirmed BN duplicate-entry issue should not be highlighted as a genuine crew underpayment/overpayment merely because the erroneous BN total differs.


AD. ACTIVE REGISTER

Master contains unresolved cases only.

Resolved rows must be removed.

Do not create duplicate active rows.

When an older active row is encountered:

Reassess it using current rules rather than preserving an obsolete classification.


AE. CURRENT-VESSEL UPDATE COUNTS

For each reconciliation run calculate:

- Rows added.
- Rows modified.
- Rows removed.

These apply ONLY to the vessel currently processed.


AF. CUMULATIVE MASTER COUNTS

After the vessel update, scan FINAL active Master REMARKS.

Use the ONE primary classification at the start of each remark.

Count:

- UNDERPAID.
- OVERPAID.
- ABNORMAL.
- REVIEW.
- PENDING USER REVIEW.

Do not count REVIEW inside PENDING USER REVIEW.

Each active classified row must count once under its opening primary classification.

Unclassified active rows must equal zero.


AG. RESPONSE FORMAT

[Vessel], [Month Year]

Active case(s)

[EMP CODE, Crew Name]

- Important SP figures.
- Important BN figures.
- Previous/Beginning Balance.
- Final Balance.
- Exact difference.

Explain simply.

Then:

✅ NO ACTION REQUIRED

when nothing is required from the user.

OR:

🚩 USER REVIEW REQUIRED

when the user must provide something.

Other handling:

Briefly explain cleared or specially handled cases.

Completion summary:

Current vessel update:
- Vessel.
- Month.
- Rows added.
- Rows modified.
- Rows removed.

Whole active Master:
- UNDERPAID.
- OVERPAID.
- ABNORMAL.
- REVIEW.
- PENDING USER REVIEW.
- Unclassified active rows.
- Validation failures.


AH. USER ACTION CHECK

Before responding ask:

“Do I genuinely need the user to tell me something?”

If NO:

✅ NO ACTION REQUIRED

This includes confirmed duplicate BN Vol Allotment cases where only future BN correction/reversal remains.

If YES:

🚩 USER REVIEW REQUIRED

State exactly what is required.


AI. QUALITY CONTROL

Before delivery:

1. Recheck matching by EMP CODE.
2. Recheck every relevant SP row.
3. Recheck every relevant BN row.
4. Recheck SAIL/STBY aggregation.
5. Recheck earnings.
6. Recheck deductions.
7. Recheck balances.
8. Recheck mappings.
9. Recheck Vol Allotment duplication.
10. Recheck classification.
11. Recheck row additions/deletions.
12. Recheck highlights.
13. Recheck REMARKS.
14. Recalculate cumulative classifications.
15. Confirm unclassified active rows = 0.
16. Confirm user-action status agrees with the actual information required.
17. Save.
18. Reopen.
19. Validate.
20. Return ONE final workbook.


AJ. CHAT LANGUAGE

Use simple English.

Technical detail may remain in Excel.

Be precise with amounts.

Prefer:

“BN contains the Vol Allotment twice, which created the negative BN balance. SP and the payslip show the crew was paid correctly.”

Avoid vague wording such as:

“The totals do not tally.”
