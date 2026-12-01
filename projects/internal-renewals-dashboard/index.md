---
title: Internal Renewals Dashboard
permalink: /projects/internal-renewals-dashboard/
---

*A different perspective on renewals data.*

<div class="portfolio-tags" aria-label="Tools used"><span>Excel</span><span>Power Query</span></div>

## Background

As a Client Operations Specialist (COS), one of my responsibilities was coordinating renewals for my assigned Account Executives (AEs). The general expectation was that clients would be notified of upcoming renewals approximately 90 days in advance, ideally with a quote.

The corporate renewals portal contained the information I needed but was essentially a lookup tool. Entering the employee IDs of my assigned AEs and a date range returned a list of renewals. I wanted something that would give me a clearer picture of what was coming up and how well I was keeping up with it.

I developed an Excel dashboard for my own use. After seeing the dashboard during a call, my Team Lead recognised its potential for the wider team, and I expanded it to include the other COS and their assigned AEs.

## Preparing the Data

The source data contained the renewal details but had no association between the AE and their supporting COS. To address this, I created a separate assignment table within the workbook and merged it with the source data using Power Query.

A single licensing agreement could have multiple associated orders, each appearing as a separate entry in the source data. Since the renewal opportunity was tied to the agreement rather than the individual orders, the data needed to be consolidated accordingly.

Additional transformations included duplicate removal, separating date and time values, and standardising employee names. Once these transformations were established, updating the report simply required replacing the exported data and refreshing the workbook.

## Building a Reporting Experience

When expanding the dashboard for the team, I organised the reporting into three levels of detail:

- **Team Summary:** A consolidated view of the team's upcoming renewals and their current status.
- **COS Dashboard:** A similar view specific to each COS and their assigned AEs.
- **AE Breakdown:** More detailed reporting by client, renewal period and status for each AE.

Using a combination of PivotTables, PivotCharts and formulas, I created a dashboard-style layout within Excel.

I also wanted to move away from the traditional spreadsheet experience. I hid the worksheet tabs and gridlines and created my own navigation using buttons and icons. Given the potential security restrictions associated with macro-enabled workbooks, I built the navigation entirely using hyperlinks rather than VBA.

I included an information page with instructions for using the dashboard, documentation of key data transformations and direct access to the assignment table for maintenance.

## Outcome

The dashboard was adopted by the Client Operations team, providing a consolidated view of upcoming renewals that wasn't available through the corporate portal.

Further development ended when responsibility for renewals transitioned to an offshore team.

## Portfolio Rebuild

The workbook was reconstructed for this portfolio using historical data, with selected names replaced. The original reporting structure, calculation logic and navigation design have been retained.

## Dashboard Screenshots

Select an image to open it at full size.

### Team Summary

<a href="https://janicewhitson.github.io/voiceofdata/data/case-studies/renewals-reporting/IntRenewalTeamDash.png" target="_blank" rel="noopener noreferrer" aria-label="Open Team Summary screenshot at full size"><img src="https://janicewhitson.github.io/voiceofdata/data/case-studies/renewals-reporting/IntRenewalTeamDash.png" alt="Team Summary" loading="lazy" style="display:block; max-width:100%; height:auto;" /></a>

### Individual COS Dashboard

<a href="https://janicewhitson.github.io/voiceofdata/data/case-studies/renewals-reporting/IntRenewalMyDash.png" target="_blank" rel="noopener noreferrer" aria-label="Open Individual COS Dashboard screenshot at full size"><img src="https://janicewhitson.github.io/voiceofdata/data/case-studies/renewals-reporting/IntRenewalMyDash.png" alt="Individual COS Dashboard" loading="lazy" style="display:block; max-width:100%; height:auto;" /></a>

### AE Breakdown

<a href="https://janicewhitson.github.io/voiceofdata/data/case-studies/renewals-reporting/IntRenewalRepSum.png" target="_blank" rel="noopener noreferrer" aria-label="Open AE Breakdown screenshot at full size"><img src="https://janicewhitson.github.io/voiceofdata/data/case-studies/renewals-reporting/IntRenewalRepSum.png" alt="AE Breakdown" loading="lazy" style="display:block; max-width:100%; height:auto;" /></a>

<a class="back-to-projects" href="{{ '/projects/' | relative_url }}">← Back to Projects</a>
