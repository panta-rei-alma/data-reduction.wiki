# Contents
[Getting started](https://github.com/panta-rei-alma/data-reduction/wiki/Weblog-QA-guide#getting-started)

[Weblog review](https://github.com/panta-rei-alma/data-reduction/wiki/Weblog-QA-guide#weblog-review)

[Manual image inspection](https://github.com/panta-rei-alma/data-reduction/wiki/Weblog-QA-guide#manual-image-inspection)

[Updating the GitHub issues](https://github.com/panta-rei-alma/data-reduction/wiki/Weblog-QA-guide#updating-the-github-issues)

# Getting started
* Every Panta Rei Scheduling Block (SB) has its own dedicated issue. The board of issues can be found here: [https://github.com/orgs/panta-rei-alma/projects/1](https://github.com/orgs/panta-rei-alma/projects/1)
* SBs that are in the **Delivered** column are ready for QA.
* If you are contributing to the data QA, please assign yourself to issues as and when you have availability to review them. To do this, click on the issue and you should see a section for `Assignees` in the upper right. You can assign yourself here.
     * If you do not see this option, visit this link and request to join the team: [https://github.com/orgs/panta-rei-alma/teams/twg-contributors](https://github.com/orgs/panta-rei-alma/teams/twg-contributors). Once approved, you should now be able to assign yourself (or others).
* Each issue contains a summary of information in the issue body, including a link to the weblog -- this is what we will use for our QA.

> **What even is a weblog?** The weblog is the HTML report that the ALMA pipeline produces for each SB during calibration and imaging. It documents every pipeline stage, the QA scores that were assigned, and the diagnostic plots/images that were generated. The link in each issue body opens that report in your browser.

# Weblog review
Our datasets are automatically processed and imaged by the ALMA pipeline, which produces a detailed weblog that can be reviewed to check what the pipeline did, and to look for any potential issues that may or may not have been flagged by the pipeline. We expect that the pipeline calibration will be good, but it's worth checking just to be sure. In general, we expect more potential issues with the imaging stages of the pipeline, particularly areas like continuum selection and total power baseline subtraction.

Below is a brief guide on how to perform the weblog QA.

Please refer to [these slides](https://www.alma.ac.uk/nas/alma/Web/Meetings/2025/UKHybridWorkshop/WebLog_Review.pdf) for a more detailed overview of the weblog (credit: George Bendo, UK ARC Node workshop).

### Task warnings
The easiest place to begin the weblog review is in the "By Task" tab at the top of the page. This will show you a list of the tasks executed by the pipeline, along with a QA score and any relevant warnings for each task. See the example below:

<img width="1623" height="864" alt="Screenshot 2022-02-03 at 17 22 04" src="https://github.com/user-attachments/assets/ef2f78db-2cf1-4ee3-9b6a-543b575b8c15" />

While it is encouraged to review all pipeline stages, the main things to look out for here are warnings and low QA scores. The above example is not from Panta Rei, but shown as a reference. In this example, there are two amber warnings and one red. Amber warnings aren't always serious, but you should look into the task output to check.

**QA score colours** (set per stage by the pipeline):

| Colour | Score range | Meaning |
| ------ | ----------- | ------- |
| Green  | 0.90 – 1.00  | Optimal |
| Blue   | 0.66 – 0.90  | Standard |
| Amber  | 0.33 – 0.66  | Below standard: inspect, but may be acceptable |
| Red    | < 0.33       | Severe: must be reviewed and likely actioned |

The red warning in the above is a severe one: `QA tclean stopped to prevent divergence`. This is telling us that the cleaning started to diverge during the imaging process, and it will therefore need to be re-imaged.

In general, we don't expect too many issues for Panta Rei. The ALMA pipeline is quite stable now, and the Panta Rei fields are not too complex.

### Pipeline images
There are many figures and plots in the weblog, and it's good practice to at least skim through most of them. For our purposes, the most important ones to review are:
* The calibrator images, which should look well cleaned with a shape similar to that of the synthesised beam [`hif_makeimages (cals)`]
* The find-continuum results. Continuum-only channel selection is shown in the "Average spectrum" plots. Look out for any line emission that may be contaminating these selected channels. [`hif_findcont`]
* The full continuum image. Click "View other QA images" for more images. The continuum should look well cleaned, with no signs of divergence. Check that the residual and clean mask look acceptable. [`hif_makeimages (cont)`]
* The image cubes for each spectral window (SPW). For each SPW, click "View other QA images" for more images. [`hif_makeimages (cube)`]
     * The image should look well cleaned, with no signs of divergence.
     * The residual should not have much significant structure/signal.
     * The line-free moment 0 & 8 images should look fairly uniform and free of structure/signal. If the moments do have signal, this is probably a sign that the continuum channel selection contains line emission and should be revised. This will typically be accompanied by the warning: `! QA MOM8 FC image for field X spw Y with a peak SNR of Z indicates that there may be residual line emission in the findcont channels.`
     * Check the "Spectra" plots for each SPW. Look out for spurious signals, and whether any emission extends beyond the edge of the SPW. The baseline should be flat ~ 0.
* **Total power baseline subtraction** [`hsd_baseline`]. Inspect the per-SPW baseline-fit plots and the post-subtraction spectra:
     * The fitted baseline should track only the off-line continuum and should not include any clear line emission.
     * Post-subtraction spectra should be flat ~ 0 in line-free regions. 
         * It is not uncommon to see warnings about poor baseline flatness for TP data. This is a real issue that presents as sinusoidal ripple-like features in the TP spectra. **If you see this, please flag with the `TP baselines` label**.

# Manual image inspection
While the weblog images are informative, it can also be useful to download the full images to inspect them in your viewer of choice. This is particularly useful for the SPW cubes, as the weblog only displays integrated and averaged maps.

**You do not need to download the cubes for every SB.** Skip this step unless one of the following applies:
* there is any red warning or non-zero `tclean` stop code,
* the findcont selection looks suspect (line emission visible in the selected continuum channels),
* the cube thumbnails or MOM0/MOM8 maps in the weblog look off,
* you want to characterise the affected channel range of a divergent clean.

If cleaning started to diverge for a SPW, you should step through the cube and make a note of the affected channel(s).

At present, the only products available for download via Globus are the array-combined products (e.g. `12m7mTP`, i.e. the 12 m + 7 m + Total Power feathered cube), not the standalone array data that corresponds to each weblog. We will provide these products at a later date. In the meantime, array-combined products may still be used as a useful diagnostic for the weblog review.

Information on how to use Globus to find and transfer data can be found through the Wiki homepage: [https://github.com/panta-rei-alma/data-reduction/wiki](https://github.com/panta-rei-alma/data-reduction/wiki)

# Updating the GitHub issues
Each SB has its own issue on the [project board](https://github.com/orgs/panta-rei-alma/projects/1).

## Workflow at a glance
1. **Pick an un-assigned SB** from the **Delivered** column and assign yourself
2. **Move it to `Weblog QA`** so the rest of the team can see it's under active review
3. **Tick the checklist** at the top of the issue as you work through it
4. **Leave a review comment** (template below). Include screenshots of anything noteworthy
5. **Apply labels** for any problems you spotted (see below)
6. **Move the issue to the column matching your verdict** (see below)

## Columns
| Column | When to move here |
| ------ | ----------------- |
| `In Progress` | The SB is still with ALMA; not delivered yet. |
| `Delivered` | Pipeline products are available and have been staged; ready to be picked up for QA. |
| `Weblog QA` | Issue has been assigned and is actively under review. **Move to this column when you start!** |
| `Done` | Review complete, no problems found. |
| `Needs Discussion` | Review complete but you want a second opinion or the issue isn't clear-cut. Also apply the `Discuss` label. |
| `Needs re-calibration` | A calibration problem was found that (may) require the data to be re-calibrated. Also apply the `calibration issue` label. |
| `Needs re-imaging` | An imaging problem was found that (may) require re-imaging (divergence, bad findcont, etc.). Also apply the `imaging issue` label. |

## Labels
Labels describe *what kind* of problem was found; columns describe *what action* is needed. **You should typically set both.** Preset labels:
* `calibration issue` — anything wrong at the calibration stage
* `imaging issue` — divergence, bad mask, residual structure, etc
* `findcont issue` — continuum channel selection contains line emission
* `TP baselines` — total power baseline subtraction problems
* `Discuss` — flag for team discussion (use alongside the `Needs Discussion` column)

Apply as many labels as apply. If a single SB has both a calibration and an imaging problem, label both — the column should reflect whichever action is more urgent.

## Review comment template
Please use the following template to summarise your review as a comment in the Issue. This will help to keep reviews consistent and make it easy to compare across SBs. Note that you don't need to summarise everything, just anything noteworthy. Some section may also be marked as N/A, e.g. if you're reviewing a 12m SB, just mark 'TP baselines' as N/A.

```markdown
### Calibration
OK / Issues (describe):

### Findcont
OK / Issues (which SPW, which channels):

### Continuum image
OK / Issues:

### Line cubes
OK / Issues:

### TP baselines
OK / Issues:

### Manual inspection performed?
No / Yes — (which cubes, what you found)

### Verdict
- [ ] Done
- [ ] Needs Discussion
- [ ] Needs re-calibration
- [ ] Needs re-imaging

### Additional notes / screenshots
```

## Reviewer etiquette
* **One reviewer per SB is sufficient** for the `Done` verdict. Anything you move to `Needs Discussion` will get a second pair of eyes during async discussion or TWG meetings. If you are at all uncertain, please move to `Needs Discussion`, not `Done`.
* If you have time, please look at SBs in `Needs Discussion` and leave a follow-up comment. These are explicitly waiting for additional eyes before they can move on. We can also discuss these in our TWG meetings.
* **If you can't get to an SB within ~2 weeks of self-assigning, please unassign it** so it doesn't become stuck. Someone else can pick it up.
* **Re-reviews after re-calibration/re-imaging** can be done by the original reviewer or someone else, whoever is available.