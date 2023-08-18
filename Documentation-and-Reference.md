Version 2.3

# Architecture

## Components (descending level)

<table>
<tr> <th> id </th> <th> name (_.vi) </th> <th> icon </th> <th> description </th> </tr>

<tr> <td> 0 </td> <td> generate_calibration_lookup_2.3 </td> <td align="center"> -- </td> <td> Main program. Built-in user interface. </td> </tr>

<tr> <td> 1 </td> <td> DS_transmissions </td> <td> <img width="100px" src="/assets/88857710/94a46def-736e-40e8-912b-6b44319a7059"> </td> <td> Downsamples transmissions (2d array) to specified wavelength values using linear interpolation. </td>
</tr>

<tr> <td> 2 </td> <td> DS_WLs </td> <td> <img src="/assets/88857710/f8a157fb-6e0f-4f42-8e9a-cebb1d3f1276"> </td> <td> Computes/downsamples wavelengths to those corresponding to pixels. </td> </tr>

<tr> <td> 3 </td> <td> denoise </td> <td> <img src="/assets/88857710/af6861da-8723-46e8-8a3c-30f5febb747d"> </td> <td> Low-pass or moving average on transmission-voltage traces. </td> </tr>

<tr> <td> 4 </td> <td> global_normalize </td> <td> <img src="/assets/88857710/22c7979a-5588-498c-9cb1-0622649a1e16"> </td> <td> globally normalizes transmission-voltage traces. </td> </tr>

<tr> <td> 5 </td> <td> trunc_voltages </td> <td> <img src="/assets/88857710/52d48c21-af5b-4208-934b-329b2aa9f8b6"> </td> <td> Removes transmission and voltage values beyond specified voltage range. </td> </tr>

<tr> <td> 6 </td> <td> local_normalize </td> <td> <img src="/assets/88857710/81c6288a-259b-4eb8-b631-b08e1cb89363"> </td> <td> Algorithm for correcting for amplitude and offset distortions in transmission-voltage traces. </td> </tr>

<tr> <td> 7 </td> <td> spectra_voltage_read_txt </td> <td> <img src="/assets/88857710/95c8177a-4459-4d64-b9ee-892a6f10bf7a"> </td> <td> Reads input spectrum and voltage files for voltage, wavelength, and transmission arrays/matrices. </tr>

<tr> <td> 8 </td> <td> phase_write_txt </td> <td> <img src="/assets/88857710/05c58a7c-9a79-464a-8335-9d67aa8eeddf"> </td> <td> Writes output phase-voltage file. </td> </tr>

<tr> <td> 9 </td> <td> post_processing </td> <td> <img src="/assets/88857710/87f91133-eeea-4969-8a85-7732d5dc8e3b"> </td> <td> Processes recovered phase, identifying potential errors and optionally correcting them. </td> </tr>

<tr> <td> 10 </td> <td> recover_phase </td> <td> <img src="/assets/88857710/65eb8b27-9961-4442-aff2-591640a21693"> </td> <td> Recovers phase-voltage calibration from locally normalized transmission-voltage traces. </tr>

<tr> <td> 11 </td> <td> intensity_cursorHandler </td> <td> <img src="/assets/88857710/fcba5687-cdd5-4bad-afb6-5afcf0eb7769"> </td> <td> UI helper for displaying cursors on intensity graph. </td> </tr>

<tr> <td> 12 </td> <td> intensity_scaleHandler </td> <td> <img src="/assets/88857710/aa623e32-d363-4a2b-a2ed-dd54d7ae8c5b"> </td> <td> UI helper for displaying correct markings on intensity graph scale. </td> </tr>

<tr> <td> 13 </td> <td> pixel_select_handler </td> <td> <img src="/assets/88857710/eae884d0-c33f-4d95-9389-6e6215eb98f0"> </td> <td> UI helper for handling pixel selection for main graph, and updating associated cursors. </td> </tr>

<tr> <td> 14 </td> <td> local_normalize_single </td> <td> <img src="/assets/88857710/badb6019-aee5-4d66-b845-6d32d7fa423c"> </td> <td> Helper for local_normalize. </td> </tr>

<tr> <td> 15 </td> <td> boxcar_rolling_mean </td> <td> <img src="/assets/88857710/db5d6493-0078-4eff-801c-e0b69d1bb3c5"> </td> <td> Performs rolling average on input data. </td> </tr>

<tr> <td> 16 </td> <td> splice_intelligent_normalized_2.0 </td> <td> <img src="/assets/88857710/d2879416-de92-41e1-b863-193502535833"> </td> <td> Splices transmission-voltage data into small sections as part of local_normalize. </td> </tr>

