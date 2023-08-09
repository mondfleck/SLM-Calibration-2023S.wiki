Version 2.3

# Architecture

## Components (descending level)

<table>
<tr> <th> name (_.vi) </th> <th> icon </th> <th> description </th> </tr>
<tr> <td> generate_calibration_lookup_2.3 </td> </tr>
<tr> <td> DS_transmissions </td> </tr>
<tr> <td> DS_WLs </td> </tr>
<tr> <td> denoise </td> </tr>
<tr> <td> global_normalize </td> </tr>
<tr> <td> trunc_voltages </td> </tr>
<tr> <td> local_normalize </td> </tr>
<tr> <td> spectra_voltage_read_txt </td> </tr>
<tr> <td> phase_write_txt </td> </tr>
<tr> <td> post_processing </td> </tr>
<tr> <td> recover_phase </td> </tr>
<tr> <td> intensity_cursorHandler </td> </tr>
<tr> <td> intensity_scaleHandler </td> </tr>
<tr> <td> pixel_select_handler </td> </tr>
<tr> <td> local_normalize_single </td> </tr>
<tr> <td> boxcar_rolling_mean </td> </tr>
<tr> <td> splice_intelligent_normalized_2.0 </td> </tr>
<tr> <td> graph_cursor </td> </tr>
<tr> <td> Check File Path 2012 NIVerified </td> </tr>
<tr> <td> stitch_constant </td> </tr>
<tr> <td> stitch </td> </tr>
<tr> <td> find_nearest </td> </tr>
<tr> <td> constant_function </td> </tr>
<tr> <td> cosine_sigmoid </td> </tr>
<tr> <td> flat_top_hann_window </td> </tr>
<tr> <td> raised_cos_sigmoid </td> </tr>
<tr> <td> REFS </td> </tr>
</table>

## Dependencies

```mermaid
flowchart TD;
        A(generate_calibration) --calls--> B(DS_transmissions);
        A --> C(asdf);
```
## Implementation details

one blurb for each VI. requires, modifies, effects, etc. model after method documentation in libraries



one on globals 

# Troubleshooting




# Data model

<img width="450" alt="Screenshot 2023-08-09 at 10 07 49 AM" src="https://github.com/mondfleck/SLM-Calibration-2023S/assets/88857710/5a8d71ec-f8fc-4eae-b45a-2f5af844eec3">

