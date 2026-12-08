---
title: "CBM_dataPrep_RIA"
subtitle: "v.1.0.0"
date: "Last updated: 2026-12-08"
output:
  html_document:
    keep_md: yes
editor_options:
  chunk_output_type: console
  markdown: 
    wrap: sentence
---

# CBM_dataPrep_RIA

:::{.rmdimportant}
This documentation is a work in progress. Potential discrepancies and omissions may exist for the time being. If you find any, please contact us [here](https://github.com/PredictiveEcology/CBM_dataPrep_RIA/issues).
:::

### Authors

- Céline Boisvenue <celine.boisvenue@nrcan-rncan.gc.ca> [aut, cre]
- Susan Murray <murray.e.susan@gmail.com> [aut]

## Inputs

<table class="table" style="color: black; margin-left: auto; margin-right: auto;">
<caption>List of module input objects and their description.</caption>
 <thead>
  <tr>
   <th style="text-align:left;"> Name </th>
   <th style="text-align:left;"> Class </th>
   <th style="text-align:left;"> Description </th>
   <th style="text-align:left;"> Source </th>
  </tr>
 </thead>
<tbody>
  <tr>
   <td style="text-align:left;"> masterRaster </td>
   <td style="text-align:left;"> SpatRaster </td>
   <td style="text-align:left;"> Raster template defining the study area. Default is the RIA study area. </td>
   <td style="text-align:left;">
<a href="NA">  </a>
</td>
  </tr>
  <tr>
   <td style="text-align:left;"> ageLocator </td>
   <td style="text-align:left;"> sf or SpatRaster </td>
   <td style="text-align:left;"> Spatial data source of stand ages. Default is BC VRI data from 2015 or 2020. </td>
   <td style="text-align:left;">
<a href="https://pub.data.gov.bc.ca/datasets/02dba161-fdb7-48ae-a4bb-bd6ef017c36d/2015/VEG_COMP_LYR_L1_POLY_2015.gdb.zip"> link </a>
</td>
  </tr>
  <tr>
   <td style="text-align:left;"> ageLocator </td>
   <td style="text-align:left;"> sf or SpatRaster </td>
   <td style="text-align:left;"> Spatial data source of stand ages. Default is BC VRI data from 2015 or 2020. </td>
   <td style="text-align:left;">
<a href="https://drive.google.com/file/d/1LXSX8M46EnsTCM3wGhkiMgqWcqTubC12"> link </a>
</td>
  </tr>
  <tr>
   <td style="text-align:left;"> ageDataYear </td>
   <td style="text-align:left;"> numeric </td>
   <td style="text-align:left;"> Year that the ages in `ageLocator` represent. </td>
   <td style="text-align:left;">
<a href="NA">  </a>
</td>
  </tr>
  <tr>
   <td style="text-align:left;"> gcIndexLocator </td>
   <td style="text-align:left;"> sf or SpatRaster </td>
   <td style="text-align:left;"> Spatial data source of growth curve index locations. </td>
   <td style="text-align:left;">
<a href="https://drive.google.com/file/d/1LXSX8M46EnsTCM3wGhkiMgqWcqTubC12"> link </a>
</td>
  </tr>
  <tr>
   <td style="text-align:left;"> userGcMeta </td>
   <td style="text-align:left;"> data.table </td>
   <td style="text-align:left;"> Growth curve metadata. </td>
   <td style="text-align:left;">
<a href="https://drive.google.com/file/d/1tTzW32U-1Dv43UpYe0EdlocvcrAzXecF"> link </a>
</td>
  </tr>
  <tr>
   <td style="text-align:left;"> userGcM3 </td>
   <td style="text-align:left;"> data.table </td>
   <td style="text-align:left;"> Growth curve volumes by age. </td>
   <td style="text-align:left;">
<a href="https://drive.google.com/file/d/1BYHhuuhSGIILV1gmoo9sNjAfMaxs7qAj"> link </a>
</td>
  </tr>
  <tr>
   <td style="text-align:left;"> canfi_species </td>
   <td style="text-align:left;"> data.table </td>
   <td style="text-align:left;"> Table of CanFI species. Required to get species names for the default `userGcMeta` </td>
   <td style="text-align:left;">
<a href="https://drive.google.com/open?id=1l9b9V7czTZdiCIFX3dsvAsKpQxmN-Epo"> link </a>
</td>
  </tr>
</tbody>
</table>

### Parameters

<table class="table" style="color: black; margin-left: auto; margin-right: auto;">
<caption>List of module parameters and their description.</caption>
 <thead>
  <tr>
   <th style="text-align:left;"> Name </th>
   <th style="text-align:left;"> Class </th>
   <th style="text-align:left;"> Default </th>
   <th style="text-align:left;"> Range </th>
   <th style="text-align:left;"> Description </th>
  </tr>
 </thead>
<tbody>
  <tr>
   <td style="text-align:left;"> .useCache </td>
   <td style="text-align:left;"> logical </td>
   <td style="text-align:left;"> TRUE </td>
   <td style="text-align:left;">  </td>
   <td style="text-align:left;"> Cache module events </td>
  </tr>
</tbody>
</table>

## Outputs

<table class="table" style="color: black; margin-left: auto; margin-right: auto;">
<caption>List of module output objects and their description.</caption>
 <thead>
  <tr>
   <th style="text-align:left;"> Name </th>
   <th style="text-align:left;"> Class </th>
   <th style="text-align:left;"> Description </th>
  </tr>
 </thead>
<tbody>
  <tr>
   <td style="text-align:left;"> masterRaster </td>
   <td style="text-align:left;"> SpatRaster </td>
   <td style="text-align:left;"> Default `masterRaster` if not provided elsewhere by user. </td>
  </tr>
  <tr>
   <td style="text-align:left;"> adminLocator </td>
   <td style="text-align:left;"> character </td>
   <td style="text-align:left;"> Administrative boundary name set to 'British Columbia' </td>
  </tr>
  <tr>
   <td style="text-align:left;"> ageLocator </td>
   <td style="text-align:left;"> sf </td>
   <td style="text-align:left;"> Default `ageLocator` if not provided elsewhere by user. </td>
  </tr>
  <tr>
   <td style="text-align:left;"> ageDataYear </td>
   <td style="text-align:left;"> integer </td>
   <td style="text-align:left;"> Data year of default `ageLocator` if not provided elsewhere by user. </td>
  </tr>
  <tr>
   <td style="text-align:left;"> gcIndexLocator </td>
   <td style="text-align:left;"> SpatRaster </td>
   <td style="text-align:left;"> Default `gcIndexLocator` if not provided elsewhere by user. </td>
  </tr>
  <tr>
   <td style="text-align:left;"> userGcMeta </td>
   <td style="text-align:left;"> data.table </td>
   <td style="text-align:left;"> Default `userGcMeta` if not provided elsewhere by user. </td>
  </tr>
  <tr>
   <td style="text-align:left;"> userGcM3 </td>
   <td style="text-align:left;"> data.table </td>
   <td style="text-align:left;"> Default `userGcM3` if not provided elsewhere by user. </td>
  </tr>
</tbody>
</table>


## Links to other modules

- [CBM_defaults](https://github.com/PredictiveEcology/CBM_defaults)
- [CBM_dataPrep](https://github.com/PredictiveEcology/CBM_dataPrep)
- [CBM_dataPrep_SK](https://github.com/PredictiveEcology/CBM_dataPrep_SK)
- [CBM_vol2biomass](https://github.com/PredictiveEcology/CBM_vol2biomass)
- [CBM_core](https://github.com/PredictiveEcology/CBM_core)
