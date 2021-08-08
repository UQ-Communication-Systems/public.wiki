# Matlab/Octave

# Two sided spectrum 

Normally for complex signals, as otherwise the positive and negative side would be the same.

Use the `pwelch` function as follows (This allows you to customise your spectrum plots, and also works in older versions of MATLAB)

    [fxx, f]=pwelch(z, [],[],[], 2.048e6);
    plot(f-(mean(f)), fftshift(20*log10(fxx)))

In later versions, you can use the `pwelch` function with specific arguments to get a similar spectrum.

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