# Leave Requests

Prepared by: Toka Khaled
Date: 26 December 2026

A UiPath REFramework robot for Delta Trading HR. It decides each leave request, saves every result as soon as it is known and sends one summary email at the end of the run.

## Rules

- Days missing or 0: **Needs fixing** (business exception, not retried)
- Days more than Balance: **Rejected: not enough balance**
- Otherwise: **Approved**, NewBalance = Balance − Days
- An unplanned error is retried once. Two failed requests in a row stop the run as failed.

## Files

- Input: `Data\Input\LeaveRequests.xlsx`, sheet `Requests`
- Output: `Data\Output\LeaveResults.xlsx`
- Settings: `Data\Config.json`

## Workflows

- `Workflows\PrepareLeaveData.xaml`: creates a fresh results workbook and reads the requests once
- `Workflows\DecideLeaveRequest.xaml`: decides one request
- `Workflows\RecordLeaveResult.xaml`: saves one result
- `Workflows\SendSummaryEmail.xaml`: counts the results and emails the workbook

## Setup

Create an Orchestrator credential asset named `LeaveRequests_EmailCredential` with the sender's email address and app password. Close the results workbook before running `Main.xaml`.