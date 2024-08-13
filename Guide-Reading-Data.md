After recording the samples using `rtl_sdr`, you will get a dump file (eg dump.bin), where the data is stored as 8-bit complex data (total 2 bytes per sample). This is data which has alternating bytes of real and imaginary.

You can process this data off-line in many languages. Below are some instructions for Malab/Octave and Python.

## Matlab/Octave

In Matlab/Octave you can read in the file by running:

    octave:1> x = read_complex_byte('dump.bin');
    octave:2> size(x);

To get `read_complex_byte`, get `read_complex_byte.m` from [this repository](https://github.com/UQ-Communication-Systems/public/blob/master/examples/read_complex_byte.m). 

Note: you must be in the same directory as the dump.bin, or you need to specify the full path name. Also, the extension can be anything, typically in this class we will be using _.bin_ or _.dat_ extensions.

The size of `x`, should be 1x *number of samples captured*. You can see the first sample by typing in the following. Note that Matlab/Octave use 1 based indexing:

    octave:1> x(1)

## Python

```python
import loadutil
x = loadutil.read_complex_byte('dump.bin')
```

You can download the `loadutil.py` module [here](https://github.com/UQ-Communication-Systems/public/raw/master/python/loadutil.py). Also, see the python notebook more information about read_complex_byte: [Reading Data in Python](https://github.com/UQ-Communication-Systems/public/blob/master/python/python-Data-Loading.ipynb)

# Next Steps

After loading the data, the next step is plotting the spectrum, and this is covered in [Plotting Spectrum Using PWelch](Guide-Pwelch-Usage).