<tr> <td> 17 </td> <td> graph_cursor </td> <td> <img src="/assets/88857710/bf0692b4-4d12-4993-b83d-feb434872740"> </td> <td> Returns a cursor cluster given relevant parameters. </td> </tr>

<tr> <td> 18 </td> <td> Check File Path 2012 NIVerified </td> <td> <img src="/assets/88857710/f0ef835b-409c-4f6c-b19f-e8e2d0e8d84f"> </td> <td> Checks path to determine if file exists. Appends <code> (n) </code> to filename to avoid overwrite. </td> </tr>

<tr> <td> 19 </td> <td> stitch_constant </td> <td> <img src="/assets/88857710/1ff2a181-238b-45d9-ab5e-065f012f5cf8"> </td> <td> Smoothes transition between splices of a piecewise constant function. </td> </tr>

<tr> <td> 20 </td> <td> stitch </td> <td> <img src="/assets/88857710/e756a5d5-cd54-4f66-80a3-995f159d2197"> </td> <td> Stitches together pieces of some piecewise function such that it smoothly transitions. </td> </tr>

<tr> <td> 21 </td> <td> find_nearest </td> <td> <img src="/assets/88857710/107a4471-d5dc-4a11-b72e-2fe7efdbb15c"> </td> <td> Returns nearest values to a key in a sorted array. </td> </tr>

<tr> <td> 22 </td> <td> constant_function </td> <td> <img src="/assets/88857710/f8bffeb8-b159-49ac-86bb-01c5a3f6139f"> </td> <td> Defines a constant function, following the LabVIEW <code> f(x,a) </code> definition template. </tr>

<tr> <td> 23 </td> <td> cosine_sigmoid </td> <td> <img src="/assets/88857710/3b4badae-36e5-46a7-8424-4798e3189425"> </td> <td> Defines a parameterized raised cosine sigmoid with array input. </td> </tr>

<tr> <td> 24 </td> <td> flat_top_hann_window </td> <td> <img src="/assets/88857710/5015081d-b510-4ca8-9e10-d6187be38ac6"> </td> <td> Defines a parameterized Hann window with a flat top. </td> </tr>

<tr> <td> 25 </td> <td> raised_cos_sigmoid </td> <td> <img src="/assets/88857710/f61bbf75-a5fd-4a16-97a7-3d5899eefb18"> </td> <td> Defines parameterized raised cosine sigmoid at single value <code>x</code> </td> </tr>

<tr> <td> 26 </td> <td> REFS </td> <td> <img src="/assets/88857710/724e46aa-4f54-4937-8720-c9d82febdb94"> </td> <td> LabVIEW "global variable" for storing references to main program front panel elements. </td> </tr>

</table>

## Dependencies
### Call graph
```mermaid
flowchart TD;
0 -.-> 2(DS_WLs);
0 -.-> 10(recover_phase);
0 -.-> 6(local_normalize);
0 -.-> 7(spectra_voltage_read_txt);
0 -.-> 4(global_normalize);
0 -.-> 12(intensity_scaleHandler);
0 -.-> 3(denoise);
0 -.-> 8(phase_write_txt);
0 -.-> 11(intensity_cursorHandler);
0 -.-> 13(pixel_select_handler);
0 -.-> 5(trunc_voltages);
0 -.-> 9(post_processing);
0(generate_calibration) -.-> 1(DS_transmissions);

1 -.-> 21;
3 -..-> 26;
3 -.-> 15(boxcar_rolling_mean);
4 -..-> 26;
5 -.-> 21;
6 -.-> 14(local_normalize_single);
6 -..-> 26;
7 -..-> 26;
8 -..-> 26;
8 -.-> 18(Check File Path 2012 NIVerified);
9 -.-> 21;
11 -..-> 26;
11 -.-> 17(graph_cursor);
12 -..-> 26;

14 -.-> 16(splice_intelligent_normalized_2.0);
14 -.-> 19(stitch_constant);
13 -.-> 17;
13 -..-> 26;
13 -.-> 21;

19 -.-> 22(constant_function);
19 -.-> 20(stitch);

20 -.-> 24(flat_top_hann_window);
20 -.-> 23(cosine_sigmoid);

21(find_nearest);

23 -.-> 25(raised_cos_sigmoid);
24 -.-> 25(raised_cos_sigmoid);
26(REFS);
```
## Component references

one blurb for each VI. requires, modifies, effects, etc. model after method documentation in libraries

like this:
https://pandas.pydata.org/docs/reference/api/pandas.read_pickle.html

@params, @returns, @effects or sm

one on globals 
