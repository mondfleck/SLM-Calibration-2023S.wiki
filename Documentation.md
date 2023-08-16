Version 2.3

# Architecture

## Components (descending level)

<table>
<tr> <th> name (_.vi) </th> <th> icon </th> <th> description </th> </tr>
<tr> <td> generate_calibration_lookup_2.3 </td> <td> ----- </td> <td> Main program. Built-in user interface. Not configured for calling. </td> </tr>
<tr> <td> DS_transmissions </td> <td> <img src="/assets/88857710/94a46def-736e-40e8-912b-6b44319a7059"> </td> <td> Downsample transmissions (2d array) to specified wavelength values. </td>
</tr>
<tr> <td> DS_WLs </td> <td> <img src="/assets/88857710/f8a157fb-6e0f-4f42-8e9a-cebb1d3f1276"> </td> </tr>
<tr> <td> denoise </td> <td> <img src="/assets/88857710/af6861da-8723-46e8-8a3c-30f5febb747d"> </td> </tr>
<tr> <td> global_normalize </td> <td> <img src="/assets/88857710/22c7979a-5588-498c-9cb1-0622649a1e16"> </td> </tr>

<tr> <td> trunc_voltages </td> <td> <img src="/assets/88857710/52d48c21-af5b-4208-934b-329b2aa9f8b6"> </td> </tr>

<tr> <td> local_normalize </td> <td> <img src="/assets/88857710/81c6288a-259b-4eb8-b631-b08e1cb89363"> </td> </tr>

<tr> <td> spectra_voltage_read_txt </td> <td> <img src="/assets/88857710/95c8177a-4459-4d64-b9ee-892a6f10bf7a"> </td> </tr>

<tr> <td> phase_write_txt </td> <td> <img src="/assets/88857710/05c58a7c-9a79-464a-8335-9d67aa8eeddf"> </td> </tr>

<tr> <td> post_processing </td> <td> <img src="/assets/88857710/87f91133-eeea-4969-8a85-7732d5dc8e3b"> </td> </tr>

<tr> <td> recover_phase </td> <td> <img src="/assets/88857710/65eb8b27-9961-4442-aff2-591640a21693"> </td> </tr>

<tr> <td> intensity_cursorHandler </td> <td> <img src="/assets/88857710/fcba5687-cdd5-4bad-afb6-5afcf0eb7769"> </td> </tr>

<tr> <td> intensity_scaleHandler </td> <td> <img src="/assets/88857710/aa623e32-d363-4a2b-a2ed-dd54d7ae8c5b"> </td> </tr>

<tr> <td> pixel_select_handler </td> <td> <img src="/assets/88857710/eae884d0-c33f-4d95-9389-6e6215eb98f0"> </td> </tr>

<tr> <td> local_normalize_single </td> <td> <img src="/assets/88857710/"> </td> </tr>
![local norm sniglwe](https://github.com/mondfleck/SLM-Calibration-2023S/assets/88857710/badb6019-aee5-4d66-b845-6d32d7fa423c)

<tr> <td> boxcar_rolling_mean </td> <td> <img src="/assets/88857710/"> </td> </tr>
![roll mean](https://github.com/mondfleck/SLM-Calibration-2023S/assets/88857710/db5d6493-0078-4eff-801c-e0b69d1bb3c5)

<tr> <td> splice_intelligent_normalized_2.0 </td> <td> <img src="/assets/88857710/"> </td> </tr>
![smart spllice](https://github.com/mondfleck/SLM-Calibration-2023S/assets/88857710/d2879416-de92-41e1-b863-193502535833)

<tr> <td> graph_cursor </td> <td> <img src="/assets/88857710/"> </td> </tr>
![graph cursor](https://github.com/mondfleck/SLM-Calibration-2023S/assets/88857710/bf0692b4-4d12-4993-b83d-feb434872740)

<tr> <td> Check File Path 2012 NIVerified </td> <td> <img src="/assets/88857710/f0ef835b-409c-4f6c-b19f-e8e2d0e8d84f"> </td> </tr>

<tr> <td> stitch_constant </td> <td> <img src="/assets/88857710/1ff2a181-238b-45d9-ab5e-065f012f5cf8"> </td> </tr>

<tr> <td> stitch </td> <td> <img src="/assets/88857710/e756a5d5-cd54-4f66-80a3-995f159d2197"> </td> </tr>

<tr> <td> find_nearest </td> <td> <img src="/assets/88857710/107a4471-d5dc-4a11-b72e-2fe7efdbb15c"> </td> </tr>

<tr> <td> constant_function </td> <td> <img src="/assets/88857710/f8bffeb8-b159-49ac-86bb-01c5a3f6139f"> </td> </tr>

<tr> <td> cosine_sigmoid </td> <td> <img src="/assets/88857710/88857710/5f49af85-24e6-4315-99f6-2f7cd9bea312"> </td> </tr>

<tr> <td> flat_top_hann_window </td> <td> <img src="/assets/88857710/5015081d-b510-4ca8-9e10-d6187be38ac6"> </td> </tr>

<tr> <td> raised_cos_sigmoid </td> <td> <img src="/assets/88857710/f61bbf75-a5fd-4a16-97a7-3d5899eefb18"> </td> <td> Computes raised cosine sigmoid at <code>x</code> </td> </tr>

<tr> <td> REFS </td> <td> <img src="/assets/88857710/724e46aa-4f54-4937-8720-c9d82febdb94"> </td> </tr>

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

