Download the latest version of Octave (In 2021 this is version 6.3).  The Octave website has a wiki entry listed here: [http://wiki.octave.org/Octave_for_Windows](http://wiki.octave.org/Octave_for_Windows)

Download the official build from: <ftp://ftp.gnu.org/gnu/octave/windows/>

After installation, run Octave and test if you can run the following code:

    x = randn(1, 101);
    plot(x);

(A plot should come up, which looks random).
Now to test if the signal processing toolbox is installed

    x = randn(1, 101);
    [y, shifts] = xcorr(x);
    plot(shifts, y, 'r.:');

If there is an error in the line with `xcorr` in it - it means that the "signal" package/toolbox is not installed. In this case you can try installing it with the following command:

Untested: Try installing with `pkg install -auto -forge signal`

If you would like to export images from Octave, you can use the guide: [Exporting Figures in Octave](wiki/Exporting-Figures-Octave)

### Troubleshooting

* Problems with plotting? Seems that it was caused by using the VS release instead of MingW release.

* Seems that the 'print' command has problems if there are spaces in the directory where Octave is installed. Try to avoid this where possible.

Please report your success/findings by editing this page.
