The **CtLab Library** is a class library written in C# for accessing devices of the [c't-Lab](https://www.heise.de/ct/projekte/machmit/ctlab). Currently, the library consists of the following parts:

* The **Basic** part is used for generic, low-level access to any c't-Lab device (like DCG, DDG, or DIV). This includes assembling and sending commands to that device as well as receiving messages from that device and parsing them.

* **Device-specific** parts sit on top of the **Basic** part and provide more abstract, device-specific interfaces. Currently, there is only the **FPGA** device-specific part, which can be used to access the **FPGA Lab**, an FPGA-based signal laboratory. This is a set of signal generators and frequency counters based on the c't-Lab FPGA device. More on this will be provided here soon. This device-specific part can also be used as a sample how to write those parts for other devices (e.g. DCG, DDG, or DIV).

* The **Appliance** part is used to orchestrate all the devices available in a particular c't-Lab setup. It is very small and must be customized according to the c't-Lab hardware you use and how it is configured.

# Code Samples
For the beginning, here are some code samples to demonstrate how the library is typically used.

## Samples on the Device Level
These samples show how device-specific interfaces are used. They are related to the **FPGA Lab**. However, similar interfaces can be easily developed for other devices.

The code below generates an amplitude-modulated signal using two DDS generator channels.

    // Configure DDS channel 0 (carrier, modulated by DDS channel 1).
    fpgaLab.DdsGenerators[0].Waveform = Waveforms.Sine;
    fpgaLab.DdsGenerators[0].Frequency = 1000;
    fpgaLab.DdsGenerators[0].Amplitude = (short)(fpgaLab.DdsGenerators[0].MaximumAmplitude * 1 / 2);
    fpgaLab.DdsGenerators[0].AmplitudeModulationSource = ModulationAndSynchronizationSources.DdsGenerator1;

    // Configure DDS channel 1 (modulator).
    fpgaLab.DdsGenerators[1].Waveform = Waveforms.Sine;
    fpgaLab.DdsGenerators[1].Frequency = 100;
    fpgaLab.DdsGenerators[1].Amplitude = (short)(fpgaLab.DdsGenerators[1].MaximumAmplitude * 1 / 4);

    // Flush all modifications, i.e. send all set commands that have modified values.
    appliance.SendSetCommandsForModifiedValues();

The following example shows how to configure the universal counter for frequency measurement with a gate time of 100ms. The universal counter is automatically polled for value changes which will raise the ValueChanged event.

    // Configure the universal counter.
    fpgaLab.UniversalCounter.PrescalerMode = PrescalerModes.GatePeriod_100ms;

    // Flush all modifications, i.e. send all set commands that have modified values.
    appliance.SendSetCommandsForModifiedValues();

    // Listen to counter changes and display them.
    fpgaLab.UniversalCounter.ValueChanged +=
        (sender, e) => Console.WriteLine("Counter reported a new frequency: {0}", e.Value);

    // Send the cached query commands periodically.
    appliance.StartSendingQueryCommands(_queryCommandSendPeriod);

