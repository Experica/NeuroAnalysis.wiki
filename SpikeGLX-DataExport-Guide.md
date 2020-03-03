Electrophysiology data can be recorded from Neuropixels by SpikeGLX. Essentially voltage traces would be amplified, filtered, digitized and saved in binary files. SpikeGLX saves two filtered data streams, one for spikes and the other for local filed potentials. Each stream will be saved in one binary file with an accompany meta file.

Usually, the experimental data will be saved in a separate file. For example, the **Experica** **Command** will save all experiment related data in a Yaml file. In **DataExport**, choosing Yaml files and SpikeGLX format will collect all data from Yaml file and corresponding binary and meta files.

DataExport also performs data cleaning, tagging and preprocessing, so that all the relevant information has been well organized for further data analysis. The customizable metadata are also collected and inserted in a metadata table where it usually located at the root directory for exported data.

## Tagging bad channels
Deficiency of some electrodes would generate invalid data, tagging these channels would be helpful for data cleaning and preprocessing. The bad channels can be examined and its IDs saved in a `NeuropixelProbeInfo.yaml` file which will be looked for in the exporting process. Note that channel badness may be different for AP and LF streams.
|                                          |                                          |
|:----------------------------------------:|:----------------------------------------:|
| ![](images/SpikeGLX_AP_bad_channels.png) | ![](images/SpikeGLX_LF_bad_channels.png) |

![](images/SpikeGLX_AP_bad_channels.png)

![](images/SpikeGLX_LF_bad_channels.png)