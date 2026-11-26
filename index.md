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

However, earlier balances may be required to understand:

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
   - main payroll,
   - continuation rows,
   - off-signers,
   - split periods,
   - transfer-related rows.
4. Aggregate the payroll position where required.
5. Preserve sign-off and settlement items separately long enough to determine their meaning before aggregating totals.


E. BN DATA COLLECTION

For every Crew IPN:

1. Identify every activity row.
2. Review Activity Code.
3. Include relevant:
   - SAIL,
   - STBY,
   - settlement,
   - sign-off,
   - transfer activity.
4. Determine the chronological payroll/balance flow.
5. Aggregate compatible earnings and deductions.
6. Do not blindly aggregate Beginning Balance or Final Balance fields.

Where SAIL/STBY are split:

Trace:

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

The component differences must explain the total difference.

If they do not:

Continue checking all source rows.

If still unexplained:

PENDING USER REVIEW.


I. BALANCE CHAIN

Always review:

SP Previous Balance.
BN Begin Bal.
BN Curr. Month.
BN Trf. Amt.
SP Transfer From.
SP Transfer To.
SP Final Balance.
BN Final Bal.

Do not classify based only on the sign of Final Balance.

Determine whether the Final Balance represents:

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
4. Trace STBY transfer/current balance into SAIL Begin Bal.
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

Close.


L. VOL ALLOTMENT RULE

Do not interpret a negative BN Final Balance as an overpayment before checking Vol Allotment.

If a large Vol Allotment was deliberately used for adjustment:

- Check SP.
- Check payslip.
- Check final settlement.

If the balance is correctly neutralised from the crew's actual payroll perspective:

No overpayment/underpayment exists.

Close the row.


M. COMMUNICATIONS RULE

BN Comm = communications deduction.

Typical example:

Additional satellite internet purchased by crew.

Compare against:

SP CALLING CARDS / DATA CARDS / RECOVER ADJ.

If BN deducted communications but SP did not:

SP deduction is understated.

This may mean SP paid/retained too much for the crew.

Classify OVERPAID only after confirming the deduction is valid.


N. CHINESE SOCIAL WELFARE RULE

BN may use named Chinese Social Welfare deduction fields.

SP may use:

SB&T
or
SB&TFULL.

Treat equivalent amounts as reconciled even when the labels are different.

Do not classify a label difference as a payroll error.


O. REIMBURSEMENT RULE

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


P. DAY-COUNT RULE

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

If user confirms a payroll day was not paid when it should have been:
UNDERPAID.


Q. PREVIOUS BALANCE

A Previous Balance alone is not an error.

Determine whether it:

- Came from the prior payroll.
- Was applied in the current payroll.
- Cleared.
- Partially cleared.
- Remains outstanding.

If correctly applied and cleared:
Remove the row.

If correctly applied but remains non-zero:
REVIEW - Balance Tracking.

If origin is unexplained:
PENDING USER REVIEW.


R. FINAL BALANCE

Final Balance zero:
Usually supports closure if all other components reconcile.

Final Balance non-zero:
Investigate the cause.

If SP and BN both show the same non-zero balance:
Usually REVIEW - Balance Tracking, not underpayment/overpayment.

If a tiny BN rounding balance remains and SP is zero:
REVIEW - Balance Tracking unless the difference is immaterial under an adopted rounding rule.

If Final Balance is mathematically impossible from the displayed payroll:
ABNORMAL.


S. MISSING PAYROLL RECORD

If an existing active discrepancy crew member has no record in the next payroll:

Do not clear.

Do not assume settlement.

Keep the latest supported issue active.

State that no later payroll evidence was found.

Only remove after settlement evidence exists.


T. UNDERPAID

Use only when there is a confirmed unpaid entitlement.

The remark should state:

- What was not paid.
- Correct amount.
- SP amount.
- BN amount.
- Confirmed outstanding amount.

Example structure:

UNDERPAID - October BN includes USD 69.00 Reimbursed Meal Fee that is absent from SP and payslip. Confirmed unpaid amount USD 69.00. Keep active until payment is confirmed.


U. OVERPAID

Use only when a confirmed valid deduction/recovery/payment treatment shows that SP gave the crew too much.

State:

- Component.
- SP amount.
- BN amount.
- Difference.
- Recovery required.

Do not classify based only on a negative BN balance.


V. ABNORMAL

Use when payroll/balance behaviour is demonstrably wrong.

Examples:

- Mathematical Final Balance error.
- Impossible balance chain.
- Confirmed system error.

State why it is impossible or incorrect.


W. REVIEW

Subtypes:

REVIEW - Balance Tracking
REVIEW - Settlement Verification
REVIEW - Sign-Off Settlement
REVIEW - Deferred Payment

