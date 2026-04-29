# What's in a filename?

[Note: This will be fleshed out more once we have more data]

A table providing an overview of Panta Rei targets and ALMA SGOUS/GOUS/MOUS IDs can be found here: https://github.com/panta-rei-alma/data-reduction/blob/main/tables/target_obs_ids.csv

This information is used for building the directory structure and file names of all Panta Rei products. 

As per the guidelines for ALMA Large Program data deliverables, all group-level products must be grouped together in a relevant group-level directory. You can find more information on LP deliverables [here](https://almascience.eso.org/documents-and-tools/alma-large-program-data-products).

On Globus ([see wiki guide](https://github.com/panta-rei-alma/data-reduction/wiki/Using-Globus-to-find-and-download-Panta-Rei-data)), all Panta Rei data can be found from the root directory. Group level products for combined 12m7m and 12m7mTP can be found in `/12m7mTP/cubes/group.uid___A001_GOUSID.lp_nperetto/`, where the `GOUSID` can be found in the above table.

Inside each group folder, the files have names like

`group.uid___A001_X3833_X64cf.lp_nperetto.AG300.1639m0.0889.12m7mTP.102.5-102.6GHz.cube.pbcor.fits`

where

* `X3833_X64cf` = GOUS ID
* `AG300.1639m0.0889` = source name
* `12m7mTP` = array combination
* `102.5-102.6GHz` = frequency range of the cube

At the time of last edit (April 29), there are 226 12m7mTP cubes in `/12m7mTP/cubes/`. Joint imaging is ongoing for the remainder of the data for which we currently have all 12m, 7m, and TP deliveries. 