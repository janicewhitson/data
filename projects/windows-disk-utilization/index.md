---
title: Windows Disk Utilization Report Automation
permalink: /projects/windows-disk-utilization/
---

*Automating the preparation of client-ready infrastructure reports using Excel and Power Query.*

<div class="portfolio-tags" aria-label="Tools used"><span>Excel</span><span>Power Query</span></div>

## Background

A team of Service Delivery Managers was responsible for reviewing monthly system exports and reporting on disk utilization within their clients' environments. Preparing these reports involved manually identifying the disks with the highest utilization and translating the relevant data into written summaries.

When I was approached to see whether I could simplify the process, I recognised an opportunity to automate more than just the analysis. If the data could be structured correctly, why not generate the written summaries as well?

## Solution Design

I had an idea of what I wanted the finished tool to look like, but getting the data into a format that would support it? That was the more challenging part.

Using Power Query to prepare the source data and Excel formulas to handle the reporting logic, I was able to automate both the identification of disks with the highest utilization and the generation of the corresponding written summaries.

For the team, the process was deliberately simple: update the data and specify the number of disks to report on. Excel would then generate the corresponding summaries, including the server name, disk identifier, utilization percentage and available capacity.

## Outcome

Within a few hours, I had developed a working solution that automated the preparation of the team's disk utilization summaries.

The tool required no subsequent revisions or ongoing support from me.

## Revisiting the Solution

Returning to this project in 2026 gave me an opportunity to explore a different approach to the same problem.

The original solution worked, but relied on several Excel helper columns and position-based lookups. I wanted to see how much of that logic could instead be handled within Power Query.

The revised approach moved the logic previously handled by helper columns on a hidden worksheet into Power Query, producing a structured dataset with one row per disk, ordered by utilization.

With the data already structured for reporting, only a single formula was needed to generate the written summaries.

The revised solution retained the functionality of the original while simplifying the underlying structure and reducing the number of dependencies within the workbook.

## Workbook Screenshots

Select an image to open it at full size.

### Raw Data

<a href="https://janicewhitson.github.io/voiceofdata/data/case-studies/WinDisk/WinDiskRaw.png" target="_blank" rel="noopener noreferrer" aria-label="Open Raw Data screenshot at full size"><img src="https://janicewhitson.github.io/voiceofdata/data/case-studies/WinDisk/WinDiskRaw.png" alt="Raw Data" loading="lazy" style="display:block; max-width:100%; height:auto;" /></a>

### Final Report

<a href="https://janicewhitson.github.io/voiceofdata/data/case-studies/WinDisk/WinDiskReport.png" target="_blank" rel="noopener noreferrer" aria-label="Open Final Report screenshot at full size"><img src="https://janicewhitson.github.io/voiceofdata/data/case-studies/WinDisk/WinDiskReport.png" alt="Final Report" loading="lazy" style="display:block; max-width:100%; height:auto;" /></a>

### Power Query Code

<a href="https://janicewhitson.github.io/voiceofdata/data/case-studies/WinDisk/WinDiskPQ.png" target="_blank" rel="noopener noreferrer" aria-label="Open Power Query Code screenshot at full size"><img src="https://janicewhitson.github.io/voiceofdata/data/case-studies/WinDisk/WinDiskPQ.png" alt="Power Query Code" loading="lazy" style="display:block; max-width:100%; height:auto;" /></a>

*Screenshots use sanitised client export data; client identity has been removed and server names retained.*

<a class="back-to-projects" href="{{ '/projects/' | relative_url }}">← Back to Projects</a>