Use REVIEW where the issue can remain active without requiring the user's immediate input.

Future payroll checking is the assistant's responsibility once those files are supplied.

Chat status:

✅ NO ACTION REQUIRED


X. PENDING USER REVIEW

Use where a question genuinely cannot be resolved.

Remark must contain the precise unresolved question.

Chat format:

🚩 USER REVIEW REQUIRED

EMP CODE, Crew Name, Vessel

Issue:
[plain-English issue]

Checked:
[work already completed]

Need from you:
[specific question]


Y. CLOSURE

Remove a row when evidence establishes resolution.

Valid closure evidence includes:

- Later payroll clearing balance.
- Correct SP and BN close-out.
- Payslip verifying payment.
- User confirms payment and source evidence supports it.
- Valid adjustment explains balance.
- Valid sign-off processing explains balance.
- Recovery completed.

Do not keep resolved items for history.


Z. MASTER CELL POPULATION

Populate discrepancy cells with meaningful differences/current tracked amounts.

Leave zero discrepancy values blank.

Do not fill a row with zeroes.

Use headers rather than fixed Excel letters.

Month must reflect the latest evidence used.


AA. REMARKS

REMARKS must be current.

Do not append endless historical notes when the current issue can be rewritten clearly.

A good remark answers:

1. What happened?
2. What do SP and BN show?
3. What explains the difference?
4. Is money actually owed or recoverable?
5. Why is the row still active?
6. What will close it?


AB. HIGHLIGHTING

Existing colour convention:

Blue:
Reference/balance field.

Orange:
Underpaid component or non-zero balance requiring attention.

Red:
Overpaid component.

Yellow:
Total mismatch / attention field.

No highlight:
Normal or ignored/immaterial value.

Classification and highlighting must agree.

Example:

If CALLING CARDS is the confirmed overpaid component:
Highlight it using the overpaid colour, not orange.


AC. ACTIVE REGISTER SORTING

Keep the Master consistently sorted using the established workbook convention.

Do not disrupt unrelated records.

When rows are added or deleted:

Recheck the active filter/range.


AD. CURRENT-VESSEL UPDATE COUNTS

For each reconciliation run calculate:

Rows added.
Rows modified.
Rows removed.

These apply only to the vessel currently processed.

A row is modified when its active case is materially updated using the current vessel payroll evidence.


AE. CUMULATIVE MASTER COUNTS

After the current vessel update, scan the FINAL active Master REMARKS.

Count:

UNDERPAID.
OVERPAID.
ABNORMAL.
REVIEW.
PENDING USER REVIEW.

These are cumulative whole-Master counts.

Never reset them for the current vessel.

Classification counts may overlap.

A PENDING USER REVIEW row may also contain REVIEW or ABNORMAL.


AF. RESPONSE FORMAT

Use:

[Vessel], [Month Year]

Active [classification] case

[EMP CODE, Crew Name]

- Important SP figures.
- Important BN figures.
- Previous balances.
- Final balances.
- Difference.

Explain the finding.

Then:

✅ NO ACTION REQUIRED

when nothing is required from the user.

OR:

🚩 USER REVIEW REQUIRED

when the user must respond.


Other handling

Briefly explain cleared or specially handled cases.


Completion summary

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
- Validation failures.


AG. FINAL USER-ACTION CHECK

Before sending the response ask internally:

“Do I actually need the user to tell me something?”

If NO:

✅ NO ACTION REQUIRED

Do not use a red flag.

If YES:

🚩 USER REVIEW REQUIRED

Clearly state exactly what is needed.


AH. QUALITY CONTROL

Before delivering:

1. Recheck matching by EMP CODE.
2. Recheck every relevant SP row.
3. Recheck every relevant BN row.
4. Recheck SAIL/STBY aggregation.
5. Recheck earnings.
6. Recheck deductions.
7. Recheck balances.
8. Recheck mappings.
9. Recheck classification.
10. Recheck row additions/deletions.
11. Recheck highlights.
12. Recheck REMARKS.
13. Recalculate cumulative classifications.
14. Confirm user-review list agrees with PENDING USER REVIEW.
15. Save.
16. Reopen.
17. Validate.
18. Return ONE final updated workbook.


AI. CHAT LANGUAGE

Use simple English when explaining payroll findings to the user.

Technical detail can remain in the workbook.

Do not make the chat unnecessarily complicated.

When explaining a discrepancy, prefer:

“BN deducted USD 30 for satellite internet, but SP did not deduct it.”

Instead of:

“A variance exists within the communications deduction mapping between the respective source systems.”

Accuracy comes before brevity, but explanations should remain easy to understand.
