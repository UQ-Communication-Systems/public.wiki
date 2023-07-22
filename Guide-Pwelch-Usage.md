This guide shows how to plot the spectrum of a signal using a welch estimator. It assumes the signal already exists, and it could be simulated or loaded from a file (see [Guide-Reading-Data](Guide-Reading-Data)).

If the signal is a complex signal, then you should use a two sided spectrum. If the signal is real, then you should use a one sided spectrum.

# Matlab/Octave

# Two sided spectrum 

Normally used for complex signals (for real signals positive and negative side are the same (symmetric)).

Use the `pwelch` function as follows (This allows you to customise your spectrum plots, and also works in older versions of MATLAB)

    [fxx, f]=pwelch(z, [],[],[], 2.048e6);
    plot(f-(mean(f)), fftshift(20*log10(fxx)))

In later versions, you can use just the `pwelch` function with specific arguments to get a similar spectrum.

    pwelch(z, [], [], [], 2.048e6, 'shift', 'db'); % Octave pwelch with centred spectrum
    pwelch(z, [], [], [], 2.048e6, 'centered', 'db'); % MATLAB 2013+ pwelch with centred spectrum

# One sided spectrum

If you are using a real signal, then you should use

    [fxx, f]=pwelch(z, [],[],[], FS);
    plot(f, 20*log10(fxx)) % note: assuming z is a 'voltage' signal, therefore to get power need to use 20

# Python

If you are using Python, the same function is shown below:

    f, Pxx = signal.welch(z, 2048000, nperseg=1024)
    plt.plot(np.fft.fftshift(f), np.fft.fftshift(20*np.log10(Pxx)))

Using fftshift will make sure that you don't get a line across your graph.

