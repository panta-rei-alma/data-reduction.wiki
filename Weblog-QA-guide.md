# Contents
[Getting started](https://github.com/panta-rei-alma/data-reduction/wiki/Weblog-QA-guide#getting-started)

[Weblog review](https://github.com/panta-rei-alma/data-reduction/wiki/Weblog-QA-guide#weblog-review)

[Manual image inspection](https://github.com/panta-rei-alma/data-reduction/wiki/Weblog-QA-guide#manual-image-inspection)

[Updating the GitHub issues](https://github.com/panta-rei-alma/data-reduction/wiki/Weblog-QA-guide#updating-the-github-issues)

# Getting started
* Every Panta Rei Scheduling Block (SB) has it's own dedicated issue. The board of issues can be found here: [https://github.com/orgs/panta-rei-alma/projects/1](https://github.com/orgs/panta-rei-alma/projects/1) 
* SBs that are in the **Delivered** column are ready for QA.
* If you are contributing to the data QA, please assign yourself to issues as and when you have availability to review them. To do this, click on the issue and you should see a section for `Assignees` in the upper right. You can assign yourself here.
     * If you do not see this option, visit this link and request to join the team: [https://github.com/orgs/panta-rei-alma/teams/twg-contributors](https://github.com/orgs/panta-rei-alma/teams/twg-contributors1). Once approved, you should now be able to assign yourself (or others).
* Each issue contains a summary of information in the issue body, including a link to the weblog -- this is what we will use for our QA.

# Weblog review
Our datasets are automatically processed and imaged by the ALMA pipeline, which produces a detailed weblog that can be reviewed to check what the pipeline did, and to look for any potential issues that may or may not have been flagged by the pipeline. We expect that the pipeline calibration will be good, but it's worth checking just to be sure. In general, we expect more potential issues with the imaging stages of the pipeline, particular areas like continuum selection and total power baseline subtraction.

Below is a brief guide on how to perform the weblog QA.

Please refer to [these slides](https://www.alma.ac.uk/nas/alma/Web/Meetings/2025/UKHybridWorkshop/WebLog_Review.pdf) to see a more detailed overview of the weblog (credit: George Bendo, UK ARC Node workshop).

### Task warnings
The easiest place to begin the weblog review is in the "By Task" tab at the top of the page. This will show you a list of the tasks executed by the pipeline, along with a QA score and any relevant warnings for each task. See the example below:

![](https://github.com/d-l-walker/ACES_personal/blob/main/wiki_images/Screenshot%202022-02-03%20at%2017.22.04.png)

While it is encouraged to review all pipeline stages, the main things to look out for here are warnings and low QA scores. The above example is not from Panta Rei, but shown as a reference. In this example, there are two amber warnings and one red. Amber warnings aren't always serious, but you should look into the task output to check.

The red warning in the above is a severe one: `QA tclean stopped to prevent divergence (stop code 5). This is telling us that the cleaning started to diverge during the imaging process for the data cube for spectral window 24, and it will therefore need to be re-imaged.

In general, we don't expect too many issues for Panta Rei. The ALMA pipeline is quite stable now, and the Panta Rei fields are not too complex.

### Pipeline images
There are many figures and plots in the weblog, and it's good practice to at least skim through most of them. For our purposes, the most important ones to review are:
* The calibrator images, which should look well cleaned with a shape similar to that of the synthesised beam [`hif_makeimages (cals)`]
* The find-continuum results. Continuum-only channel selection is shown in the "Average spectrum" plots. Look out for any line emission that may be contaminating these selected channels. [`hif_findcont`]
* The full continuum image. Click "View other QA images" for more images. The continuum should look well cleaned, with no signs of divergence. Check that the residual and clean mask look acceptable. 
* The image cubes for each spectral window (SPW). For each SPW, click "View other QA images" for more images. [`hif_makeimages (cube)`]
     * The image should look well cleaned, with no signs of divergence. 
     * The residual should not have much significant structure/signal. 
     * The line-free moment 0 & 8 images should look fairly uniform and free of structure/signal. If the moments do have signal, this is probably a sign that the continuum channel selection contains line emission and should be revised. This will typically be accompanied by the warning: `! QA MOM8 FC image for field X spw Y with a peak SNR of Z indicates that there may be residual line emission in the findcont channels.` 
     * Check the "Spectra" plots for each SPW. Look out for spurious signals, and whether any emission extends beyond the edge of the SPW. The baseline should be flat ~ 0. 

# Manual image inspection
While the weblog images are informative, it can also be useful to download the full images to inspect them in your viewer of choice. This is particularly useful for the SPW cubes, as the weblog only displays integrated and averaged maps. 

This step is crucial if there are any warnings or apparent issues with the images. For example, if cleaning started to diverge for a SPW, you should step through the cube and make a note of the affected channel(s). 

At present, the only products available for download via Globus are the array-combined products (e.g. `12m7mTP`), not the standalone array data that corresponds to each weblog. We will provide these products at a later date. In the meantime, array combined products may still be used as a useful diagnostic for the weblog review.

Information on how to use Globus to find and transfer data can be found through the Wiki homepage: [https://github.com/panta-rei-alma/data-reduction/wiki](https://github.com/panta-rei-alma/data-reduction/wiki)

# Updating the GitHub issues
Each SB has its own issue here: https://github.com/orgs/panta-rei-alma/projects/1

Please make sure to update the relevant issue with your summary of the weblog/image review. There is a checklist at the top of each issue, so please check any tasks that have been completed.

You should add comments to the issue, making note of any warnings and issues that you have spotted, and include any images/screenshots that may be relevant. If you think that some of the data needs to be re-calibrated or re-imaged, please make a note of this.

We have some preset labels to assign to issues, including `calibration issue`, `imaging issue`, `findcont issue`, and `TP baselines`. If you find such issues, please document them in the comment section, and apply the relevant label(s) to the issue. This helps us to filter by specific problems. 

If you have any concerns or doubts that you think warrant follow-up discussion, please use the `Discuss` label, and move the issue to the `Needs Discussion` column of the project board. This will help us to find issues that need to be discussed amongst the team, which we can do async or during our TWG meetings.