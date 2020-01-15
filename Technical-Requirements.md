# Technical Requirements

The signals should be collected at constant sampling rates. The four basic vital signs:

| Vital Sign | Unit | Precision | min. Sampling Rate (AD-converter) | min. Sampling Rate (Monitor) | Standard Technology | Notes |
|----------------|---------|-------------|-------------------|-----------------|-----------------|-------|
| Temperature     | °C      |    0.1         |     | 1 x per minute, >= 5 min 
| arterial oxygen SpO2 | %       |   1%          | 1 kHz             | 2 x second       | 
| Heart rate   | Hz      |     1 Hz      | 1 kHz             | from beat to beat |        | siehe JBde
| Blood pressure (NiBP) | mmHg    | 10 %          | 2 min             | every 2 minutes |         | siehe JBde
| ECG          |  ???  | ???  | ???  |  ???  |   |    | 

* When collecting blood pressure using a blood pressure cuff, the maximum sampling rate is ca. 1 minute as there is danger of blood clot. 
* An additional nice-to-have parameter would be capnometry. 

# Possible Solution Suggestions:
Please feel free to post your suggestions here or comment/post questions on existing suggestions posted by others.

**A first solution was created by the initial team. The CAD-Files and list of materials as well as their costs is available [here](https://github.com/cadus/Vital-parameter-modules).** To view the EAGLE-files, you can download a free version of EAGLE [here](https://www.autodesk.de/products/eagle/free-download). The complete How-To for this prototype is available [here](https://github.com/cadus/remo2hbo-wiki/blob/master/Bauanleitung_WiringPlan_komplett.pdf).
